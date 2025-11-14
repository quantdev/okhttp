# OkHttp Timeout Types: Complete Comparison Guide

## Executive Summary

OkHttp provides **four distinct timeout types**, each serving a specific purpose in the request lifecycle. Understanding when to use each is critical for balancing SLA enforcement, connection reliability, and resource management.

**Quick Reference:**
- **callTimeout**: Total time for entire operation (SLA enforcement)
- **connectTimeout**: Time to establish TCP connection
- **readTimeout**: Time between reading bytes from server
- **writeTimeout**: Time between writing bytes to server

---

## Table of Contents

1. [The Four Timeout Types](#the-four-timeout-types)
2. [Visual Timeline](#visual-timeline)
3. [Detailed Comparison](#detailed-comparison)
4. [When to Use Each](#when-to-use-each)
5. [Timeout Interactions](#timeout-interactions)
6. [Common Patterns](#common-patterns)
7. [Troubleshooting Guide](#troubleshooting-guide)

---

## The Four Timeout Types

### 1. Call Timeout (End-to-End SLA)

**Definition:** Maximum time for the entire call, from start to finish.

**From `OkHttpClient.kt:230-236`:**
```kotlin
/**
 * Default call timeout (in milliseconds). By default there is no timeout for complete calls, but
 * there is for the connect, write, and read actions within a call.
 *
 * For WebSockets and duplex calls the timeout only applies to the initial setup.
 */
val callTimeoutMillis: Int = builder.callTimeout
```

**Covers:**
- DNS resolution
- TCP connection establishment
- TLS handshake
- Sending request headers
- Sending request body
- Receiving response headers
- Receiving response body
- **All redirects and retries**

**Default:** 0 (disabled)

**Implementation:** `RealCall.kt:77-84`
```kotlin
private val timeout = object : AsyncTimeout() {
  override fun timedOut() {
    this@RealCall.cancel()  // Cancels entire call
  }
}.apply {
  timeout(client.callTimeoutMillis.toLong(), MILLISECONDS)
}
```

**Example:**
```java
OkHttpClient client = new OkHttpClient.Builder()
    .callTimeout(5, TimeUnit.SECONDS)  // Entire operation must complete in 5 seconds
    .build();

// Or per-request:
Call call = client.newCall(request);
call.timeout().timeout(500, TimeUnit.MILLISECONDS);  // This specific call: 500ms
```

---

### 2. Connect Timeout (TCP Handshake)

**Definition:** Maximum time to establish a TCP connection to the server.

**From `OkHttpClient.kt:238-240`:**
```kotlin
/** Default connect timeout (in milliseconds). The default is 10 seconds. */
val connectTimeoutMillis: Int = builder.connectTimeout
```

**Covers:**
- TCP SYN/SYN-ACK/ACK handshake
- **Does NOT include DNS resolution**
- **Does NOT include TLS handshake**

**Default:** 10 seconds

**Applied in:** `ConnectPlan.kt:274-276`
```kotlin
rawSocket.soTimeout = socketReadTimeoutMillis
Platform.get().connectSocket(rawSocket, route.socketAddress, socketConnectTimeoutMillis)
```

**Example:**
```java
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(3, TimeUnit.SECONDS)  // Max 3 seconds to establish TCP connection
    .build();
```

**When it fires:**
```
Client: SYN →
                [waiting...]
                [3 seconds pass with no SYN-ACK]
                → ConnectException: "connect timed out"
```

---

### 3. Read Timeout (Receiving Data)

**Definition:** Maximum time between reading consecutive bytes from the server.

**From `OkHttpClient.kt:242-244`:**
```kotlin
/** Default read timeout (in milliseconds). The default is 10 seconds. */
val readTimeoutMillis: Int = builder.readTimeout
```

**Covers:**
- Reading response headers
- Reading response body chunks
- **Applies per read operation, not total time**

**Default:** 10 seconds

**Key Insight:** This is NOT the total time to read the response. It's the time between receiving bytes.

**Applied at two levels:**

1. **Socket level** (`RealConnection.kt:278-279`):
```kotlin
javaNetSocket.soTimeout = chain.readTimeoutMillis()
okHttpSocket.source.timeout().timeout(chain.readTimeoutMillis.toLong(), MILLISECONDS)
```

2. **HTTP/2 stream level** (`Http2Stream.kt:724-728`):
```kotlin
internal inner class StreamTimeout : AsyncTimeout() {
  override fun timedOut() {
    closeLater(ErrorCode.CANCEL)
    connection.sendDegradedPingLater()
  }
}
```

**Example:**
```java
OkHttpClient client = new OkHttpClient.Builder()
    .readTimeout(10, TimeUnit.SECONDS)  // 10 seconds between reads
    .build();
```

**How it works:**
```
Time 0:   Read 1KB → ✓
Time 5s:  Read 1KB → ✓
Time 15s: Read 1KB → ✓
Time 30s: No data received for 10 seconds → SocketTimeoutException
```

**Large file example:**
```
Downloading 1GB file at 1MB/sec:
- Takes 1000 seconds total
- Read timeout: 10 seconds
- Result: ✅ SUCCESS (data arrives continuously, never 10s gap)

Downloading 1GB file, server stalls mid-transfer:
- 500MB received
- Server stops sending
- After 10 seconds of no data → ❌ SocketTimeoutException
```

---

### 4. Write Timeout (Sending Data)

**Definition:** Maximum time between writing consecutive bytes to the server.

**From `OkHttpClient.kt:246-248`:**
```kotlin
/** Default write timeout (in milliseconds). The default is 10 seconds. */
val writeTimeoutMillis: Int = builder.writeTimeout
```

**Covers:**
- Writing request headers
- Writing request body chunks
- **Applies per write operation, not total time**

**Default:** 10 seconds

**Applied in:** `RealConnection.kt:280`
```kotlin
okHttpSocket.sink.timeout().timeout(chain.writeTimeoutMillis.toLong(), MILLISECONDS)
```

**Example:**
```java
OkHttpClient client = new OkHttpClient.Builder()
    .writeTimeout(10, TimeUnit.SECONDS)  // 10 seconds between writes
    .build();

RequestBody body = new RequestBody() {
    @Override
    public void writeTo(BufferedSink sink) throws IOException {
        for (int i = 0; i < 1000; i++) {
            sink.write(data);  // Each write must complete within 10 seconds
            Thread.sleep(5000);  // 5 second pause - OK
        }
    }
};
```

**How it works:**
```
Uploading large file:
Time 0:   Write 64KB → ✓ (completes in 100ms)
Time 1s:  Write 64KB → ✓ (completes in 100ms)
Time 2s:  Write 64KB → stuck, server not consuming
Time 12s: No progress for 10 seconds → SocketTimeoutException
```

---

## Visual Timeline

### Complete Request Timeline with All Timeouts

```
┌─────────────────────── Call Timeout (5000ms) ───────────────────────┐
│                                                                      │
│  ┌──────────────┐  ┌─────────────┐  ┌────────┐  ┌──────┐  ┌──────┐│
│  │ DNS Lookup   │  │ TCP Connect │  │  TLS   │  │ Send │  │ Recv ││
│  │              │  │             │  │        │  │      │  │      ││
│  └──────────────┘  └─────────────┘  └────────┘  └──────┘  └──────┘│
│                         │                          │          │     │
│                         └─ Connect Timeout ────────┘          │     │
│                            (3000ms)                            │     │
│                                                                │     │
│                                                Write Timeout ──┘     │
│                                                (10000ms)             │
│                                                                      │
│                                                       Read Timeout ──┘
│                                                       (10000ms)
│
└──────────────────────────────────────────────────────────────────────┘
```

### Example Scenario: Which Timeout Fires?

**Scenario 1: Slow DNS**
```
0ms:    DNS lookup starts
3000ms: DNS still resolving
Result: ✅ No timeout (DNS not covered by any timeout except callTimeout)
```

**Scenario 2: Server not responding to TCP**
```
0ms:    TCP SYN sent
500ms:  ...waiting...
1000ms: ...waiting...
3000ms: ConnectTimeout fires → Connection failed
```

**Scenario 3: Slow server response**
```
0ms:    Request sent successfully
1000ms: Reading response...
2000ms: Read 1KB
12000ms: No more data for 10 seconds
Result:  ReadTimeout fires → SocketTimeoutException
```

**Scenario 4: Very slow operation (successful)**
```
0ms:     Start
100ms:   TCP connected ✓
200ms:   TLS handshake ✓
300ms:   Request sent ✓
400ms:   Response header received ✓
500ms:   Reading body (1MB/sec, 100MB file)
100500ms: Body complete ✓
Result:   ✅ SUCCESS (no timeouts fired)
          - Connect timeout: ✓ completed in 100ms < 3000ms
          - Write timeout: ✓ continuous writes, no 10s gap
          - Read timeout: ✓ continuous reads, no 10s gap
          - Call timeout: ❌ would fire if set to < 100500ms
```

---

## Detailed Comparison

| Timeout Type | Scope | Default | Resets On | Use Case |
|-------------|-------|---------|-----------|----------|
| **callTimeout** | Entire operation (includes retries/redirects) | 0 (disabled) | Never (fixed deadline) | **SLA enforcement** |
| **connectTimeout** | TCP handshake only | 10 seconds | N/A | Detect unreachable servers |
| **readTimeout** | Between consecutive reads | 10 seconds | Each byte received | Detect stalled downloads |
| **writeTimeout** | Between consecutive writes | 10 seconds | Each byte sent | Detect stalled uploads |

### Key Differences

#### 1. **Call Timeout vs Others: Fixed Deadline vs Inactivity**

**Call Timeout** (fixed deadline):
```
T=0:    Operation starts
T=5000: TIMEOUT (regardless of activity)
```

**Read/Write Timeout** (inactivity):
```
T=0:     Read starts
T=5000:  Read 1KB (timeout resets)
T=10000: Read 1KB (timeout resets)
T=20000: Read 1KB (timeout resets)
T=30000: Read 1KB (timeout resets)
         ✅ No timeout! (continuous activity)
```

#### 2. **Granularity**

```
Call Timeout:    ████████████████████████████████ (whole operation)
Connect Timeout: ███ (just TCP handshake)
Write Timeout:      ████ ████ ████ (each write)
Read Timeout:                    ████ ████ ████ ████ (each read)
```

#### 3. **Independence**

**Multiple timeouts can be active simultaneously:**

```java
OkHttpClient client = new OkHttpClient.Builder()
    .callTimeout(5000, TimeUnit.MILLISECONDS)     // 5 second total
    .connectTimeout(2000, TimeUnit.MILLISECONDS)  // 2 second TCP
    .readTimeout(10000, TimeUnit.MILLISECONDS)    // 10 second between reads
    .writeTimeout(10000, TimeUnit.MILLISECONDS)   // 10 second between writes
    .build();
```

**Whichever fires first wins:**
```
Scenario: Slow connection phase
- TCP connect takes 2500ms
- Result: connectTimeout fires at 2000ms
- callTimeout never gets a chance to fire
```

---

## When to Use Each

### Call Timeout: SLA Enforcement

**Use when:**
- ✅ You have strict end-to-end SLA requirements
- ✅ You need to limit total operation time (including redirects)
- ✅ You want per-request SLA control
- ✅ User-facing requests with response time requirements

**Configuration:**
```java
// Global SLA
OkHttpClient client = new OkHttpClient.Builder()
    .callTimeout(200, TimeUnit.MILLISECONDS)
    .build();

// Per-request SLA (recommended for different endpoint types)
Call fastCall = client.newCall(fastRequest);
fastCall.timeout().timeout(150, TimeUnit.MILLISECONDS);

Call slowCall = client.newCall(slowRequest);
slowCall.timeout().timeout(500, TimeUnit.MILLISECONDS);
```

**Real-world example:**
```java
// API with different endpoint SLAs
public class ApiClient {
    public String getUserProfile(String userId) {
        Call call = client.newCall(request);
        call.timeout().timeout(150, TimeUnit.MILLISECONDS);  // Fast endpoint
        return execute(call);
    }

    public String generateReport(String id) {
        Call call = client.newCall(request);
        call.timeout().timeout(2000, TimeUnit.MILLISECONDS);  // Slow endpoint
        return execute(call);
    }
}
```

**Don't use when:**
- ❌ Transferring large files (size unpredictable)
- ❌ Streaming responses (long-lived connections)
- ❌ WebSockets (ongoing bidirectional communication)

---

### Connect Timeout: Network Reliability

**Use when:**
- ✅ Detecting dead/unreachable servers quickly
- ✅ Failing fast on network issues
- ✅ Load balancing with failover (retry alternate routes)

**Configuration:**
```java
// Fast failure for dead servers
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(3, TimeUnit.SECONDS)  // Fail fast
    .build();

// More patient for flaky networks
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)  // Default
    .build();
```

**Real-world example:**
```java
// Multi-datacenter failover
public Response fetchWithFailover(Request request) {
    List<String> datacenters = Arrays.asList("dc1", "dc2", "dc3");

    for (String dc : datacenters) {
        try {
            Request dcRequest = request.newBuilder()
                .url(getDcUrl(dc))
                .build();

            OkHttpClient fastFailClient = client.newBuilder()
                .connectTimeout(2, TimeUnit.SECONDS)  // Quick failover
                .build();

            return fastFailClient.newCall(dcRequest).execute();

        } catch (ConnectException e) {
            // Try next datacenter
            continue;
        }
    }
    throw new IOException("All datacenters unavailable");
}
```

**Tuning guidelines:**
```
Local network:     1-2 seconds
Same region:       2-3 seconds
Cross-region:      3-5 seconds
International:     5-10 seconds
Satellite/slow:    10-30 seconds
```

---

### Read Timeout: Stalled Downloads

**Use when:**
- ✅ Protecting against server hangs
- ✅ Preventing resource leaks from stalled connections
- ✅ Detecting server-side processing issues

**Configuration:**
```java
// Short timeout for fast APIs
OkHttpClient client = new OkHttpClient.Builder()
    .readTimeout(5, TimeUnit.SECONDS)
    .build();

// Long timeout for file downloads
OkHttpClient client = new OkHttpClient.Builder()
    .readTimeout(30, TimeUnit.SECONDS)  // Allow for slow networks
    .build();
```

**Real-world example:**
```java
// Different clients for different use cases
public class HttpClients {
    // Fast API calls
    public static final OkHttpClient API_CLIENT = new OkHttpClient.Builder()
        .readTimeout(10, TimeUnit.SECONDS)
        .build();

    // Large file downloads
    public static final OkHttpClient DOWNLOAD_CLIENT = new OkHttpClient.Builder()
        .readTimeout(60, TimeUnit.SECONDS)  // Very patient
        .build();

    // Streaming data
    public static final OkHttpClient STREAM_CLIENT = new OkHttpClient.Builder()
        .readTimeout(0, TimeUnit.MILLISECONDS)  // Disabled for infinite streams
        .build();
}
```

**Important:** Read timeout is **per read operation**, not total time:

```java
// This will NOT timeout (even if it takes hours)
Response response = client.newCall(request).execute();
InputStream stream = response.body().byteStream();

while ((bytesRead = stream.read(buffer)) != -1) {
    // As long as data arrives within 10 seconds of each read,
    // this can continue forever
    processChunk(buffer, bytesRead);
}
```

---

### Write Timeout: Stalled Uploads

**Use when:**
- ✅ Uploading large files
- ✅ Streaming request bodies
- ✅ Protecting against slow server consumers

**Configuration:**
```java
// Standard write timeout
OkHttpClient client = new OkHttpClient.Builder()
    .writeTimeout(10, TimeUnit.SECONDS)
    .build();

// Large file uploads
OkHttpClient client = new OkHttpClient.Builder()
    .writeTimeout(60, TimeUnit.SECONDS)  // Patient for slow uploads
    .build();
```

**Real-world example:**
```java
public void uploadLargeFile(File file) throws IOException {
    RequestBody body = new RequestBody() {
        @Override
        public MediaType contentType() {
            return MediaType.parse("application/octet-stream");
        }

        @Override
        public void writeTo(BufferedSink sink) throws IOException {
            try (FileInputStream fis = new FileInputStream(file)) {
                byte[] buffer = new byte[8192];
                int bytesRead;

                while ((bytesRead = fis.read(buffer)) != -1) {
                    sink.write(buffer, 0, bytesRead);
                    // Write timeout applies to each sink.write() call
                    // As long as each write completes within timeout, OK
                }
            }
        }
    };

    Request request = new Request.Builder()
        .url("https://upload.example.com/files")
        .post(body)
        .build();

    // Use client with generous write timeout
    OkHttpClient uploadClient = client.newBuilder()
        .writeTimeout(120, TimeUnit.SECONDS)
        .build();

    uploadClient.newCall(request).execute();
}
```

---

## Timeout Interactions

### How Timeouts Combine

**Example configuration:**
```java
OkHttpClient client = new OkHttpClient.Builder()
    .callTimeout(5, TimeUnit.SECONDS)      // 5s total
    .connectTimeout(2, TimeUnit.SECONDS)   // 2s for TCP
    .readTimeout(10, TimeUnit.SECONDS)     // 10s between reads
    .writeTimeout(10, TimeUnit.SECONDS)    // 10s between writes
    .build();
```

**Scenario 1: Fast successful request**
```
0ms:    Start
50ms:   TCP connected ✓
100ms:  TLS complete ✓
120ms:  Request sent ✓
150ms:  Response received ✓

Active timeouts:
- callTimeout: 5000ms remaining ✓
- connectTimeout: completed in 50ms ✓
- writeTimeout: completed in 20ms ✓
- readTimeout: completed in 30ms ✓

Result: ✅ SUCCESS (all timeouts satisfied)
```

**Scenario 2: Slow connection**
```
0ms:    Start
1000ms: Still connecting...
2000ms: connectTimeout fires!

Result: ❌ FAILED (connectTimeout)
        callTimeout never reached
```

**Scenario 3: Slow download within call timeout**
```
0ms:    Start
100ms:  Connected ✓
200ms:  Response headers ✓
300ms:  Reading body... (1 byte/second)

Continuous reads every second:
1300ms: Read 1KB (readTimeout resets) ✓
2300ms: Read 1KB (readTimeout resets) ✓
3300ms: Read 1KB (readTimeout resets) ✓
4300ms: Read 1KB (readTimeout resets) ✓
5000ms: callTimeout fires!

Result: ❌ FAILED (callTimeout)
        Even though readTimeout was satisfied,
        overall operation took > 5 seconds
```

**Scenario 4: Stalled download within call timeout**
```
0ms:    Start
100ms:  Connected ✓
200ms:  Response headers ✓
300ms:  Read 1KB ✓
2000ms: Still reading... (no data)
10300ms: readTimeout fires!

Result: ❌ FAILED (readTimeout)
        No data received for 10 seconds
        Even though callTimeout hasn't fired yet
```

### The "First to Fire" Rule

**Whichever timeout expires first cancels the entire request:**

```java
OkHttpClient client = new OkHttpClient.Builder()
    .callTimeout(1, TimeUnit.SECONDS)      // Very aggressive
    .connectTimeout(10, TimeUnit.SECONDS)  // Very patient
    .build();

// What happens?
// callTimeout will ALWAYS fire first (at 1s)
// connectTimeout never gets a chance to fire
```

**Practical implication:**
```
callTimeout should be >= sum of all phase timeouts

Recommended:
callTimeout ≥ connectTimeout + writeTimeout + readTimeout

Example:
callTimeout:   20 seconds
connectTimeout: 5 seconds
writeTimeout:  10 seconds (for upload)
readTimeout:   10 seconds (for download)

Total: 5 + 10 + 10 = 25 seconds worth of I/O
But: 20 second callTimeout will fire first! ❌

Better:
callTimeout:   30 seconds (allows all phases to complete)
```

---

## Common Patterns

### Pattern 1: Fast API with Tight SLAs

```java
OkHttpClient fastApiClient = new OkHttpClient.Builder()
    // No global call timeout - set per request
    .callTimeout(0, TimeUnit.MILLISECONDS)

    // Fast connection required
    .connectTimeout(2, TimeUnit.SECONDS)

    // Short read/write (API should be fast)
    .readTimeout(5, TimeUnit.SECONDS)
    .writeTimeout(5, TimeUnit.SECONDS)

    .build();

// Per-endpoint SLAs
Call fastEndpoint = fastApiClient.newCall(request);
fastEndpoint.timeout().timeout(150, TimeUnit.MILLISECONDS);

Call normalEndpoint = fastApiClient.newCall(request);
normalEndpoint.timeout().timeout(300, TimeUnit.MILLISECONDS);
```

**Use case:** Microservices, REST APIs, user-facing requests

---

### Pattern 2: File Download/Upload

```java
OkHttpClient fileTransferClient = new OkHttpClient.Builder()
    // No call timeout - files vary in size
    .callTimeout(0, TimeUnit.MILLISECONDS)

    // Standard connection
    .connectTimeout(10, TimeUnit.SECONDS)

    // Patient timeouts (large files over slow networks)
    .readTimeout(60, TimeUnit.SECONDS)
    .writeTimeout(60, TimeUnit.SECONDS)

    .build();
```

**Use case:** File storage APIs, CDN uploads, backup systems

---

### Pattern 3: Streaming / Long-Polling

```java
OkHttpClient streamingClient = new OkHttpClient.Builder()
    // Initial connection timeout
    .callTimeout(30, TimeUnit.SECONDS)  // Just for setup

    .connectTimeout(10, TimeUnit.SECONDS)

    // Infinite timeouts for streaming
    .readTimeout(0, TimeUnit.MILLISECONDS)   // Disabled
    .writeTimeout(0, TimeUnit.MILLISECONDS)  // Disabled

    .build();
```

**Use case:** Server-Sent Events (SSE), WebSockets, streaming APIs

---

### Pattern 4: Retry with Progressive Timeouts

```java
public Response fetchWithRetry(Request request, int maxAttempts) throws IOException {
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            OkHttpClient attemptClient = baseClient.newBuilder()
                .connectTimeout(2 * attempt, TimeUnit.SECONDS)  // More patient each retry
                .build();

            Call call = attemptClient.newCall(request);
            call.timeout().timeout(1000 * attempt, TimeUnit.MILLISECONDS);

            return call.execute();

        } catch (SocketTimeoutException e) {
            if (attempt == maxAttempts) throw e;

            Thread.sleep(1000 * attempt);  // Exponential backoff
        }
    }
    throw new IOException("All retries failed");
}
```

**Use case:** Flaky networks, overloaded servers

---

### Pattern 5: Different Clients for Different Purposes

```java
public class HttpClientFactory {
    // Fast user-facing APIs
    public static final OkHttpClient API_CLIENT = new OkHttpClient.Builder()
        .callTimeout(500, TimeUnit.MILLISECONDS)
        .connectTimeout(2, TimeUnit.SECONDS)
        .readTimeout(5, TimeUnit.SECONDS)
        .writeTimeout(5, TimeUnit.SECONDS)
        .build();

    // Background jobs (more patient)
    public static final OkHttpClient BACKGROUND_CLIENT = new OkHttpClient.Builder()
        .callTimeout(0, TimeUnit.MILLISECONDS)  // No SLA
        .connectTimeout(10, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build();

    // File transfers
    public static final OkHttpClient FILE_CLIENT = new OkHttpClient.Builder()
        .callTimeout(0, TimeUnit.MILLISECONDS)
        .connectTimeout(10, TimeUnit.SECONDS)
        .readTimeout(120, TimeUnit.SECONDS)
        .writeTimeout(120, TimeUnit.SECONDS)
        .build();
}
```

---

## Troubleshooting Guide

### Problem: "SocketTimeoutException: timeout" during download

**Symptoms:**
```
java.net.SocketTimeoutException: timeout
    at okio.SocketAsyncTimeout.newTimeoutException
```

**Diagnosis:**
```java
// Check which timeout is too aggressive
client = new OkHttpClient.Builder()
    .readTimeout(10, TimeUnit.SECONDS)  // ← Likely culprit for downloads
    .build();
```

**Solution:**
```java
// Increase read timeout for large downloads
client = new OkHttpClient.Builder()
    .readTimeout(60, TimeUnit.SECONDS)  // More patient
    .build();

// Or disable for truly large files
client = new OkHttpClient.Builder()
    .readTimeout(0, TimeUnit.MILLISECONDS)  // Disabled
    .callTimeout(600, TimeUnit.SECONDS)      // Use call timeout instead
    .build();
```

---

### Problem: Request times out during connection phase

**Symptoms:**
```
java.net.SocketTimeoutException: connect timed out
```

**Diagnosis:**
- Server unreachable
- Network congestion
- Firewall blocking
- DNS issues

**Solution:**
```java
// Increase connect timeout
client = new OkHttpClient.Builder()
    .connectTimeout(20, TimeUnit.SECONDS)  // More time for slow networks
    .build();

// Or implement retry with failover
public Response connectWithFailover(Request request) {
    List<String> hosts = Arrays.asList("primary.com", "backup.com");

    for (String host : hosts) {
        try {
            Request hostRequest = request.newBuilder()
                .url(request.url().newBuilder().host(host).build())
                .build();
            return client.newCall(hostRequest).execute();
        } catch (ConnectException | SocketTimeoutException e) {
            continue;  // Try next host
        }
    }
    throw new IOException("All hosts failed");
}
```

---

### Problem: Call timeout fires but operations are fast

**Symptoms:**
```
java.io.IOException: timeout
Call canceled
```

**Diagnosis:**
- callTimeout too aggressive
- Multiple redirects eating up time
- DNS resolution taking too long

**Solution:**
```java
// Increase call timeout or disable it
client = new OkHttpClient.Builder()
    .callTimeout(0, TimeUnit.MILLISECONDS)  // Disabled
    // Use per-request timeouts instead
    .build();

Call call = client.newCall(request);
call.timeout().timeout(2000, TimeUnit.MILLISECONDS);
```

---

### Problem: Timeout during upload of large file

**Symptoms:**
```
java.net.SocketTimeoutException: timeout during POST
```

**Diagnosis:**
- writeTimeout too aggressive for file size
- Server not consuming data fast enough

**Solution:**
```java
// Calculate appropriate timeout
long fileSize = file.length();
long uploadSpeed = 100_000;  // 100KB/sec (conservative)
long estimatedSeconds = fileSize / uploadSpeed;
long timeout = Math.max(60, estimatedSeconds * 2);  // 2x buffer

OkHttpClient uploadClient = client.newBuilder()
    .writeTimeout(timeout, TimeUnit.SECONDS)
    .build();
```

---

### Problem: Request hangs forever

**Symptoms:**
- No timeout exception
- Request never completes
- Logs show call started but never finished

**Diagnosis:**
```java
// Check your timeout configuration
System.out.println("Call timeout: " + client.callTimeoutMillis());
System.out.println("Read timeout: " + client.readTimeoutMillis());

// Common mistake: all timeouts disabled
client = new OkHttpClient.Builder()
    .callTimeout(0, TimeUnit.MILLISECONDS)   // Disabled
    .readTimeout(0, TimeUnit.MILLISECONDS)   // Disabled
    .build();
```

**Solution:**
```java
// Always have at least one timeout enabled
client = new OkHttpClient.Builder()
    .callTimeout(30, TimeUnit.SECONDS)  // Safety net
    .readTimeout(30, TimeUnit.SECONDS)  // Detect stalls
    .build();
```

---

## Best Practices Summary

### 1. **Always Enable Some Timeout**
```java
// ❌ BAD: No timeouts
new OkHttpClient.Builder()
    .callTimeout(0, TimeUnit.MILLISECONDS)
    .readTimeout(0, TimeUnit.MILLISECONDS)
    .build();

// ✅ GOOD: At least call timeout
new OkHttpClient.Builder()
    .callTimeout(30, TimeUnit.SECONDS)  // Safety net
    .build();
```

### 2. **Use Call Timeout for SLAs**
```java
// Per-request SLAs
Call call = client.newCall(request);
call.timeout().timeout(slaMillis, TimeUnit.MILLISECONDS);
```

### 3. **Use Read/Write Timeouts for Stall Detection**
```java
.readTimeout(30, TimeUnit.SECONDS)   // Detect server hangs
.writeTimeout(30, TimeUnit.SECONDS)  // Detect server not consuming
```

### 4. **Different Timeouts for Different Scenarios**
```java
// Create multiple clients
OkHttpClient apiClient = baseClient.newBuilder()
    .callTimeout(500, TimeUnit.MILLISECONDS)
    .build();

OkHttpClient fileClient = baseClient.newBuilder()
    .callTimeout(0, TimeUnit.MILLISECONDS)
    .readTimeout(120, TimeUnit.SECONDS)
    .build();
```

### 5. **Monitor Timeout Metrics**
```java
client.interceptors().add(chain -> {
    long start = System.currentTimeMillis();
    try {
        Response response = chain.proceed(chain.request());
        long duration = System.currentTimeMillis() - start;
        logMetric("request.duration", duration);
        return response;
    } catch (SocketTimeoutException e) {
        long duration = System.currentTimeMillis() - start;
        logMetric("request.timeout", duration);
        logMetric("timeout.type", identifyTimeoutType(e));
        throw e;
    }
});
```

---

## Quick Decision Tree

```
Do you have a strict SLA?
├─ YES → Use callTimeout (per-request)
│         Example: call.timeout().timeout(150, MILLISECONDS)
│
└─ NO → Disable callTimeout, use read/write timeouts
          Example: .callTimeout(0, MILLISECONDS)
                   .readTimeout(30, SECONDS)

Is it a file transfer?
├─ YES → High read/write timeouts, no call timeout
│         Example: .readTimeout(120, SECONDS)
│                  .writeTimeout(120, SECONDS)
│                  .callTimeout(0, MILLISECONDS)
│
└─ NO → Standard timeouts
          Example: .readTimeout(10, SECONDS)
                   .writeTimeout(10, SECONDS)

Is network reliability poor?
├─ YES → Higher connect timeout, implement retries
│         Example: .connectTimeout(10, SECONDS)
│                  + retry logic
│
└─ NO → Standard connect timeout
          Example: .connectTimeout(3, SECONDS)

Is it streaming/long-polling?
├─ YES → Disable read timeout, use call timeout for initial setup only
│         Example: .readTimeout(0, MILLISECONDS)
│                  .callTimeout(30, SECONDS) // Just for initial handshake
│
└─ NO → Enable read timeout
          Example: .readTimeout(30, SECONDS)
```

---

## Conclusion

Understanding the four timeout types and their interactions is crucial for building reliable HTTP clients:

1. **callTimeout**: Your SLA enforcer - use per-request for different endpoint requirements
2. **connectTimeout**: Fail fast on network issues, enable quick failover
3. **readTimeout**: Detect stalled downloads, but remember it's per-read not total time
4. **writeTimeout**: Detect stalled uploads, critical for large file transfers

**Golden Rule:** Always have at least one timeout enabled, and understand which timeout is appropriate for your use case.

---

**Related Documents:**
- [TIMEOUT_ANALYSIS.md](TIMEOUT_ANALYSIS.md) - Detailed analysis of timeout implementation and soft timeout strategy
- OkHttp Documentation: https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/

**Document Version:** 1.0
**Date:** 2024

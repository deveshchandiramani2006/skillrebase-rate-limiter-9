# Rate Limiter

> Completed on [SkillRebase](https://know2code.app). Each step below is the student guide for the corresponding commit in this repo.

## Step 2: Your First Run, Test, and Submit

# ServerMain and the Run-Test-Submit Loop: Every Step Starts Here

**Tier:** guided · **File:** `ServerMain.java`

Without this loop internalized, students treat Test as a final exam, run it once at the end, and discover five issues they have to fix in sequence. Run-Test-Submit is a continuous feedback cycle: run freely to explore, test often to confirm, submit when everything is green.

---

## Before You Code

### 1. `System.out.println(String)`: Writing to Standard Output
Writes the argument to standard output and appends a newline. The string is written verbatim: no trimming, no padding. Pass `"Hello World"` and exactly those eleven characters appear on the terminal, followed by a newline character. Trailing spaces in the argument produce trailing spaces in the output, which will fail an exact-match test.

### 2. `public static void main(String[] args)`: The JVM Entry Point
When the JVM runs a class, it calls the method with this exact signature. The method must be `public` (callable from outside the class), `static` (no instance needed), and `void` (returns nothing to the JVM). The `args` array holds any command-line arguments passed at invocation; it is always non-null, even when the program is run with no arguments.

---

## Your Task

*Complete `ServerMain` in the `server` package. Give it one job: print a greeting.*

| Requirement | Detail |
|---|---|
| Class | `ServerMain` in package `com.ratelimiter.server` |
| Method | `public static void main(String[] args)` |
| Output | Print exactly `Hello World` - no trailing spaces, no extra newlines |

```java
// Output: Hello World
```

---

## The Three Actions

### Run
**Run** compiles your code and executes it. Think of it as your scratch pad.

- Requires a `main` method to have something to execute.
- Does **not** check test cases. There is no pass or fail here, only output.

Use Run to explore freely: tweak the greeting, try printing extra lines.

### Test
**Test** compiles your code and runs the hidden test suite against it.

- The test cases match exactly what the step spec describes. No surprises.
- All green means you will see a passing score.
- Once you are green, try refactoring: rename a variable, rewrite the same logic differently, then hit **Test** again to confirm nothing broke.

### Submit
**Submit** locks in your passing solution and moves you to the next step.

- Only becomes available once **all tests pass**.

---

## The Loop

```
Write code  →  Run (explore)  →  Test  →  refactor  →  Test again  →  Submit
```

This is the rhythm for every step ahead. Try it now.

---

## Watch Out

- **`ServerMain` must be in package `com.ratelimiter.server`** - the test looks for that exact qualified name.
- **Output must be exactly `Hello World`** - no extra spaces or newlines.

---

### Up Next

*Think about what happens when two Java programs need to exchange data over a TCP connection. How do you think a Java object gets turned into bytes on one side and reconstructed on the other?*

## Step 3: Define the Wire Types

# Request, Response, and RequestStatus: The Wire Contract Both Sides Must Agree On

**Files:** `Request.java`, `Response.java`, `RequestStatus.java`

A TCP socket moves bytes, not `Request` objects. Without a shared type system, the server might write a string, the client reads a number, and both sides think the protocol is working. The mismatch only appears when the meaning of those bytes is interpreted. These three types lock in that shared meaning before anything else is built.

---

## Before You Code

### 1. `record Point(int x, int y) {}`: Zero-Boilerplate Immutable Holder
The compiler generates a constructor, accessor methods (`x()`, `y()`), `equals`, `hashCode`, and `toString` automatically. Fields are `private final`; there are no setters. Every `record` is implicitly `final`: it cannot be extended. Use a record when you need an immutable data carrier and want none of the ceremony of a full class.

### 2. `enum Color { RED, GREEN, BLUE }`: A Fixed Set of Named Constants
An enum defines a closed set of values. The compiler prevents any other value from existing at runtime. Use it when a field can only be one of a known list: passing `RequestStatus.SUCCESS` to a method that expects a `RequestStatus` is checked at compile time; passing the string `"SUCCESS"` is not.

### 3. `Serializable` and `serialVersionUID`: The Wire Version Contract
`ObjectOutputStream` refuses to serialize any object whose class does not implement `Serializable`. When it does serialize, it embeds a `serialVersionUID` in the byte stream. The receiving `ObjectInputStream` checks that the UID in the bytes matches the UID of the class it holds. If you do not declare `serialVersionUID = 1L` explicitly, the JVM generates one from the class shape: adding or renaming a field changes the UID and causes `InvalidClassException` at runtime on any client running the old version.

---

## Your Task

### `RequestStatus.java` - `shared/model/`
*Define `RequestStatus` as a two-value enum that gives the server a type-safe way to say "allowed" or "blocked" without stringing raw strings across the wire.*
| Requirement | Detail |
|---|---|
| Kind | `enum` |
| Values | exactly `SUCCESS`, `RATE_LIMITED` |

### `Request.java` - `shared/model/`
*Define `Request` as a serializable record with a nested `Type` enum covering the three analytics query types.*
| Requirement | Detail |
|---|---|
| Kind | `record` implementing `Serializable` |
| Fields (in order) | `String clientId`, `int requestId`, `Type requestType`, `long timestampMs` |
| Nested | `enum Type { GET_TOTAL_REQUESTS, GET_TOP_CLIENTS, GET_AVERAGE_LATENCY }` |
| Constant | `private static final long serialVersionUID = 1L` - prevents accidental version mismatch on field rename |

### `Response.java` - `shared/model/`
*Define `Response` as a serializable record with two static factories and a compact constructor that normalizes `null` payloads to `""`.*
| Requirement | Detail |
|---|---|
| Kind | `record` implementing `Serializable` |
| Fields (in order) | `int requestId`, `RequestStatus status`, `String payload` |
| Constructor | Compact canonical constructor - if `payload == null`, replace with `""` |
| Factories | `Response.ok(int, String)`, `Response.rateLimited(int, String)`. Why? Without them the caller writes `new Response(7, SUCCESS, "hi")` - they must remember to pass the right status and can pass the wrong one. `Response.ok(7, "hi")` sets the status automatically by construction; passing the wrong status becomes impossible. |
| Constant | `private static final long serialVersionUID = 1L` - prevents accidental version mismatch on field rename |

Both factory methods are static and return a `Response`. The first parameter is the request ID of the request being answered - pass it through from the original request so the caller can match each response to what it sent. The second parameter is a message string: for `ok` it is the result payload the client asked for; for `rateLimited` it is a message telling the client when to retry. Each factory hard-codes the `status` field automatically - `ok` sets it to `SUCCESS` and `rateLimited` sets it to `RATE_LIMITED` - so callers never have to set `RequestStatus` themselves.

## Verify
```
Response.ok(7, "hi").toString()
→ Response[requestId=7, status=SUCCESS, payload=hi]

Response.rateLimited(7, "slow down").status()
→ RATE_LIMITED

Response.ok(1, null).payload()
→ ""    ← constructor did its job
```

## Watch Out
- **Zero imports from `server/` or `client/`.** These are passports at the border - they carry nothing suspicious.
- **`private static final long serialVersionUID = 1L`.** All three modifiers are **required** - the test checks them. Skip it and one field rename silently breaks every deployed client.
- **No setters, ever.** If you want to change a field, build a new record.
- **Null-normalize ONLY in the constructor.** Sprinkling `if (payload == null)` across every reader is how NPEs escape into production at 3 AM to give you exactly the wake-up call you didn't order.

## Up Next
*Your server needs to know its own rules before it starts - things like how many requests a client is allowed per second. If someone accidentally sets that to -5, when do you think the program should catch that - and why does the timing matter?*

## Step 4: Validate Config at Startup

# ServerConfig and the Fail-Fast Guard: Refuse Invalid Settings at Startup

**Files:** `ServerConfig.java`, `ConfigGuard.java`, `ConfigException.java`

A rate limiter is only as good as its numbers. Set `maxRequestsPerWindow = -5` and the server accepts negative requests silently. Set `windowMs = 0` and it is worse: no crash, no error, just silent infinite traffic, because the window resets instantly and the limit never triggers. Your limiter becomes a decorative sticker. Validate once, at startup, and refuse to start on nonsense.

---

## Before You Code

### 1. Builder Pattern: Chainable Assembly With One Validation Gate
The pattern: `Target.builder().field1(v).field2(v).build()`. Each setter updates one field and returns `this` so the next call can chain. `build()` runs after all fields are set, has the complete picture, and is the single gate where validation fires. Setters that throw mid-chain leave the object in an unknown partial state with no useful error context.

### 2. Non-Instantiable Utility Class: Suppressing the Default Constructor
Java generates a `public` no-arg constructor for every class that does not declare one. For a utility class that should never be instantiated (only its static methods matter), declare `private ClassName() {}` explicitly. This suppresses the public default and makes `new ClassName()` a compile error anywhere it is attempted.

### 3. `ConfigGuard.require(boolean, String)`: A One-Line Precondition Check
`require` takes a boolean condition and a message. If the condition is `false`, it throws `ConfigException` with that message. If `true`, it does nothing. The caller constructs the message because only the caller knows which field is being checked and what the bad value was. `require(port > 0, "port must be 1-65535, got: " + port)` produces the exact message that makes a 4 AM incident readable without a debugger.

---

## Your Task

### `ConfigException.java` - `shared/exception/`
*Create `ConfigException` as a `RuntimeException` subclass that carries the exact bad-value message so callers know what failed and why.*
| Requirement | Detail |
|---|---|
| Class | `ConfigException extends RuntimeException` |
| Constructor | takes `String message`, calls `super(message)` |

### `ConfigGuard.java` - `shared/util/`
*Implement `ConfigGuard` as a non-instantiable utility with a single `require` method that throws `ConfigException` when a condition is false.*
| Requirement | Detail |
|---|---|
| Class | `ConfigGuard` - **utility class, should not be instantiated** |
| Constructor | Private, no arguments - prevents anyone from instantiating the class. |
| Method | A public static method named `require` that takes a boolean condition and a String message, returns nothing. Throws `ConfigException` with that message if the condition is false; does nothing if true. Why? Without the message, a failed validation throws a generic error with no clue what went wrong. The caller passes it - `require(port > 0, "port must be 1-65535, got: " + port)` - because only the caller knows which field is being checked and what the bad value was. |

### `ServerConfig.java` - `server/config/`
*Build `ServerConfig` as an immutable value class using a fluent `Builder` where validation runs once in `build()` via `ConfigGuard.require()`, rejecting nonsense numbers before the server starts.*
| Requirement | Detail |
|---|---|
| Fields | Six **public final** fields: `port`, `socketTimeoutMs`, `maxRequestsPerWindow`, and `backlogSize` are integers; `windowMs` and `serverRunDurationMs` are longs. Public so they are read directly - no getters. Final so they cannot be changed after construction. |
| **`Builder` nested class** | Inside `ServerConfig`, declare a public static nested class named `Builder`. It holds its own copy of the same six fields (`port`, `socketTimeoutMs`, `maxRequestsPerWindow`, `windowMs`, `backlogSize`, `serverRunDurationMs`) with the defaults already assigned so that calling `build()` immediately works without any extra configuration. |
| Constructor | Private, takes a `Builder` as its only argument. Copies all validated Builder values into the corresponding final fields - the only path to a fully constructed `ServerConfig`. Why? Without it, callers could write `new ServerConfig(9090, 30000, 10, 60000, 50)` - five raw ints with no validation, passed in any order. Private + takes `Builder` means the only path to a `ServerConfig` is through `build()`, which validates every field first. |
| Entry | A public static method named `builder` that takes no arguments and returns a new `Builder` instance. |
| Builder setters | One setter per field, named exactly after the field - `port(...)`, `socketTimeoutMs(...)`, `maxRequestsPerWindow(...)`, `windowMs(...)`, `backlogSize(...)`, `serverRunDurationMs(...)`. No `set` prefix. Each updates one field and makes the next call chainable. |
| `build()` | A method on `Builder` that **validates all fields** and returns a fully constructed, immutable `ServerConfig`; throws `ConfigException` on any invalid value. |

### Validation rules in `build()`
| Field | Rule | Message |
|---|---|---|
| `port` | `1..65535` | `"port must be 1-65535, got: " + port` |
| `socketTimeoutMs` | `> 0` | `"socketTimeoutMs must be > 0, got: " + socketTimeoutMs` |
| `maxRequestsPerWindow` | `> 0` | `"maxRequestsPerWindow must be > 0, got: " + maxRequestsPerWindow` |
| `windowMs` | `> 0` | `"windowMs must be > 0, got: " + windowMs` |
| `backlogSize` | `> 0` | `"backlogSize must be > 0, got: " + backlogSize` |
| `serverRunDurationMs` | `-1` or `1..60000` | `"serverRunDurationMs must be -1 (infinite) or 1-60000, got: " + serverRunDurationMs` |

**Note on `serverRunDurationMs`:** In a real production server, the accept loop runs indefinitely until the process is stopped by the OS or an operator. `serverRunDurationMs` exists only so automated tests can run the server for a bounded time without hanging. Set it to `-1` locally if you want the server to run forever while you experiment. The test harness enforces a maximum of 60 000 ms so no submission can make the tests run longer than a minute.

## Verify
```
ServerConfig.builder().build().port
→ 9090

ServerConfig.builder().port(-1).build()
→ throws ConfigException("port must be 1-65535, got: -1")

ServerConfig.builder().windowMs(0).build()
→ throws ConfigException("windowMs must be > 0, got: 0")
```

## Watch Out
- **Validate in `build()`, not in setters.** Setters must chain freely; the moment one throws, the chain breaks mid-way.
- **Error messages include the bad value.** `"port must be 1-65535, got: -1"` is a hug at 4 AM. `"invalid"` is a slap.
- **No getters.** A config is a read-only carrier. Getters add nothing but ceremony.
- **Zero-request limits are silly. Zero-ms windows are lethal.** Reject both.

## Up Next
*Your server has its rules. Now it needs to actually accept connections. What do you think a server program has to do - at the OS level - before any client can even reach it?*

## Step 5: Open a TCP Port

# Server and the Virtual-Thread Accept Loop: One OS Thread Carries Thousands of Connections

**Files:** `ServerMain.java`, `Server.java`, `ClientHandler.java` *(stub)*

A serial server can only see one client at a time. One slow client starves every other. That is accidental denial of service: the same problem the rate limiter will solve, but only after concurrency is already in place. Without a concurrent accept loop, the rate limiter cannot help clients that are still waiting to connect.

---

## Before You Code

### 1. `socket.setSoTimeout(ms)`: Making Reads Time-Bounded
Sets the maximum time `read()` or `readObject()` will block waiting for data. After `ms` milliseconds of silence, the call throws `SocketTimeoutException`. Must be called before the first read: calling it after a blocking read has already started has no effect on that read. Without it, a client that connects and then goes silent holds the handler thread forever.

### 2. `Thread.ofVirtual().name(String).start(Runnable)`: Launching a Virtual Thread
Creates and immediately starts a virtual thread. Virtual threads are mounted onto a small pool of carrier OS threads; when the virtual thread blocks on I/O, it is unmounted and the carrier is free to run another. Ten thousand clients blocked on `readObject()` cost ten thousand parked virtual threads, not ten thousand OS threads. The `.name(...)` call labels the thread: that name appears in stack traces and is the only way to identify which client a thread was handling when something went wrong.

### 3. `AtomicBoolean`: Cross-Thread Flag Without a Lock
A plain `boolean` modified by one thread may be cached in a CPU register and never visible to threads reading it elsewhere. `AtomicBoolean` guarantees that a write on one thread is immediately visible to reads on any other thread, without acquiring a lock. `stop()` writes `false`; the accept loop reads the flag on every iteration.

### 4. `config.serverRunDurationMs`: Bounded Runs for Testability
How long `start()` should run before returning on its own. A real TCP server runs indefinitely, but a test server that never terminates hangs the CI runner. The default is 60,000 ms. Set it to `-1` locally for infinite mode. The `serverSocket.setSoTimeout(1_000)` in the constructor makes `accept()` time out every second so the loop can re-check the deadline without requiring a client connection.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

### `ServerMain.java` - `server`
*Write `ServerMain` as the composition root - two statements: build config, start server - so `main` reads like a table of contents, not a program.*
| Requirement | Detail |
|---|---|
| Class | `ServerMain` - prevent direct instantiation (this class exists only for `main`) |
| `main` | A public static method named `main` that takes a String array argument and declares `IOException` in its throws clause. |
| Body | configure a `Server` on port 9090 with 10 max requests per 1-second window, a 30-second socket timeout, and `serverRunDurationMs(60_000L)`, then start it - no loops, no intermediate prints; `main` reads like a table of contents |
| `serverRunDurationMs` | set to `60_000L` (1 minute) in the builder chain |

### `ClientHandler.java` - stub only
*Build `ClientHandler` first - `Server` instantiates it, so it has to exist first.*
| Requirement | Detail |
|---|---|
| Fields | Two final fields: `socket` holds the client's TCP connection; `socketTimeoutMs` holds the read-timeout value to be set on that socket before any reading begins. |
| `run()` | use try-with-resources on the socket and print `"[Handler] Got connection from "` followed by the remote address |

### `Server.java` - `server.networking` *(stub)*
*Start with the stub `Server`: bind the `ServerSocket` in the constructor, add the `create` factory, and have `start()` print the listening message - no accept loop yet.*
| Requirement | Detail |
|---|---|
| Fields | Two final fields: `config` holds the `ServerConfig` this server was built from; `serverSocket` holds the open port the OS gave back. Final means assigned once in the constructor, never reassigned. |
| Constructor | Package-private, takes a `ServerConfig`, opens a `ServerSocket` bound to the config's port and backlog size, stores both fields, and calls `serverSocket.setSoTimeout(1_000)` so the accept loop wakes up every second to check the run-duration deadline. Why? Without it, `Server.create(config)` succeeds, you do more setup assuming the server is ready, then `start()` throws because the port is already taken - by then it's too late to cleanly back out. |
| Factory | A public static method named `create` that takes a `ServerConfig` and returns a new `Server`. |
| `start()` | prints `"[Server] Listening on port <port>"` - no loop yet |

### `Server.java` - extend the stub above
*Extend `Server` with the full accept loop: add the three atomic fields, implement `acceptLoop()` that hands each socket to a virtual thread, and implement `stop()`/`close()` to shut down cleanly.*
| Requirement | Detail |
|---|---|
| Implements | `AutoCloseable` |
| Field | A final `AtomicBoolean` named `running`, starting as false - the **shutdown flag**. `stop()` flips it to false; the accept loop checks it to decide whether to keep going. |
| Field | A final `AtomicInteger` named `activeConnections`, starting at zero - counts how many handler threads are currently alive. Increment when a thread starts, decrement in its `finally` block. |
| Field | A final `AtomicLong` named `totalConnectionCount`, starting at zero - a counter that only ever goes up, used to give each handler thread a unique name. Why? An `int` overflows after ~2 billion connections; on a long-running server that's not theoretical, just slow. |
| `start()` | set the running flag, print the listening message, call `acceptLoop()`, print `"[Server] Stopped."` when the loop exits |
| `tryAccept()` | returns the next accepted socket, or `null` on clean shutdown or transient I/O error |
| `acceptLoop()` | runs until stopped OR until `serverRunDurationMs` milliseconds have elapsed (if `serverRunDurationMs` is `-1`, the loop runs indefinitely until `stop()` is called); dispatches each accepted socket to a named virtual thread that runs a new `ClientHandler`; increment `activeConnections` before the thread starts and decrement it in the thread's `finally` block so the count stays accurate regardless of how the handler exits |
| `stop()` / `close()` | set the running flag to false and close the server socket if it is still open |
| Bonus | `activeConnections()` - returns the current live connection count for monitoring |

## Verify

**After writing the stub `Server`:** Run `ServerMain`. Expected behavior:
- Console shows: `[Server] Listening on port 9090`
- The process exits immediately (no accept loop yet - intentional).

**After extending `Server` with the accept loop:** Start `ServerMain` in one terminal. In a second terminal, you can write a small Java program that opens three `Socket` connections to `localhost:9090` and keeps them open for a second before closing.

Expected behavior in the server terminal:
- `[Server] Listening on port 9090` - then keeps running.
- Three lines of `[Handler] Got connection from /127.0.0.1:<port>` - one per socket.
- Order varies run to run. That's normal - that's concurrency.

## Watch Out

**Design discipline:** `main` is a table of contents, not a program. If you're writing a for-loop in `main`, stop and move it. Likewise, never do real work in the accept loop: one `read()` there and your server is serial again.

**Networking:** Ports below 1024 need root on Linux; stick with 9090. `BindException: Address already in use` means another process owns your port; pick a free port or stop the squatter, don't just try 9091 and hope. `throws IOException` on `main` is fine; a stack trace beats a silent `catch { exit(1); }` every time.

**Threads and resources:** Use `Thread.ofVirtual()`, not `new Thread()`. Virtual threads are daemon, lightweight, and the right tool for I/O-bound handlers. On `stop()`, the blocked `accept()` throws: check `serverSocket.isClosed()` first and return `null` silently, otherwise shutdown looks like a bug. Close every socket: sockets are OS resources; leak them and the kernel greets you with `Too many open files`. Name your threads: `"client-42"` in a stack trace is a gift; `"Thread-42"` is a shrug.

## Up Next
*Your handler has a live socket to the client. How do you think a Java object - like a `Request` - actually travels across a network connection to another JVM?*

## Step 6: Build the Connection Handler

# RequestProcessor, ClientHandler, and the Transport-Logic Boundary: One Interface Separates Bytes From Decisions

**Files:** `RequestProcessor.java`, `RequestHandler.java` *(skeleton)*, `ClientHandler.java`

Without the `RequestProcessor` interface, `ClientHandler` imports `RequestHandler` directly. Change the algorithm and you change the transport class. Test the algorithm and you spin up a real socket. Two unrelated things become permanently coupled, and neither can change without risk of breaking the other.

---

## Before You Code

### 1. `ObjectOutputStream` and `ObjectInputStream`: The Stream Order Rule
`ObjectOutputStream` writes a stream header the moment it is constructed. `ObjectInputStream` blocks in its constructor until it reads that header. If both sides open `ObjectInputStream` first, neither has sent a header, and both wait forever: deadlock with no exception, no timeout, no log line. Always create `ObjectOutputStream` first, call `flush()` immediately to push the header to the other side, then create `ObjectInputStream`. Wrap both in `BufferedOutputStream`/`BufferedInputStream` for efficient batched I/O.

### 2. `SocketTimeoutException` vs `EOFException`: Normal vs Abnormal Termination
`SocketTimeoutException` means the client went quiet for longer than `setSoTimeout()` allows. `EOFException` means the client disconnected cleanly. Both are normal events in a server's lifecycle and warrant no log line. An `IOException` at the top of `run()` that is neither of these signals a closed or reset connection: also expected. Only non-I/O exceptions (bugs) deserve a log line.

### 3. Expression Switches: No `break`, No Fall-Through
`switch (requestType) { case GET_TOTAL_REQUESTS -> "stub"; case GET_TOP_CLIENTS -> "stub"; case GET_AVERAGE_LATENCY -> "stub"; }`: the arrow form returns a value directly, never falls through, and requires no `break`. The compiler enforces exhaustiveness for enums: missing a case is a compile error.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

### `RequestProcessor.java` - `server/pipeline/`
*Define `RequestProcessor` first - it's the interface both `RequestHandler` and `ClientHandler` depend on.*
| Requirement | Detail |
|---|---|
| Kind | `interface` |
| Method | A single method named `handle` that takes a `Request` and returns a `Response`. Why? Without it, `Pipeline.build()` would return `RequestHandler` - every caller depends on the concrete class, and swapping the implementation would require changing every caller too. |
| Imports | only `shared.model.Request`, `shared.model.Response` |

### `RequestHandler.java` - `server/pipeline/`
*Write the `RequestHandler` skeleton: implement `RequestProcessor` with a package-private class and an expression switch that returns stub responses for all three request types.*
| Requirement | Detail |
|---|---|
| Kind | `class` implementing `RequestProcessor` - not constructable from outside `pipeline/` |
| Fields | None for now. |
| Constructor | Package-private, no arguments. |
| `handle(Request)` | use an expression switch on the request type and return a stub ok Response for each case, including the type name in the payload |

**Note:** In Step 8 you add rate-limiting logic, and in Step 10 you add analytics and logging fields. The constructor and fields here will be replaced entirely by then.

### `ClientHandler.java` - extend the Step 4 stub
*Implement the full read-process-write loop in `ClientHandler`: open streams in the correct order, loop on `serve()`, and exit cleanly on timeout or EOF.*
| Requirement | Detail |
|---|---|
| New field | A final field named `handler` of type `RequestProcessor` - stores the business logic the handler delegates each request to. |
| Constructor | Takes three arguments: the client's `Socket`, the read-timeout value as an integer named `socketTimeoutMs`, and the `RequestProcessor` to delegate requests to. |
| `run()` | manages the full connection lifecycle: configures the socket timeout, initializes the object streams, and processes requests until the connection closes or times out |
| Stream order | **output stream must be fully flushed before the input stream is opened** - the header must reach the other side before any reading begins; both streams should be buffered |
| `serve(in, out)` _(suggested)_ | processes incoming requests in a loop - reading each request, producing and writing the response - until the connection closes; you may structure this differently |
| Loop exit | `SocketTimeoutException` (client went quiet) and `EOFException` (clean disconnect) are **normal termination** - neither warrants a log line |
| `readRequest(in)` _(suggested)_ | deserializes the next incoming request; on protocol or type mismatch, records a violation message (including client address) and reports it as an `IOException`; you may inline this or name it differently |
| Outer `run()` | I/O errors at the top level signal a closed connection and are expected - only **non-I/O exceptions** deserve a log line, prefixed with `"[ClientHandler] Unexpected error: "` |

## Verify

**`ClientHandler`:** Start `ServerMain` and confirm it compiles and starts without exceptions. The full request-response loop - reading a real `Request` object and writing a real `Response` - can only be verified once the client is built in Step 11. For now, the server starting cleanly is your confirmation that the code is structurally correct.

**`RequestHandler`:** `RequestHandler` is package-private - you can add a temporary `main` method directly inside *RequestHandler.java* to test it. Call `handle(...)` with a sample `Request` and print the `payload()` and `status()`. Confirm you see the stub string and `SUCCESS`. Remove the `main` when done.

## Watch Out
- **Stream order rule is REAL.** Get it wrong once, deadlock forever, curse the JDK, then remember for life.
- **`flush()` after creating the `ObjectOutputStream`.** That's what actually sends the header. Buffered writes stay in the buffer until flushed.
- **Set the socket timeout BEFORE any read.** Setting it after the read blocks is too late.
- **Trust the constructor contract.** No defensive null-checks on `handler`. Let bugs point at their origin.
- **`IOException` at top of `run()` = client disconnected.** Not worth a stack trace. Log the *unexpected* things differently so real problems stand out.
- **No caller outside `pipeline/` should construct `RequestHandler` directly.** Step 10's `Pipeline` factory hides it entirely.
- **Interface stays tiny.** Resist adding `close()`, `metrics()`, `warmup()`. Small interfaces are refactorable interfaces.
- **Arrow switches don't need `break`.** If you're writing `break;` here, you wrote the old kind. Rewrite it.
- **Don't null-check the request.** A null from your own I/O layer is a programmer bug - let it NPE loudly at the switch and get fixed at its source.

## Up Next
*You now have a clean place for business logic to live. Think about the rate limiter itself - before writing any counting code, what should its interface look like? What does a caller hand to it, and what does it get back?*

## Step 7: Define the Rate Limiter Contract

# RateLimiter and ThrottleResult: One Interface Decouples the Algorithm From Every Caller

**Files:** `RateLimiter.java`, `ThrottleResult.java`

A rate limiter that returns `boolean` forces two separate calls: `isAllowed()` then `getRetryAfterMs()`: that are not atomic. The window state can advance between them. The caller gets a decision from one moment and a retry time from another. `ThrottleResult` bundles both values from the same consistent snapshot, making the inconsistency impossible.

---

## Before You Code

### 1. Static Factory Methods: Enforcing Valid Combinations at Construction
`ThrottleResult.allow()` and `ThrottleResult.reject(long)` are the only entry points for creating a result. Without them, every caller could write `new ThrottleResult(true, -999)`: a logically invalid combination that passes the constructor. Factories make invalid combinations non-expressible: `allow()` always sets `retryAfterMs` to `0`, `reject(ms)` always sets `allowed` to `false`. The valid state is enforced once, at the factory, not repeated at every call site.

### 2. Interface as a Strategy Contract: Callers Depend on Behavior, Not Implementation
An interface declares what a collaborator does without specifying how. `RateLimiter` declares one method: `throttle(String clientId)`. `RequestHandler` calls it and has no knowledge of whether a fixed-window, sliding-window, or token-bucket algorithm is running. Swapping the algorithm means changing one line in `Pipeline.build()`: not touching `RequestHandler`, not touching tests that depend on the interface.

---

## Your Task

### `ThrottleResult.java` - `server/throttle/`
*Create `ThrottleResult` as an immutable record with two static factories - `allow()` and `reject(long)` - so callers never construct invalid allowed+delay combinations directly.*
| Requirement | Detail |
|---|---|
| Kind | A record with two fields: `allowed` is a boolean indicating whether the request was permitted; `retryAfterMs` is a long indicating how many milliseconds the caller should wait before retrying. |
| Factory | A public static method named `allow` that takes no arguments and returns a `ThrottleResult` with `allowed` set to true and `retryAfterMs` set to zero. Why? Without a fixed value, every caller would check `if (result.allowed())` before reading `retryAfterMs`. `0` means "no wait" - callers can always read it safely without a guard. |
| Factory | A public static method named `reject` that takes a long `retryAfterMs` and returns a `ThrottleResult` with `allowed` set to false and `retryAfterMs` set to the given value. Why? Window duration is already a `long` - storing remaining time in an `int` would silently truncate on windows longer than ~24 days, giving clients a wildly wrong retry time. |

### `RateLimiter.java` - `server/throttle/`
*Define `RateLimiter` as a single-method interface that takes only a `clientId` string - keeping the algorithm hidden and every caller ignorant of which implementation is running.*
| Requirement | Detail |
|---|---|
| Kind | `interface` |
| Method | A single method named `throttle` that takes a String client ID and returns a `ThrottleResult`. |

## Verify
```
ThrottleResult.allow().allowed()          → true
ThrottleResult.allow().retryAfterMs()     → 0
ThrottleResult.reject(750).allowed()      → false
ThrottleResult.reject(750).retryAfterMs() → 750
```

## Watch Out
- **Two factories; discipline callers away from the constructor.** Factories prevent invalid combinations.
- **`0` on `allow()`, not `-1`.** Sentinels are lies.
- **`String clientId`, not `Request`.** Interface minimalism. Don't leak types across boundaries.
- **No logging in the interface or its result.** It's a pure decision object. Logging inside a strategy makes it un-swappable.

## Up Next
*The interface is defined. Now think about the counting itself - if two threads both read the same counter value and then each add 1, what do you think actually ends up in memory?*

## Step 8: Build the Rate Limiter

# WindowState and FixedWindowRateLimiter: Lock-Free Per-Client Rate Limiting With AtomicReference CAS

**Files:** `WindowState.java`, `FixedWindowRateLimiter.java`

`count++` is not one operation. It is three: read, add, write. Two threads racing on the same `count` can both read `5`, both write `6`, and one increment vanishes: silently. In a rate limiter, that means a limit of 10 requests per second occasionally lets 11 through. Under load, it lets more. That is not a rate limiter; it is a suggestion.

---

## Before You Code

### 1. `AtomicReference.compareAndSet(expected, update)`: The CAS Loop
Reads the current reference and compares it to `expected` in one uninterruptible CPU instruction. If they match, it atomically writes `update` and returns `true`. If another thread modified the reference between your read and your write, it returns `false` without writing: you loop, re-read the current value, recompute `update`, and try again. The loop terminates because at least one thread succeeds on every iteration: the thread that caused the failure is now the one that will succeed next.

### 2. `ConcurrentHashMap.computeIfAbsent(key, mappingFunction)`: Atomic Get-Or-Create
Checks whether the key is present and, if absent, runs the mapping function exactly once to produce a value, inserts it, and returns it: all as one atomic operation. `get()` followed by `put()` is not atomic: two threads can both call `get()`, both find the key absent, both create a new value, and both call `put()`: the second `put()` silently overwrites the first, discarding any counts the first `WindowState` already recorded.

### 3. Immutable Record as Atomic Payload: Why `WindowSnapshot` Is a Private Static Record
A `record` is implicitly immutable: its fields are `private final` and cannot change after construction. Wrapping `count` and `windowStart` together in one record means both fields travel together as one pointer in the `AtomicReference`. The CAS loop swaps the whole snapshot: both fields: atomically. If the fields were held in two separate `AtomicInteger` fields, no single CAS could update both at once.

---

## Your Task

### `WindowState.java` - `server/throttle/`
*Implement the CAS loop in `WindowState.throttle()` - bundle count and window-start into a single `AtomicReference<WindowSnapshot>` and swap the whole snapshot atomically, with no `synchronized`.*
| Requirement | Detail |
|---|---|
| Kind | `class` - not constructable from outside `throttle/`. Why? Without it, any class in the project could create or inspect `WindowState` directly, bypassing `FixedWindowRateLimiter` entirely - the window would no longer be controlled by the limiter. |
| Inner type | A **private static record** named `WindowSnapshot` declared inside `WindowState`. It has two fields: `count` as an integer (how many requests have been used in the current window) and `windowStart` as a long (the timestamp when the current window began). Being a record makes it immutable - both fields are final and cannot change after creation. |
| Fields | Two fields set once in the constructor and never changed: `maxRequests` as an integer (the per-window request cap) and `windowMs` as a long (the window duration in milliseconds). |
| Field | An `AtomicReference` named `state` that holds the current `WindowSnapshot`. Wrapping the snapshot in an `AtomicReference` allows the CAS loop to swap the entire snapshot - both fields together - as one atomic operation. |
| Initial value | initialize `state` with a fresh `WindowSnapshot` of count 0 and the current time as the window start |
| Constructor | Package-private, takes `maxRequests` as an integer and `windowMs` as a long. No validation here - `FixedWindowRateLimiter` has already validated those values before creating a `WindowState`. |
| Method | A package-private method named `throttle` that takes no arguments and returns a `ThrottleResult`. Implement it as a **CAS loop** - no `synchronized` keyword anywhere in this class. Why? `synchronized` on `throttle()` would let only one thread check any client's window at a time - even `alice` and `bob`, who have completely separate windows, would block each other on every request. |

### CAS loop inside `throttle()`

The loop maintains one invariant: you only commit a snapshot you computed from current state. If another thread changed state before you could commit, your `next` snapshot is stale: discard it, re-read, and recompute. At least one thread always makes progress per iteration, so the loop terminates.

| Step | Action |
|---|---|
| 1 | read the current snapshot from `state` |
| 2 | capture the current time in milliseconds |
| 3 | **if** the window has expired (elapsed >= `windowMs`) → build a next snapshot with count 1 and the current time as the new window start |
| 4 | **else if** the count is below the limit → build a next snapshot with count incremented, same window start |
| 5 | **else** → window is full; return `ThrottleResult.reject(...)` with the remaining ms in the window - no CAS needed |
| 6 | attempt to atomically swap current → next; if successful, return `ThrottleResult.allow()` |
| 7 | **else** → another thread changed state first; loop back to step 1 with the updated snapshot |

### `FixedWindowRateLimiter.java` - `server/throttle/`
*Implement `FixedWindowRateLimiter` using a `ConcurrentHashMap` of per-client `WindowState` entries, relying on `computeIfAbsent` to guarantee each client gets exactly one state object under concurrent access.*
| Requirement | Detail |
|---|---|
| Kind | `class` implementing `RateLimiter` |
| Fields | Three fields: `maxRequests` as an integer, `windowMs` as a long, and `windows` as a `ConcurrentHashMap` that maps each client ID (a String) to its own `WindowState`. |
| Constructor | Public, takes `maxRequests` as an integer and `windowMs` as a long. |
| Validation | throw `ConfigException("maxRequests must be > 0, got: " + maxRequests)` when `<= 0`; same for `windowMs` |
| `throttle(clientId)` | finds or creates the per-client rate window and delegates the throttle decision to it; each client's window is independent |
| Bonus | `trackedClientCount()` → `int` - returns the number of clients currently tracked in the map (debugging / Step 12) |

## Verify

**`WindowState`:** `WindowState` is package-private - you can add a temporary `main` method directly inside *WindowState.java* to test it. Create a `WindowState(3, 1000)`, call `throttle()` four times and print `allowed()` each time - the first three should be `true`, the fourth `false`. Then sleep 1100ms and call once more - it should be `true` again (window rolled over). Remove the `main` when done.

**`FixedWindowRateLimiter`:**
```
FixedWindowRateLimiter rl = new FixedWindowRateLimiter(2, 1000);
rl.throttle("alice").allowed()  → true
rl.throttle("alice").allowed()  → true
rl.throttle("alice").allowed()  → false
rl.throttle("bob").allowed()    → true       ← bob unaffected. This is the whole point.
rl.trackedClientCount()          → 2

new FixedWindowRateLimiter(-1, 1000)
→ throws ConfigException("maxRequests must be > 0, got: -1")
```

## Watch Out
- **The entire critical section must be atomic as a unit.** Both the rollover check AND the increment must succeed together. With CAS, this is enforced by wrapping both values in one immutable snapshot - you swap the whole thing or nothing.
- **`AtomicInteger` alone isn't enough.** You can't atomically check-reset-increment across two fields with two separate atomics. `AtomicReference<WindowSnapshot>` works because the pointer swap is the single atomic operation - both fields travel together.
- **Always retry when `compareAndSet` returns `false`.** The loop is not optional - a failed CAS means another thread changed state; your `next` snapshot was based on stale data and must be recomputed.
- **The reject branch needs no CAS.** When the window is full you're not mutating state, just reading `current.windowStart()` to compute retry time. Reading a local variable is already thread-safe.
- **Nothing outside `throttle/` should construct a `WindowState` directly.**
- **No null-checks needed.** Everything is primitive. Take a well-earned breath.
- **`ConcurrentHashMap`, not `HashMap`.** No exceptions.
- **`computeIfAbsent`, not `get`+`put`.** The two-step version loses state under contention.
- **No `synchronized` anywhere in `FixedWindowRateLimiter`.** The per-client state is already thread-safe via the CAS loop in `WindowState.throttle()`. Adding `synchronized` to any method here would pin the carrier thread and collapse the virtual-thread model.
- **Validate in the constructor.** Fail before the first request, not on it.
- **Never remove entries here.** The map grows unbounded - that's a real problem, and it's the Step 12 conversation. *Awareness > premature fix.*
- **Don't null-check `clientId`.** `computeIfAbsent` NPEs with a clear message - don't move the exception one line earlier for no gain.
- **No logging in `throttle()`.** Hot path. You'll have a structured log for this soon - keep the critical path clean.

## Up Next
*You have a working rate limiter and a working request handler - but they've never interacted. Where in the request flow do you think the rate limit check should happen, and does the placement matter?*

## Step 9: Reject Before Processing

# RequestHandler With a Rate Limit Guard: Check First, Reject Before Any Work Begins

**File:** `RequestHandler.java` *(extend)*

Handler and limiter both exist. They have not met. But ordering matters: check the limiter after the work and you have built a limiter that measures cost without preventing it. Every rejected request still burns CPU on analytics queries, event log scans, and payload formatting: work that is then discarded. Check first, reject fast. That is the whole point.

---

## Before You Code

### 1. Guard Clauses and Early Returns: The Check That Prevents All Downstream Work
A guard clause is a condition at the start of a method that returns immediately if the precondition fails. "Start of the method" is what makes it a guard: it runs before any other work begins. A check in the middle of a method, or after a branch, is not a guard: it is a conditional that still allowed some work to happen before it fired.

### 2. `ThrottleResult`: The Decision and Its Context From One Consistent Snapshot
`rateLimiter.throttle(clientId)` returns both the allow/reject decision and the retry delay from the same atomic moment. Read `retryAfterMs()` on the returned result: do not call the limiter a second time. Two calls are not atomic; the window state may have advanced between them.

### 3. `Response.rateLimited(int, String)`: The Wire-Safe Rejection Response
Constructs a `Response` with `status = RATE_LIMITED`. The first argument is the `requestId` from the incoming request: callers use this to match each response to what they sent. The second argument is the message string. Include the retry time as a number adjacent to `"ms"` with no space between, so well-behaved clients can parse it programmatically.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

*Extend `RequestHandler` to add a `RateLimiter` field, rewrite `handle()` to check the limiter first, and move the switch into a private `dispatch()` method. `RequestHandler` must declare `implements RequestProcessor` - without this declaration, callers cannot use it as a `RequestProcessor` even if the method signature matches.*

| Requirement | Detail |
|---|---|
| New field | A final field named `rateLimiter` of type `RateLimiter` - the strategy that decides whether each incoming request is allowed or rejected. |
| Constructor | package-private, takes `RateLimiter`, stores it - **Step 10 will expand this to three args** |
| `dispatch(Request)` _(new private method - do this first)_ | move the step 5 switch here unchanged - still stub payloads for now; no rate-limit logic here |
| `handle(Request)` _(update after dispatch is in place)_ | replace the step 5 body: **check the rate limiter first** - if the client is over limit, return a rate-limited response immediately with the retry wait time in the message (number immediately adjacent to `ms`, no space); otherwise delegate to dispatch |

## Verify
`RequestHandler` is package-private - you can add a temporary `main` method directly inside *RequestHandler.java* to test it. Create a `FixedWindowRateLimiter(2, 1_000)`, pass it to `RequestHandler`, then call `handle(...)` three times with the same `clientId` and print the `status()` - the third should be `RATE_LIMITED` and its `payload()` should contain "Retry after". Then call once with a different `clientId` - it should be `SUCCESS`. Remove the `main` when done.

## Watch Out
- **Throttle check is line 1 of `handle()`.** Anything else = doing work you might refuse.
- **Retry-after message includes a number.** Zero cost, real value for clients that parse it.
- **Preserve `requestId` in the response.** Clients correlate by it - lose it and their tracking silently breaks.
- **No logging rejections here.** You'll have a proper structured log for this soon.

## Up Next
*Your rate limiter is making decisions - but nothing is recording them. If someone asked you "was client X actually rate-limited at 3:00 PM?", how would you answer that right now?*

## Step 10: Make Outcomes Observable

# RequestEvent, RequestLog, and AnalyticsService: Observable Decisions and O(1) Counters

**Files:** `RequestEvent.java`, `RequestLog.java`, `RequestCounters.java`, `AnalyticsService.java`

Right now the limiter silently rejects requests. No record, no counter, no way to say "yes, it worked." If a client reports being rate-limited at 3 PM, there is no log to check. That is not a system you can trust or debug. Fix: an append-only event log backed by a `ConcurrentLinkedQueue` for lock-free writes, and a `LongAdder` counter for O(1) reads: two data structures with different cost profiles for different questions.

---

## Before You Code

### 1. `ConcurrentLinkedQueue.add(E)`: Lock-Free O(1) Append
A non-blocking, thread-safe queue that uses a CAS-based linked list internally. `add()` is O(1) and never acquires a lock: multiple threads can append simultaneously without blocking each other. The event log is append-only: every request adds one event, and analytics queries read a snapshot. This access pattern is exactly what `ConcurrentLinkedQueue` is designed for.

### 2. `LongAdder.increment()` / `sum()`: Contention-Free Write-Heavy Counter
Under high concurrency, `AtomicLong.incrementAndGet()` spins on CAS failures when many threads compete for the same cache line. `LongAdder` maintains separate per-CPU-core cells and accumulates writes locally. `increment()` almost never contends. `sum()` adds the cells together at read time. For a counter incremented on every request and read occasionally for analytics, `LongAdder` eliminates the hot-path contention that makes `AtomicLong` expensive.

### 3. `List.copyOf(collection)`: Immutable Point-in-Time Copy
`List.copyOf(source)` returns an unmodifiable list containing the elements of `source` at the moment of the call. Any call to `add()` or `remove()` on the returned list throws `UnsupportedOperationException`. Future appends to the source collection do not affect the copy. Use this for `snapshot()` so analytics queries work on a stable view of the data without racing with writers.

### 4. Java Streams: Lazy Single-Pass Pipelines Over Collections
`list.stream()` creates a lazy pipeline. `.filter(predicate)` selects elements. `.collect(Collectors.groupingBy(keyFn, Collectors.counting()))` groups elements by a key function and counts each group in one pass. `.sorted(comparator).limit(n)` ranks and trims. The pipeline executes in one pass through the data; it does not build intermediate collections. Call `snapshot()` once per analytics query and pass the result to the stream.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

### `RequestEvent.java` - `shared/model/`
*Define `RequestEvent` as a six-field record that captures the complete, immutable audit trail for one request - who sent it, what they asked, when it arrived, how long it took, and whether it was allowed.*
| Requirement | Detail |
|---|---|
| Kind | `record` |
| Fields (in order) | Six fields: `requestId` as an integer, `clientId` as a String, `endpoint` as a String, `timestampMs` as a long, `latencyMs` as a long, and `status` as a `RequestStatus`. |

### `RequestCounters.java` - `server/store/`
*Implement `RequestCounters` with two `LongAdder` fields - one per outcome - so allowed and rejected totals are maintained in O(1) without scanning the event queue.*
| Requirement | Detail |
|---|---|
| Fields | Two final `LongAdder` fields: `allowedRequests` counts requests that were permitted; `rejectedRequests` counts requests that were rate-limited. Keeping them separate lets you read either total in **O(1)**. |
| Method | `incrementAllowed()` - increment the allowed count by one |
| Method | `incrementRejected()` - increment the rejected count by one |
| Method | `allowedRequests()` → `long` - return the running total of allowed requests |
| Method | `rejectedRequests()` → `long` - return the running total of rejected requests |
| Method | `totalRequests()` → `long` - return the combined total of allowed and rejected requests |
| Constructor | No-arg constructor - `RequestLog` creates one internally; `RequestCounters` must have a zero-arg constructor for that to work. Why? Without it, callers that only need totals would get access to the raw event queue too - `RequestCounters` lets `RequestLog` expose counts without exposing the events. |

### `RequestLog.java` - `server/store/`
*Build `RequestLog` backed by a `ConcurrentLinkedQueue` for lock-free appends and a `RequestCounters` for O(1) reads - `record()` updates both so the log and counters are always in sync.*
| Requirement | Detail |
|---|---|
| Fields | Two final fields: `events` is a `ConcurrentLinkedQueue` of `RequestEvent` objects (the append-only log); `counters` is a `RequestCounters` instance that tracks totals in **O(1)**. |
| Constructor | No-arg constructor - initializes a fresh `ConcurrentLinkedQueue` and a fresh `RequestCounters`. Tests construct `RequestLog` directly with `new RequestLog()`. |
| `record(RequestEvent)` | appends the event to the log and **updates the appropriate outcome counter** so the log and counters always stay in sync |
| `snapshot()` | returns a `List<RequestEvent>` - an **immutable point-in-time copy** of all recorded events. The returned list must be unmodifiable (the `copyOf` method of the `List` class works); any attempt to call `add()` on it must throw `UnsupportedOperationException`. Subsequent calls to `record()` must NOT affect a previously returned snapshot. Why? A mutable snapshot lets callers add or remove events and corrupt the log's history - the snapshot is a point-in-time view, not a handle into the log. |
| `counters()` | returns the live `RequestCounters` instance - the same object every time, not a copy. The caller's reference will reflect future `record()` calls because both share the same object. |

### `AnalyticsService.java` - `server/analytics/`
*Implement `AnalyticsService` so `getTotalRequests()` reads the pre-computed counter in O(1) while `getTopClients()` and `getAverageLatency()` operate on a stable `snapshot()` using a single Stream pipeline pass.*
| Requirement | Detail |
|---|---|
| Constant | A public static final integer named `topN` set to 5 - controls how many top clients `getTopClients()` returns. |
| Field | A final field named `store` of type `RequestLog` - the source of all events and counters that the analytics methods query. |
| Constructor | Public, takes a `RequestLog` and stores it in the `store` field. |
| `getTotalRequests()` → `long` | **O(1)**: reads from the pre-computed counter; no event scan |
| `getTopClients()` → `Map<String, Long>` | **O(n)**: returns the top N clients ranked by **successful (non-rate-limited) request volume**, highest first, in a map that preserves that rank order. Only `SUCCESS` events count toward a client's score - `RATE_LIMITED` events are excluded. |
| `getAverageLatency()` → `double` | **O(n)**: compute the mean of all recorded latency values; return `0.0` when the log is empty |
| Suggested helper | `<K> Map<K, Long> rankByCount(int n, Function<RequestEvent, K> keyExtractor)` |
| How to implement `getTopClients()` | Call `snapshot()` once, then build a Stream pipeline: **filter to `SUCCESS` events only**, group by `clientId`, count each group, sort by count descending, limit to `topN`, and collect into a map that preserves rank order |
| How to implement `getAverageLatency()` | Call `snapshot()` once, then build a Stream pipeline: map each event to its `latencyMs`, compute the average, and return `0.0` when the log is empty |

## Verify

**`RequestLog`:**
```
RequestLog log = new RequestLog();
log.record(new RequestEvent(1, "alice", "GET_TOTAL_REQUESTS", 0L, 5L, SUCCESS));
log.record(new RequestEvent(2, "alice", "GET_TOTAL_REQUESTS", 0L, 3L, RATE_LIMITED));

log.counters().totalRequests()      → 2
log.counters().allowedRequests()    → 1
log.counters().rejectedRequests()   → 1
log.snapshot().size()               → 2
log.snapshot().add(...)             → UnsupportedOperationException  (immutable copy)
```

**`AnalyticsService`:**
```
// After recording: alice×5 SUCCESS, bob×3 SUCCESS, carol×1 SUCCESS
service.getTotalRequests()   → 9
service.getTopClients()      → { "alice"=5, "bob"=3, "carol"=1 }  (rank order preserved)
service.getAverageLatency()  → some non-negative double

// RATE_LIMITED events are logged but do NOT count toward top-client rank:
// alice×1 SUCCESS + alice×2 RATE_LIMITED, bob×2 SUCCESS
service.getTopClients()      → { "bob"=2, "alice"=1 }  (alice's RATE_LIMITED events excluded)

// Empty store:
service.getAverageLatency()  → 0.0        (NOT NaN, NOT NPE)
service.getTopClients()      → {}
```

## Watch Out
- **`ConcurrentLinkedQueue`, not `CopyOnWriteArrayList`.** COW is a per-write O(n) tragedy under sustained load.
- **`LongAdder` over `AtomicLong` for hot counters.** Same API, better contention behavior. Free insurance.
- **`snapshot()` returns immutable copy.** Trades memory for correctness - analytics can't race with writers.
- **Record rate-limited requests too.** Every outcome - `SUCCESS` and `RATE_LIMITED` - goes into `RequestLog` and into the counters. Skipping them turns audit into partial audit. But `getTopClients()` ranks by **successful volume only**: a client that gets rejected 1000 times and allowed once ranks at 1, not 1001.
- **Don't log inside `record()`.** Hot path. No I/O.
- **Total via counter, not `snapshot().size()`.** The counter is O(1); the snapshot is O(n) with a full array copy. Free the fast path.
- **`.orElse(0.0)`, not `.getAsDouble()`.** Empty averages need a default, not an exception.
- **`LinkedHashMap` in the final collector.** A `HashMap` scrambles rank. Silently. Rank IS the answer.
- **Call `snapshot()` once per query.** Don't allocate two copies.

## Up Next
*You now have a rate limiter, an analytics service, and a request handler - all built independently. How do you think these pieces should be connected together, and where should that wiring live?*

## Step 11: Wire Everything Together

# Pipeline, RequestHandler (Final), and Server (Final): One Factory Owns All Wiring

**Files:** `Pipeline.java`, `RequestHandler.java` *(finalize)*, `Server.java` *(finalize)*

Assembly logic has to live somewhere. Put it in `Server` and `Server` imports every concrete class in the codebase. Put it in `ServerMain` and `main` stops being a table of contents. Put it in a dedicated factory and exactly one file owns the wiring: every other file stays ignorant of what it does not need to know.

---

## Before You Code

### 1. `System.nanoTime()` vs `System.currentTimeMillis()`: Monotonic Duration vs Wall-Clock Timestamp
`nanoTime()` is monotonic: it never jumps backward, making it safe for measuring elapsed time. Its origin is arbitrary: it cannot represent a calendar moment. `currentTimeMillis()` is wall-clock time: it represents a real calendar instant, but it can jump backward during NTP clock adjustments. Use `currentTimeMillis()` for event timestamps (when did this happen?). Use `nanoTime()` for latency measurements (how long did this take?). Mixing them up produces negative latencies during clock adjustments.

### 2. Constructor Injection: The Handler Declares Its Needs, the Factory Provides Them
Constructor injection means a class receives its collaborators as constructor arguments rather than constructing them internally. The class declares what it needs: `RateLimiter`, `AnalyticsService`, `RequestLog`. The factory creates and provides them. Tests inject fakes. Production code injects real implementations. The handler has no knowledge of how its collaborators were constructed.

### 3. `Pipeline.build()` Returns `RequestProcessor`, Not `RequestHandler`: Hiding the Implementation
The return type of a factory method is the contract callers see. Returning `RequestProcessor` means callers can only call `handle()`. Returning `RequestHandler` would expose all of `RequestHandler`'s concrete methods: including any package-private ones visible within `pipeline/`. Swap the implementation and callers break. The interface return type prevents that.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

### `RequestHandler.java` - finalize
*Finalize `RequestHandler` with all three constructor fields, measure latency using `nanoTime`, record every outcome to the store, and route each query type to the matching analytics method.*
| Requirement | Detail |
|---|---|
| Fields | Three final fields: `rateLimiter` of type `RateLimiter` (the throttling strategy), `analytics` of type `AnalyticsService` (for answering stat queries), and `store` of type `RequestLog` (for recording every request outcome). |
| Constant | A private static final long named `nsPerMs` set to 1,000,000 - used to convert nanosecond durations to milliseconds when computing latency. |
| Constructor | package-private, takes all three |
| `handle(Request)` | capture the start time with `nanoTime()` before processing; call the processing logic to get a response; compute elapsed nanoseconds after it returns, divide by `nsPerMs` to convert to milliseconds; build a `RequestEvent` from the request fields, the computed latency, and the response status; record it to the store; return the response |
| `dispatch(Request)` | replace the stub - routes each request type to its analytics method and formats the result as the response payload: total requests as a plain number, top clients as the map's string form, average latency as a two-decimal float with `"ms"` suffix |
| Suggested helper | Consider extracting a private `process(Request)` method that runs the throttle check and delegates to `dispatch` on success - this keeps `handle` focused solely on timing and recording |

### `Pipeline.java` - `server/pipeline/`
*Wire the three components together inside `Pipeline.build()` and return the fully assembled `RequestProcessor` - so `Server` and `ServerMain` never import a concrete class.*
| Requirement | Detail |
|---|---|
| Class | `Pipeline` - **cannot be instantiated** (factory, not an object) |
| Method | A public static method named `build` that takes a `ServerConfig` and a `RequestLog`, wires all components together internally, and returns the fully assembled result as a `RequestProcessor` - not as the concrete `RequestHandler` type. |
| Body | wires a `FixedWindowRateLimiter`, an `AnalyticsService`, and a `RequestHandler` together from the provided config and store; returns the assembled pipeline as a `RequestProcessor` |
| Return type | **interface** `RequestProcessor` - not `RequestHandler`. Why? Returning `RequestHandler` would force `Server` to know about the concrete class - swap the implementation and every caller that stored a `RequestHandler` breaks. |

### `Server.java` - finalize
*Finalize `Server` by adding a `RequestProcessor` field and two constructors - one that accepts a pre-built processor for tests, one that delegates to `Pipeline.build` for production.*
| Requirement | Detail |
|---|---|
| New field | A final field named `handler` of type `RequestProcessor` - the assembled pipeline that each `ClientHandler` delegates requests to. |
| Constructor | Package-private, takes a `ServerConfig` and a `RequestProcessor` and stores both. This is the **internal wiring constructor** that both public entry points delegate to. Why? Used directly by tests and by the public constructor - it accepts a pre-assembled `RequestProcessor` so callers that already have one don't go through `Pipeline.build()` again. |
| Constructor | Public, takes a `ServerConfig` and a `RequestLog`. Calls `Pipeline.build` to assemble the processor, then delegates to the internal constructor. Why? Callers with a `RequestLog` in hand get a `Server` in one step without having to call `Pipeline.build()` themselves. |
| Factory | A public static method named `create` that takes a `ServerConfig`, creates a fresh `RequestLog`, delegates to the public constructor, and returns a `Server`. |
| Accept loop | pass `handler` when constructing `ClientHandler` |

## Verify
Start `ServerMain` and confirm it boots cleanly - no exceptions, prints `[Server] Listening on port 9090`.

Full end-to-end verification - sending real requests and reading responses - is done in Step 11 once the client is built.

## Watch Out
- **`nanoTime()` for durations, `currentTimeMillis()` for timestamps.** Wrong choice = negative latencies during clock adjustments.
- **`Pipeline.build` returns `RequestProcessor` (interface).** Callers never see the concrete class. Swappable internals.
- **Record AFTER `process()` returns.** Latency includes throttle cost. Honest measurement.
- **`Pipeline` is a namespace, not an object.** It should not be instantiable.

## Up Next
*Your server is complete. Now think about the other side - what does a client program need in order to connect to your server and send a request?*

## Step 12: Build a Client and Fire a Burst

# ConnectionChannel, ManagedConnection, and Client: Three Classes That Together Build a Reusable TCP Client

**Files:** `ConnectionChannel.java`, `ManagedConnection.java`, `Client.java`, `ClientMain.java`

The server works. Nothing is talking to it. A single class that mixes stream management, socket lifecycle, and client identity cannot be tested or changed without touching all three concerns at once. Split into three focused classes: one owns the streams, one owns the socket, one owns the identity.

---

## Before You Code

### 1. `ObjectOutputStream` Before `ObjectInputStream`, Then `flush()`: The Stream Order Rule
`ObjectOutputStream` writes a stream header the moment it is constructed. `ObjectInputStream` blocks in its constructor waiting to read that header. If both sides open `ObjectInputStream` first, both block waiting for a header that neither has sent: deadlock with no exception. Create `ObjectOutputStream` over `BufferedOutputStream` first, call `flush()` immediately to push the header to the other side, then create `ObjectInputStream` over `BufferedInputStream`. The same rule applies on the client side.

### 2. `Socket.isClosed()`: Local State Only, Not Remote State
Returns `true` if you have explicitly closed the socket on your side. Returns `false` in every other case, including when the remote side has crashed, closed, or been killed. TCP does not notify you that the remote side is gone. You only learn about it when you try to use the connection and receive an `IOException`. Retry exactly once on `IOException` to distinguish a stale connection from a down server.

### 3. `AtomicInteger.incrementAndGet()`: Unique IDs Without a Lock
`++counter` is three operations: read, add, write. Two threads can both read `5`, both compute `6`, and both send a request with the same ID. `AtomicInteger.incrementAndGet()` executes all three as one uninterruptible CPU instruction. Guaranteed unique IDs under any concurrency.

### 4. `AutoCloseable` and try-with-resources: Guaranteed Resource Cleanup
Declare a resource in the `try(...)` header and `close()` is called exactly once when the block exits, whether it exits normally, via exception, or via early return. Without it, an exception in the body skips the manual `close()` call and leaks the file descriptor. The socket stays open until the process exits.

---

## Your Task

**Encapsulation note:** Keep fields private - don't expose class internals to other packages. The spec shows the type and `final` constraint; the access level is your call, but private is the right default.

### `ConnectionChannel.java` - `client/networking/`
*Implement `ConnectionChannel` as the low-level stream pair - open output first, flush, then input, and expose a single `exchange(Request)` method that writes a request and reads back the response.*
| Requirement | Detail |
|---|---|
| Kind | `class` - not constructable from outside `networking/`. Why? External code goes through `Client` - package-private makes that boundary a compile-time guarantee, not just a convention that anyone can ignore. |
| Fields | Two final fields: `in` of type `ObjectInputStream` (for reading deserialized objects arriving from the socket) and `out` of type `ObjectOutputStream` (for writing serialized objects to the socket). |
| Static factory | A package-private static method named `open` that takes a `Socket` and returns a `ConnectionChannel`. Create the `ObjectOutputStream` over a `BufferedOutputStream` first - Why? `OIS`'s constructor blocks until it reads the stream header from the wire - if both sides open `OIS` first, neither sends the header and both wait forever. - then call `flush()` immediately - Why? `OOS` buffers the stream header internally - without `flush()` the other side's `OIS` blocks waiting for bytes that are sitting in a buffer, not on the wire. - then create the `ObjectInputStream` over a `BufferedInputStream`. Construct and return a new `ConnectionChannel` holding both. Declares `IOException` in its throws clause. |
| Method | A method named `exchange` that takes a `Request`, writes it to the output stream, flushes to ensure it is sent, then reads and returns the `Response`. Declares `IOException` in its throws clause. |
| Error mapping | catch `ClassNotFoundException` and `ClassCastException` from deserialization and rethrow as `IOException` with a message indicating an unexpected response type from the server |

### `ManagedConnection.java` - `client/networking/`
*Build `ManagedConnection` to own the socket lifecycle - persistent mode reuses the channel and retries once on `IOException`; one-shot mode opens and closes a fresh socket per call.*
| Requirement | Detail |
|---|---|
| Kind | `class` - not constructable from outside `networking/` |
| Fields | Four final fields set at construction: `host` as a String, `port` as an integer, `connectTimeoutMs` as an integer, and `readTimeoutMs` as an integer. Two mutable fields that are null until `connect()` is called: `persistentSocket` of type `Socket` and `persistentChannel` of type `ConnectionChannel`. |
| `connect()` | opens and configures a fresh socket to the server (applying connect and read timeouts), initializes the stream channel on it, and stores both as the persistent connection; if channel setup fails, the socket is cleaned up before the error propagates. Why? If `ConnectionChannel.open()` throws, the socket is open but unusable - not closing it leaks a file descriptor. |
| `close()` | closes any open connection; safe to call before `connect()` was ever called, and safe to call more than once - both are **no-ops** |
| `send(Request)` | sends the request over the persistent channel if connected, or a fresh one-shot socket otherwise; **transparently recovers from a stale connection with exactly one reconnect attempt** before propagating failure. Why? One retry distinguishes a stale connection (recoverable) from a down server (not recoverable) - more retries loop indefinitely when the server is gone. |
| `openSocket()` _(suggested)_ | opens and configures a fresh socket to the server with the configured connect and read timeouts - if extracted as a helper, `connect()` and the one-shot path in `send()` both call it; otherwise inline the logic directly in each |

### `Client.java` - `client/networking/`
*Create `Client` as the public API - an `AutoCloseable` with a stable `clientId`, an `AtomicInteger` request counter for unique IDs, and a `send(Type)` method that delegates to `ManagedConnection`.*
| Requirement | Detail |
|---|---|
| Class | `Client implements AutoCloseable` |
| Constants | Two public static final integers: `defaultConnectTimeoutMs` set to 5,000 and `defaultReadTimeoutMs` set to 10,000 - used by the shorter constructor that does not take explicit timeout values. |
| Fields | Three fields: `clientId` as a final String (sent with every request to identify this client); `requestCounter` as a final `AtomicInteger` starting at zero (incremented on each send to produce a unique request ID); and `conn` as a final `ManagedConnection` (handles the socket lifecycle). |
| Constructor A | Takes a host String, a port integer, and a client ID String. Uses the **default timeout constants** for both connect and read timeouts. |
| Constructor B | Takes a host String, a port integer, a client ID String, a connect-timeout integer, and a read-timeout integer. The full-control version with explicit timeouts. |
| `connect()` | opens the connection and **returns this client** for method chaining |
| `close()` | delegates to `conn.close()` - safe to call when the client was never connected, and safe to call more than once (idempotent). |
| `send(Request.Type type)` | assigns a unique ID to a new request, sends it, and returns the server's response |

### `ClientMain.java` - `client`
*Write `ClientMain` as the burst entry point - parse two optional args, open a persistent `Client`, fire `count` requests in a tight loop, and print each response so the rate limiter's decisions are visible.*
| Requirement | Detail |
|---|---|
| Class | `ClientMain` - **prevent direct instantiation** |
| `main` | `main(String[] args)` - hardcoded `host="localhost"`, `port=9090` |
| Args | parse the first argument as the client ID (default `"demo-client"`) and the second as the request count (default `5`); both are optional |
| Behavior | open a `Client` in try-with-resources, call `connect()` for a persistent connection, loop to send the specified number of `GET_TOTAL_REQUESTS` requests, and print each response |
| Print format | `"[<status>] req#<i> -> <payload>"` |
| Outer catch | catch `ConnectException` and print `"[Error] Cannot connect to <host>:<port> - is the server running?"`, then return |
| Inner catch | catch `SocketTimeoutException` and print a timeout message; catch other `IOException` with the format `"[Error] req#<i> failed: ..."` and continue the loop |
| Header | `"=== Sending <count> GET_TOTAL_REQUESTS as '<clientId>' to <host>:<port> ==="` |

## Verify

**`Client` (unit check):**
```
try (Client c = new Client("localhost", 9090, "alice").connect()) {
    Response r1 = c.send(GET_TOTAL_REQUESTS);   // requestId = 1
    Response r2 = c.send(GET_TOTAL_REQUESTS);   // requestId = 2
}
// One-shot mode (no explicit connect):
Client c = new Client("localhost", 9090, "bob");
c.send(GET_AVERAGE_LATENCY);   // opens, uses, closes a fresh socket
```

**`ClientMain` - How to test manually:**

**Step 1 - Start the server**
```
ServerMain
```
The server starts with the limit: 1 request allowed per 60-second window per client.

**Step 2 - Run the client**
```
ClientMain
```
(No args means `clientId="demo-client"`, count=5.)

**Expected output:**
```
=== Sending 5 GET_TOTAL_REQUESTS as 'demo-client' to localhost:9090 ===
[SUCCESS]      req#1 -> 1
[RATE_LIMITED] req#2 -> Rate limited. Retry after 59843ms
[RATE_LIMITED] req#3 -> Rate limited. Retry after 59821ms
[RATE_LIMITED] req#4 -> Rate limited. Retry after 59798ms
[RATE_LIMITED] req#5 -> Rate limited. Retry after 59776ms
```

req#1 passes, req#2 - 5 are blocked. **That's your limiter working.** The first request consumed the one allowed slot in the 60-second window - every request after that is turned away until a new window opens.

## Watch Out

**Protocol:** `ObjectOutputStream` must be constructed *before* `ObjectInputStream` on both sides; each blocks waiting for the other's stream header. Get this wrong and both sides wait forever: deadlock with no error, no timeout. `Socket.isClosed()` reports your local state only; retry once on `IOException` to detect a half-open connection, no more.

**Thread safety:** Use `AtomicInteger` for the request counter, not `int`. `int++` under concurrent use silently produces duplicate IDs. Never share one `Client` across threads writing simultaneously: two threads on the same `ObjectOutputStream` corrupts the wire protocol; one `Client` per thread.

**Resource management:** If socket construction throws mid-way through `ConnectionChannel`, close the socket before rethrowing: partial construction leaks the descriptor. Wrap `Client` in try-with-resources so the socket closes cleanly regardless of how the block exits.

**Testing discipline:** No load-testing framework; a `for` loop is the whole deliverable. No `Thread.sleep` between requests: the burst is the test. Catch `ConnectException` outside the request loop, not inside: otherwise you get 5 identical error lines instead of one clear message. Print the request number; without it, 5 lines of `[RATE_LIMITED]` with no way to tell #1 from #5.

## Up Next
*You've seen what happens when one client sends too many requests. What do you think should happen to a completely different, well-behaved client at the same time - should it be affected at all?*

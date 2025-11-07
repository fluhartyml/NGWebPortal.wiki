# Technical Details

This document provides in-depth technical information about NGWebPortal's architecture, implementation, and design decisions.

## Architecture Overview

### High-Level Architecture

NGWebPortal follows a modular SwiftUI architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│                  SwiftUI Application                │
├─────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │ Server Panel │  │  DDNS Panel  │  │  Config  │ │
│  └──────────────┘  └──────────────┘  └──────────┘ │
├─────────────────────────────────────────────────────┤
│              Application State (AppState)           │
├─────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │VaporServer   │  │ DDNSService  │  │ Logging  │ │
│  └──────────────┘  └──────────────┘  └──────────┘ │
├─────────────────────────────────────────────────────┤
│         Vapor Web Framework (HTTP Server)           │
└─────────────────────────────────────────────────────┘
```

### Component Breakdown

**Presentation Layer:**
- SwiftUI views for UI
- Split-view navigation
- Real-time status updates
- User interactions

**State Management:**
- Centralized AppState (@Observable)
- Server state (VaporServer)
- DDNS state (DDNSService)
- User preferences

**Business Logic:**
- Web server operations
- DDNS update logic
- File serving
- API endpoints

**Infrastructure:**
- Vapor framework
- File I/O
- Network operations
- System integration

## Technology Stack Details

### Swift 6.0

**Key Features Used:**
- Modern concurrency (async/await)
- @MainActor isolation
- Sendable protocol
- Data race safety
- Structured concurrency

**Concurrency Model:**
```swift
@MainActor
@Observable
class VaporServer {
    func start(on port: Int) async throws {
        // Async server startup
    }
}

// Usage with structured concurrency
Task {
    try await vaporServer.start(on: 8080)
}
```

### SwiftUI

**UI Framework:**
- Declarative UI
- State-driven updates
- Platform-native controls
- Adaptive layouts

**Key SwiftUI Features:**
- @Observable macro (Swift 5.9+)
- NavigationSplitView
- List and Form
- Button and Toggle
- Color and styling

**Example View:**
```swift
struct ServerContentView: View {
    @Environment(AppState.self) private var appState

    var body: some View {
        VStack {
            if appState.vaporServer.isRunning {
                StatusView(status: .running)
            } else {
                StatusView(status: .stopped)
            }
        }
    }
}
```

### Vapor Framework

**Version:** 4.89.0+

**Core Components:**

**Application:**
```swift
let app = try await Application.make(env)
app.http.server.configuration.hostname = "0.0.0.0"
app.http.server.configuration.port = 8080
```

**FileMiddleware:**
```swift
app.middleware.use(
    FileMiddleware(publicDirectory: publicPath)
)
```

**Routing:**
```swift
app.get { req async throws -> Response in
    return try await req.fileio.asyncStreamFile(at: indexPath)
}

app.get("api", "status") { req async in
    return ["status": "online"]
}
```

**Server Lifecycle:**
- Initialization
- Configuration
- Route setup
- Startup (async)
- Running (background task)
- Shutdown (graceful)

## Core Components

### AppState

Central state management using Swift 6.0 @Observable.

**File:** `Backbone/AppState.swift`

**Responsibilities:**
- Application-wide state
- VaporServer instance
- DDNSService instance
- Debug message queue
- User preferences

**Implementation:**
```swift
@MainActor
@Observable
class AppState {
    var vaporServer: VaporServer
    var ddnsService: DDNSService
    var debugMessages: [DebugMessage] = []
    var appearanceMode: AppearanceMode = .system

    func addDebugMessage(_ text: String, type: MessageType) {
        let message = DebugMessage(
            text: text,
            type: type,
            timestamp: Date()
        )
        debugMessages.append(message)
    }
}
```

**State Propagation:**
- Changes automatically update UI
- No manual refresh needed
- Type-safe state access

### VaporServer

HTTP server implementation using Vapor framework.

**File:** `Vapor/VaporServer.swift`

**Key Features:**
- Asynchronous startup/shutdown
- Static file serving
- API endpoints
- Error handling
- Status reporting

**Server Configuration:**
```swift
@MainActor
@Observable
class VaporServer {
    private var app: Application?
    private var serverTask: Task<Void, Error>?
    var isRunning = false
    var port: Int = 8080
    weak var appState: AppState?

    func start(on port: Int) async throws {
        // Create Vapor application
        let env = try Environment.detect()
        let app = try await Application.make(env)

        // Configure network binding
        app.http.server.configuration.hostname = "0.0.0.0"
        app.http.server.configuration.port = port

        // Setup middleware and routes
        configureMiddleware(app)
        configureRoutes(app)

        // Start server
        try await app.startup()
        isRunning = true

        // Keep running
        serverTask = Task {
            try await app.running?.onStop.get()
        }
    }
}
```

**File Serving:**
- FileMiddleware for static files
- Automatic MIME type detection
- Efficient file streaming
- Root path handling

**API Endpoints:**
- `/api/status` - Server status
- `/api/info` - Server information
- Extensible endpoint system

### DDNSService

Dynamic DNS update service supporting DuckDNS.

**File:** `DDNS/DDNSService.swift`

**Architecture:**
- Timer-based periodic updates
- IP change detection
- Multiple IP detection services
- Provider abstraction

**Implementation:**
```swift
@MainActor
class DDNSService {
    private var updateTimer: Timer?
    var isRunning = false
    var lastUpdateTime: Date?
    var lastStatus: String = "Idle"
    var currentIP: String?

    var domain: String = ""
    var token: String = ""
    var updateInterval: TimeInterval = 300

    func start() {
        // Immediate update
        Task {
            await performUpdate()
        }

        // Schedule periodic updates
        updateTimer = Timer.scheduledTimer(
            withTimeInterval: updateInterval,
            repeats: true
        ) { [weak self] _ in
            Task { @MainActor in
                await self?.performUpdate()
            }
        }
    }
}
```

**IP Detection:**
- Primary: api.ipify.org
- Fallback 1: icanhazip.com
- Fallback 2: ifconfig.me

**DuckDNS Integration:**
```swift
private func updateDuckDNS(ip: String) async -> Bool {
    let urlString = """
    https://www.duckdns.org/update?\
    domains=\(domain)&\
    token=\(token)&\
    ip=\(ip)
    """

    guard let url = URL(string: urlString) else {
        return false
    }

    do {
        let (data, _) = try await URLSession.shared.data(from: url)
        if let response = String(data: data, encoding: .utf8)?
            .trimmingCharacters(in: .whitespacesAndNewlines) {
            return response == "OK"
        }
    } catch {
        return false
    }

    return false
}
```

### Debug Ticker

Real-time logging UI component.

**File:** `Debug/DebugTickerView.swift`

**Features:**
- Color-coded messages
- Auto-scrolling
- Timestamp display
- Type filtering

**Message Types:**
```swift
enum MessageType {
    case info    // Blue
    case success // Green
    case warning // Yellow
    case error   // Red
}

struct DebugMessage {
    let text: String
    let type: MessageType
    let timestamp: Date
}
```

**UI Implementation:**
```swift
struct DebugTickerView: View {
    @Environment(AppState.self) private var appState

    var body: some View {
        ScrollViewReader { proxy in
            ScrollView {
                LazyVStack(alignment: .leading, spacing: 4) {
                    ForEach(appState.debugMessages) { message in
                        HStack {
                            Text(message.timestamp, style: .time)
                                .foregroundColor(.secondary)
                            Text(message.text)
                                .foregroundColor(message.type.color)
                        }
                        .id(message.id)
                    }
                }
            }
            .onChange(of: appState.debugMessages.count) {
                if let last = appState.debugMessages.last {
                    proxy.scrollTo(last.id)
                }
            }
        }
    }
}
```

### File Structure Manager

Manages the Nightgard.root directory structure.

**File:** `Backbone/NightgardFileStructure.swift`

**Responsibilities:**
- Public folder location
- Path management
- Directory validation

**Implementation:**
```swift
@MainActor
class NightgardFileStructure {
    static let shared = NightgardFileStructure()

    var nightgardRoot: URL? {
        FileManager.default.homeDirectoryForCurrentUser
            .appendingPathComponent("Nightgard.root")
    }

    var publicFolder: URL? {
        nightgardRoot?.appendingPathComponent("public")
    }
}
```

## Data Flow

### Server Lifecycle

**Startup Sequence:**
```
User clicks "Start Server"
    ↓
ServerContentView calls vaporServer.start()
    ↓
VaporServer.start() async throws
    ↓
Create Vapor Application
    ↓
Configure network binding (0.0.0.0:8080)
    ↓
Setup FileMiddleware
    ↓
Configure routes
    ↓
Call app.startup()
    ↓
Wait for server listening
    ↓
Set isRunning = true
    ↓
UI updates to "Running" state
    ↓
Create background task for server
    ↓
Debug ticker shows success
```

**Shutdown Sequence:**
```
User clicks "Stop Server"
    ↓
ServerContentView calls vaporServer.stop()
    ↓
VaporServer.stop() async
    ↓
Cancel background task
    ↓
Call app.asyncShutdown()
    ↓
Wait for graceful shutdown
    ↓
Set isRunning = false
    ↓
UI updates to "Stopped" state
    ↓
Debug ticker shows stopped
```

### Request Handling

**HTTP Request Flow:**
```
Client sends HTTP request
    ↓
Vapor receives on port 8080
    ↓
Route matching
    ↓
FileMiddleware check (for static files)
    ↓
If matches public file:
    Stream file to client
    ↓
If matches route:
    Execute route handler
    ↓
Return Response
    ↓
Send to client
```

**Static File Example:**
```
GET /css/style.css
    ↓
FileMiddleware checks: ~/Nightgard.root/public/css/style.css
    ↓
File exists
    ↓
Stream file with appropriate MIME type
    ↓
Client receives CSS file
```

**API Endpoint Example:**
```
GET /api/status
    ↓
Route handler executes
    ↓
Generate JSON response
    ↓
Return JSON
    ↓
Client receives {"status": "online", ...}
```

### DDNS Update Flow

**Update Sequence:**
```
Timer triggers (every 5 minutes)
    ↓
DDNSService.performUpdate() async
    ↓
Detect current IP (try multiple services)
    ↓
Compare to last known IP
    ↓
If changed:
    Call DuckDNS API
    ↓
    Wait for response
    ↓
    If "OK":
        Update lastUpdateTime
        Set status "Success"
    ↓
    Else:
        Set status "Failed"
    ↓
If unchanged:
    Set status "No change"
    ↓
UI updates with new status
```

## Network Architecture

### Server Binding

**Configuration:**
- Hostname: 0.0.0.0 (all interfaces)
- Port: Configurable (default 8080)
- Protocol: HTTP/1.1

**Network Interfaces:**
```
0.0.0.0:8080 binds to:
├── 127.0.0.1:8080   (localhost)
├── [en0 IP]:8080    (Wi-Fi)
├── [en1 IP]:8080    (Ethernet)
└── [other IPs]:8080 (additional interfaces)
```

### URL Routing

**Route Table:**
```
/                    → index.html
/[path]              → FileMiddleware lookup
/api/status          → Status API handler
/api/info            → Info API handler
```

**MIME Type Handling:**
Automatic detection based on file extension:
- .html → text/html
- .css → text/css
- .js → application/javascript
- .json → application/json
- .png → image/png
- .jpg → image/jpeg
- etc.

## Security Considerations

### Un-sandboxed Application

**Implications:**
- Full file system access
- No App Sandbox restrictions
- Can access any directory
- Can bind to any port (>1024 without admin)

**Benefits:**
- Flexible file serving
- User-chosen directories
- Symbolic link support
- Network volume access

**Risks:**
- Must be carefully coded
- User responsible for security
- Can't distribute via Mac App Store

### Network Security

**Default Configuration:**
- LAN access only (0.0.0.0 binding)
- No internet exposure by default
- Firewall-controlled access

**DDNS Security:**
- Token-based authentication
- HTTPS API calls to DuckDNS
- No credential storage in plain text (planned)

**Future Enhancements:**
- HTTPS/TLS support
- Access control lists
- IP whitelisting
- Authentication middleware

## Performance Characteristics

### Asynchronous I/O

**Non-blocking Operations:**
- File streaming uses async I/O
- Multiple concurrent requests
- Efficient resource usage

**Concurrency:**
```swift
// Multiple requests handled concurrently
Task { await handleRequest1() }
Task { await handleRequest2() }
Task { await handleRequest3() }
// All execute without blocking each other
```

### Memory Management

**Efficient File Serving:**
- Streaming instead of loading entire files
- Minimal memory footprint
- Large file support

**State Management:**
- Observable pattern for automatic updates
- Weak references to prevent cycles
- Proper cleanup on shutdown

### Network Performance

**Local Network:**
- Gigabit Ethernet: ~1 Gbps
- Wi-Fi 6: ~600-1200 Mbps
- Limited by physical network speed

**Internet Access:**
- Limited by upload bandwidth
- Typical home: 5-35 Mbps upload
- Business plans: higher speeds

## Error Handling

### Server Errors

**Port In Use:**
```swift
do {
    try await vaporServer.start(on: 8080)
} catch {
    appState.addDebugMessage(
        "Failed to start: Port already in use",
        type: .error
    )
}
```

**File Not Found:**
```swift
guard FileManager.default.fileExists(atPath: path) else {
    throw Abort(.notFound)
}
```

### DDNS Errors

**IP Detection Failure:**
```swift
guard let ip = await detectCurrentIP() else {
    lastStatus = "Failed: Could not detect IP"
    return
}
```

**Update Failure:**
```swift
let success = await updateDDNS(ip: ip)
if !success {
    lastStatus = "Failed: Update error"
}
```

### UI Error Presentation

All errors logged to debug ticker:
- Clear error messages
- Color-coded (red for errors)
- Timestamped
- User-friendly descriptions

## File Structure

### Directory Layout

```
~/Nightgard.root/
└── public/              # Web content root
    ├── index.html       # Homepage
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    ├── images/
    │   ├── logo.png
    │   └── hero.jpg
    └── [other files]
```

### Path Resolution

**Public URL to File Path:**
```
http://localhost:8080/images/logo.png
    ↓
~/Nightgard.root/public/images/logo.png
```

**Root Path Special Case:**
```
http://localhost:8080/
    ↓
~/Nightgard.root/public/index.html
```

## Build Configuration

### Xcode Project Settings

**General:**
- Bundle Identifier: com.inkwell.wWw-NGPortal
- Version: 1.0.0
- Build: 1
- Minimum macOS: 12.0
- Swift Version: 6.0

**Signing & Capabilities:**
- App Sandbox: NO (un-sandboxed)
- Hardened Runtime: YES
- Code Sign: Developer ID (for distribution)

**Build Settings:**
- Architecture: Universal (arm64, x86_64)
- Optimization: -O (Release)
- Debug: -Onone (Debug)

### Swift Package Dependencies

**Vapor:**
```
https://github.com/vapor/vapor.git
Version: 4.89.0 or later
```

Dependency resolution via Swift Package Manager integrated in Xcode.

## Debugging and Logging

### Debug Ticker Integration

**Logging Levels:**
- Info: General operations
- Success: Completed actions
- Warning: Non-critical issues
- Error: Failures

**Example Logging:**
```swift
appState?.addDebugMessage(
    "HTTP server listening on http://0.0.0.0:8080",
    type: .success
)
```

### Console Logging

Additional logging to Xcode console:
```swift
print("DEBUG: Server starting on port \(port)")
```

View in Xcode: ⌘⇧Y (Show Debug Area)

## Future Technical Enhancements

### Planned Features

**HTTPS Support:**
- TLS certificate integration
- Let's Encrypt support
- Self-signed certificate option

**Advanced Routing:**
- Virtual hosts
- URL rewriting
- Redirect rules

**Performance:**
- Response caching
- Compression (gzip)
- HTTP/2 support

**Monitoring:**
- Request logging
- Access statistics
- Bandwidth tracking

**DDNS:**
- Multiple provider support
- Custom provider API
- Failover providers

## Developer Notes System

### Persistent Memory Architecture

**Purpose:**
- AI assistant continuity
- Decision tracking
- Workflow documentation

**Format:**
```swift
/*
[YYYY MMM DD HHMM] (author) Description
- Additional details
- Multiple lines as needed
*/
```

**Usage:**
- Read before every development session
- Update during significant changes
- Document decisions and rationale

This system enables effective collaboration between human developers and AI assistants across multiple sessions.

## API Reference

### HTTP Endpoints

#### GET /
Returns the main index.html page.

**Response:** HTML document
**Content-Type:** text/html

#### GET /[path]
Returns the requested file from the public directory.

**Response:** File contents
**Content-Type:** Appropriate MIME type
**Error:** 404 if file not found

#### GET /api/status
Returns server operational status.

**Response:**
```json
{
  "status": "online",
  "server": "wWw NGPortal",
  "timestamp": "2025-11-07T12:00:00Z"
}
```

**Content-Type:** application/json

#### GET /api/info
Returns server information.

**Response:**
```json
{
  "name": "wWw NGPortal",
  "version": "1.0.0",
  "framework": "Vapor",
  "platform": "macOS"
}
```

**Content-Type:** application/json

---

[← Troubleshooting](Troubleshooting.md) | [Home](Home.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

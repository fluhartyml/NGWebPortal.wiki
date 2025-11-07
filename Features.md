# Features

NGWebPortal provides a comprehensive set of features for hosting your web content from your Mac. This guide covers all major features and capabilities.

## Web Server Features

### Vapor-Powered HTTP Server

NGWebPortal uses the Vapor web framework, a production-grade Swift web framework used by thousands of companies worldwide.

**Benefits:**
- Industrial-strength performance
- Non-blocking asynchronous I/O
- Modern Swift Concurrency support
- Proven reliability and stability
- Active development and community

**Specifications:**
- HTTP/1.1 support
- Keep-alive connections
- Configurable port binding (default: 8080)
- LAN-wide accessibility (0.0.0.0 binding)

### Static File Serving

Serve HTML, CSS, JavaScript, images, and other static assets from your designated public directory.

**Supported File Types:**
- HTML (.html, .htm)
- CSS (.css)
- JavaScript (.js, .mjs)
- Images (PNG, JPG, GIF, SVG, WebP)
- Fonts (WOFF, WOFF2, TTF, OTF)
- Documents (PDF, TXT)
- Media (MP4, MP3, WebM)
- All other static file types

**Features:**
- Automatic MIME type detection
- Efficient file streaming
- Directory index support
- Relative path resolution
- Caching headers

### Root Path Handling

The server automatically serves `index.html` for root path (`/`) requests, providing seamless homepage delivery.

**Example:**
```
http://192.168.1.100:8080/        → serves index.html
http://192.168.1.100:8080/about/  → serves about/index.html
```

### Network Accessibility

**Local Access:**
- Localhost (127.0.0.1)
- Loopback interface

**Network Access:**
- All network interfaces (0.0.0.0)
- Wi-Fi connections
- Ethernet connections
- Accessible from any device on local network

**Port Configuration:**
- Configurable port binding
- Default port: 8080
- Standard web port (80) requires admin privileges
- Custom ports for multiple server instances

### API Endpoints

Built-in REST API endpoints for server monitoring and integration.

#### `/api/status`
Returns server operational status:
```json
{
  "status": "online",
  "server": "wWw NGPortal",
  "timestamp": "2025-11-07T12:00:00Z"
}
```

#### `/api/info`
Returns server information:
```json
{
  "name": "wWw NGPortal",
  "version": "1.0.0",
  "framework": "Vapor",
  "platform": "macOS"
}
```

## Dynamic DNS (DDNS) Features

### DuckDNS Integration

Integrated support for DuckDNS, a free dynamic DNS service.

**Capabilities:**
- Automatic IP detection
- Periodic DNS updates
- Multiple fallback IP detection services
- IP change detection (updates only when needed)
- Configurable update intervals

**IP Detection Services:**
- api.ipify.org
- icanhazip.com
- ifconfig.me

**Configuration Options:**
- Domain name
- Authentication token
- Update interval (default: 5 minutes)

### DDNS Service Management

**Automatic Updates:**
- Immediate update on service start
- Periodic updates at configured interval
- Change detection to minimize API calls

**Status Monitoring:**
- Real-time update status
- Last update timestamp
- Current public IP address
- Success/failure indicators

### Future Provider Support

The DDNS architecture is designed to support multiple providers:

**Planned Support:**
- No-IP
- Dynu
- FreeDNS
- Cloudflare DDNS
- Google Domains
- Custom DDNS providers

## User Interface Features

### Native macOS Design

Built with SwiftUI for a modern, native macOS experience.

**Design Elements:**
- System-integrated appearance
- Light/Dark mode support
- Adaptive icons and branding
- Smooth animations
- Responsive layout

### Split-View Interface

**Navigation Panel (Left):**
- Server controls
- DDNS management
- Configuration options
- Debug ticker access

**Content Panel (Right):**
- Contextual controls
- Real-time status
- Configuration forms
- Information displays

### Server Control Panel

**Features:**
- Start/Stop server toggle
- Port configuration
- Server status indicator
- Clickable server URL
- "Open Public Folder" quick access
- Real-time status updates

**Status Display:**
- Running (Green) / Stopped (Gray)
- Current port binding
- Active server URL
- Network accessibility status

### Debug Ticker

Real-time logging system showing server lifecycle events.

**Message Types:**
- **Info (Blue)** - General operations
- **Success (Green)** - Successful actions
- **Warning (Yellow)** - Non-critical issues
- **Error (Red)** - Error conditions

**Logged Events:**
- Application initialization
- Server configuration
- Route registration
- Server startup/shutdown
- File serving operations
- DDNS updates
- Error conditions

**Ticker Features:**
- Auto-scrolling to newest messages
- Color-coded message types
- Timestamp display
- Comprehensive lifecycle coverage
- Persistent log during session

### Configuration Panel

**Appearance Settings:**
- Light mode
- Dark mode
- System default (auto-switching)

**Server Settings:**
- Port configuration
- Public directory selection
- Network binding options

### Quick Actions

**Open Public Folder:**
- One-click Finder access
- Direct to web content directory
- Quick file management

**Clickable Server URL:**
- One-click browser launch
- Opens default web browser
- Immediate website preview

## File System Features

### Un-sandboxed Access

NGWebPortal runs un-sandboxed, providing full file system access.

**Benefits:**
- Access any directory
- Flexible file organization
- System-wide hosting capabilities
- No App Sandbox restrictions

**Use Cases:**
- Host files from multiple locations
- Access network volumes
- Symbolic link support
- Advanced file permissions

### File Structure Management

**Nightgard.root Directory:**
- Standardized root directory
- Organized public folder
- Easy content management
- Consistent file paths

**Public Directory:**
- Dedicated web content folder
- Standard web hosting structure
- Supports subdirectories
- Media file organization

## Performance Features

### Asynchronous I/O

Non-blocking I/O for optimal performance:
- Concurrent request handling
- Efficient resource usage
- Minimal memory footprint
- Fast response times

### Swift Concurrency

Modern Swift 6.0 concurrency features:
- @MainActor UI isolation
- Async/await patterns
- Structured concurrency
- Data race safety

### File Streaming

Efficient file delivery:
- Streaming file responses
- Minimal memory usage
- Large file support
- Progressive delivery

## Developer Features

### Comprehensive Logging

**Debug Ticker Benefits:**
- Real-time troubleshooting
- Request monitoring
- Error diagnosis
- Performance insights

### API Integration

Built-in API endpoints support:
- Server monitoring
- Status checks
- System integration
- Automation workflows

### Developer Notes System

Integrated developer notes in source code:
- Persistent memory system
- Workflow documentation
- Decision tracking
- Session continuity

## Security Features

### Local Network Control

**Default Configuration:**
- LAN-only access (0.0.0.0)
- No internet exposure by default
- Firewall-controlled access
- User-managed security

### DDNS Security

**Secure Configuration:**
- Token-based authentication
- HTTPS API communication
- Secure credential storage
- Optional service enablement

### Un-sandboxed Transparency

**Security by Awareness:**
- Clear un-sandboxed status
- User controls file access
- Manual security management
- No hidden restrictions

## Ecosystem Integration

### NightGard System

Part of the broader NightGard ecosystem:
- Shared design language
- Consistent file structure
- Module interoperability
- Future expansion capability

### Development Ecosystem

**Compatible With:**
- Xcode development
- Swift Package Manager
- GitHub version control
- Standard web development tools

## Future Features

### Planned Enhancements

**Server Features:**
- HTTPS/TLS support
- Virtual host support
- Custom error pages
- Request logging
- Access control

**DDNS Features:**
- Multiple provider support
- Custom provider configuration
- Multiple domain support
- Update scheduling

**UI Features:**
- Server statistics
- Bandwidth monitoring
- Request analytics
- Log filtering

**Advanced Features:**
- CGI script support
- Server-side includes
- WebSocket support
- Reverse proxy capabilities

## Feature Comparison

### NGWebPortal vs Traditional Servers

**Advantages:**
- Native macOS interface
- Visual server management
- Integrated DDNS
- No command-line required
- Swift/Vapor performance

**Trade-offs:**
- macOS only (not cross-platform)
- Static files only (no PHP/Python/Ruby)
- Single site per instance
- Manual configuration

### Un-sandboxed vs Sandboxed

**Un-sandboxed (NGWebPortal):**
- Full file system access
- Flexible hosting locations
- Advanced configurations
- Self-distribution

**Sandboxed (WWW-Portal):**
- App Store compatible
- Limited file access
- Enhanced security restrictions
- Official distribution

---

[← Getting Started](Getting-Started.md) | [User Guide →](User-Guide.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

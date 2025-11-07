# Development Guide

This guide covers building, testing, and contributing to NGWebPortal development.

## Development Environment Setup

### Prerequisites

**Required Software:**
- macOS 12.0 (Monterey) or later
- Xcode 15.0 or later
- Swift 6.0 or later
- Git 2.30 or later

**Optional Tools:**
- Homebrew (package manager)
- GitHub CLI (`gh`)
- Swift-format (code formatting)

### Installing Prerequisites

```bash
# Install Xcode from App Store
# Then install command line tools
xcode-select --install

# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install optional tools
brew install gh
brew install swift-format
```

## Getting the Source Code

### Cloning the Repository

```bash
# Clone via HTTPS
git clone https://github.com/fluhartyml/NGWebPortal.git
cd NGWebPortal

# Or clone via SSH (requires GitHub SSH key setup)
git clone git@github.com:fluhartyml/NGWebPortal.git
cd NGWebPortal
```

### Repository Structure

```
NGWebPortal/
├── .git/                           # Git repository data
├── .gitignore                      # Git ignore rules
├── Drop/                           # New files staging area
├── Screenshots/                    # Development screenshots
├── wWw NGPortal/                   # Main source directory
│   ├── wWw_NGPortalApp.swift      # App entry point
│   ├── wWw_DevNotes.swift         # Developer notes
│   ├── Views/
│   │   └── ContentView.swift      # Main view
│   ├── Server/
│   │   └── ServerContentView.swift # Server panel
│   ├── DDNS/
│   │   ├── DDNSService.swift      # DDNS logic
│   │   └── DDNSContentView.swift  # DDNS panel
│   ├── Configuration/
│   │   └── ConfigurationContentView.swift
│   ├── Vapor/
│   │   └── VaporServer.swift      # Web server
│   ├── Debug/
│   │   └── DebugTickerView.swift  # Debug UI
│   ├── SplitView/
│   │   ├── MainSplitView.swift    # Layout
│   │   ├── NavigationPanel.swift  # Sidebar
│   │   └── ContentPanel.swift     # Content area
│   └── Backbone/
│       ├── AppState.swift         # Application state
│       ├── LoggingService.swift   # Logging
│       └── NightgardFileStructure.swift
└── wWw NGPortal.xcodeproj/        # Xcode project
```

## Building the Project

### Opening in Xcode

```bash
# From repository root
open "wWw NGPortal.xcodeproj"
```

### Build Configuration

**Target:** wWw NGPortal (macOS)
**Swift Version:** 6.0
**Deployment Target:** macOS 12.0
**Architecture:** Universal (Apple Silicon + Intel)

### Building from Xcode

1. Open `wWw NGPortal.xcodeproj`
2. Select scheme: **wWw NGPortal**
3. Select destination: **My Mac**
4. Build: **⌘B** (Product > Build)
5. Run: **⌘R** (Product > Run)

### Building from Command Line

```bash
# Build for release
xcodebuild -project "wWw NGPortal.xcodeproj" \
  -scheme "wWw NGPortal" \
  -configuration Release \
  -derivedDataPath ./build \
  build

# Build for debug
xcodebuild -project "wWw NGPortal.xcodeproj" \
  -scheme "wWw NGPortal" \
  -configuration Debug \
  build

# Clean build
xcodebuild clean
```

### Build Artifacts

Built application location:
```
~/Library/Developer/Xcode/DerivedData/wWw_NGPortal-[hash]/Build/Products/Debug/wWw NGPortal.app
```

Or with custom derivedDataPath:
```
./build/Build/Products/Release/wWw NGPortal.app
```

## Development Workflow

### Developer Notes System

NGWebPortal uses a unique developer notes system for persistent memory across development sessions.

**File:** `wWw NGPortal/wWw_DevNotes.swift`

**Purpose:**
- Persistent memory for AI assistants
- Decision tracking
- Workflow documentation
- Session continuity

**Reading Developer Notes:**
Always read developer notes before starting work:

```bash
# In Claude Code CLI
read wWw devnotes
```

**Adding Entries:**
Format: `[YYYY MMM DD HHMM] (author) Description`

Example:
```swift
// [2025 NOV 07 1430] (MLF) Added HTTPS support with TLS certificates
```

### Workflow Rules

**CRITICAL RULES:**

1. **Claude Code CLI does 100% of coding**
   - All file editing via terminal/CLI
   - No manual coding by human

2. **NEW files go to Drop folder ONLY**
   - Prevents Xcode duplicate file creation
   - User manually adds to Xcode project

3. **Existing files edited in-place**
   - Direct file editing
   - No file creation for existing files

4. **Screenshot methodology**
   - AI gives specific Xcode instruction
   - User performs action
   - User takes screenshot
   - AI reads screenshot before continuing

5. **Focus on bugs/errors only**
   - Enhancements noted, not implemented
   - Fix bugs first

6. **Git operations via Xcode GUI**
   - Allows celebration of builds
   - All other terminal work via Claude

### File Operations

**Creating New Files:**
```bash
# Write to Drop folder
cat > "Drop/NewFeature.swift" << 'EOF'
// File content here
EOF
```

**User adds to Xcode:**
1. Drag from Drop folder to project
2. Select target: wWw NGPortal
3. Take screenshot of Xcode

**Editing Existing Files:**
Use Edit tool or str_replace to modify in-place.

### Testing Changes

**Manual Testing:**
1. Build and run (⌘R)
2. Test specific feature
3. Check debug ticker
4. Take screenshots

**Server Testing:**
```bash
# Test local access
curl http://localhost:8080

# Test API
curl http://localhost:8080/api/status

# Test static files
curl http://localhost:8080/index.html
```

**DDNS Testing:**
```bash
# Check DNS resolution
nslookup yourdomain.duckdns.org

# Test update (requires config)
# Monitor debug ticker in app
```

## Code Standards

### Swift Style Guide

**Naming Conventions:**
- Types: PascalCase (`VaporServer`)
- Properties: camelCase (`isRunning`)
- Functions: camelCase (`startServer()`)
- Constants: camelCase (`defaultPort`)

**Code Organization:**
```swift
// MARK: - Lifecycle
func start() { }

// MARK: - Configuration
func configure() { }

// MARK: - Private Helpers
private func helper() { }
```

**Comments:**
```swift
// Single-line comments for brief explanations

/// Documentation comment for public APIs
/// - Parameter port: The port to bind to
/// - Returns: Success status
func start(on port: Int) -> Bool { }
```

### SwiftUI Patterns

**State Management:**
```swift
@MainActor
@Observable
class AppState {
    var property: String = ""
}
```

**View Structure:**
```swift
struct MyView: View {
    var body: some View {
        VStack {
            // View content
        }
    }
}
```

### Concurrency Patterns

**Swift 6.0 Concurrency:**
```swift
@MainActor
class Service {
    func perform() async throws {
        // Async work
    }
}

// Usage
Task {
    try await service.perform()
}
```

## Dependencies

### Vapor Framework

NGWebPortal uses Vapor 4 for the web server.

**Integration:** Swift Package Manager

**Package.swift equivalent:**
```swift
dependencies: [
    .package(url: "https://github.com/vapor/vapor.git", from: "4.89.0")
]
```

**Key Vapor Components Used:**
- Application - Server lifecycle
- HTTP Server - Request handling
- FileMiddleware - Static file serving
- Router - Route configuration
- Response - HTTP responses

### Managing Dependencies

**Updating Dependencies:**
1. File > Packages > Update to Latest Package Versions
2. Build to verify compatibility
3. Test all features

**Adding Dependencies:**
1. File > Add Package Dependencies
2. Enter package URL
3. Select version/branch
4. Add to target

## Testing

### Manual Testing Checklist

**Server Functions:**
- [ ] Server starts successfully
- [ ] Server stops cleanly
- [ ] Port configuration works
- [ ] Static files serve correctly
- [ ] API endpoints respond
- [ ] Network binding (0.0.0.0)
- [ ] Debug ticker shows messages

**DDNS Functions:**
- [ ] Service starts/stops
- [ ] IP detection works
- [ ] DuckDNS updates succeed
- [ ] Status displays correctly
- [ ] Interval configuration works

**UI Functions:**
- [ ] Navigation works
- [ ] Buttons respond
- [ ] Status updates
- [ ] Light/dark mode
- [ ] Window resizing
- [ ] Open Public Folder

### Testing Workflow

1. **Clean build** (⌘⇧K)
2. **Build** (⌘B)
3. **Run** (⌘R)
4. **Test each feature**
5. **Check debug ticker**
6. **Document results**

### Debugging Tips

**Xcode Debugging:**
```swift
// Breakpoint logging
print("DEBUG: Variable value: \(variable)")

// Debug ticker logging
appState?.addDebugMessage("Detailed debug info", type: .info)
```

**Console Output:**
- View console: ⌘⇧Y
- Filter messages
- Copy stack traces

**Network Debugging:**
```bash
# Monitor network activity
sudo tcpdump -i any port 8080

# Check server process
lsof -i :8080

# Test connectivity
nc -zv localhost 8080
```

## Version Control

### Git Workflow

**Repository Policy:**
- GitHub for sync only
- No CI/CD
- No automated builds
- Simple workflow

**Branching:**
- Main branch: `main`
- Optional feature branches
- Delete after merge

**Commit Process:**

Via Xcode GUI (preferred for celebrating builds):
1. Xcode > Source Control > Commit
2. Review changes
3. Write message: `YYYY MMM DD [description] (MLF) HHMM`
4. Commit and push

**Commit Message Format:**
```
2025 NOV 07 Add HTTPS support with TLS certificates (MLF) 1430
```

### Commit Guidelines

**Good Commits:**
- Fix entry save bug
- Add server status indicator
- Update DDNS interval configuration

**Bad Commits:**
- Fixed stuff
- WIP
- asdfasdf

### Conflict Resolution

1. Pull latest changes
2. Use Xcode merge tool
3. Build and test
4. Commit merge

## Debugging Common Issues

### Build Errors

**Error: Duplicate Symbol**
- Cause: Numbered file duplicates (File 2.swift)
- Fix: Delete duplicates in Xcode
- Prevention: Use Drop folder for new files

**Error: Type Ambiguity**
- Cause: Multiple files defining same type
- Fix: Remove duplicate definitions
- Check: Project navigator for duplicates

**Error: Swift Version Mismatch**
- Cause: Project set to older Swift
- Fix: Build Settings > Swift Language Version > 6.0

### Runtime Errors

**Server Won't Start:**
```
Failed to start server: Address already in use
```
Fix:
```bash
# Find and kill process on port
lsof -ti :8080 | xargs kill
```

**Public Folder Not Found:**
```
Warning: Nightgard public folder not found
```
Fix:
```bash
mkdir -p ~/Nightgard.root/public
```

**DDNS Update Fails:**
- Check internet connection
- Verify token/domain
- Check debug ticker for details

## Contributing

### Contribution Process

1. **Fork repository** on GitHub
2. **Clone your fork**
3. **Create feature branch**
4. **Make changes**
5. **Test thoroughly**
6. **Commit with good messages**
7. **Push to your fork**
8. **Create pull request**

### Pull Request Guidelines

**PR Description Should Include:**
- What changed
- Why it changed
- How to test
- Screenshots (if UI changes)

**Before Submitting:**
- [ ] Code builds without errors
- [ ] Code builds without warnings
- [ ] Features tested manually
- [ ] Developer notes updated
- [ ] Commit messages follow format

### Code Review

PRs reviewed for:
- Code quality
- Swift 6.0 compatibility
- Feature completeness
- Documentation updates
- Testing coverage

## Release Process

### Versioning

**Semantic Versioning:**
- MAJOR.MINOR.PATCH
- Example: 1.0.0

**Version Bump:**
1.0.0 → 1.0.1 (bug fixes)
1.0.1 → 1.1.0 (new features)
1.1.0 → 2.0.0 (breaking changes)

### Creating a Release

1. **Update version** in project settings
2. **Update developer notes**
3. **Build release version**
4. **Test thoroughly**
5. **Create git tag**
6. **Push to GitHub**
7. **Create GitHub release**

```bash
# Tag release
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# Create release on GitHub
gh release create v1.0.0 --title "Version 1.0.0" --notes "Release notes"
```

### Distribution

**Self-Distribution:**
1. Archive app (Product > Archive)
2. Export for distribution
3. Notarize with Apple (optional)
4. Create DMG or ZIP
5. Upload to GitHub release

## Development Resources

### Documentation

- [Vapor Documentation](https://docs.vapor.codes)
- [Swift.org](https://swift.org/documentation/)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)

### Tools

- [Xcode](https://developer.apple.com/xcode/)
- [Swift Package Manager](https://swift.org/package-manager/)
- [GitHub CLI](https://cli.github.com)
- [Homebrew](https://brew.sh)

### Community

- [GitHub Issues](https://github.com/fluhartyml/NGWebPortal/issues)
- Developer Email: michael@fluharty.com

## Development Tips

### Productivity

1. **Use keyboard shortcuts**
   - ⌘B: Build
   - ⌘R: Run
   - ⌘.: Stop
   - ⌘⇧K: Clean
   - ⌘⇧Y: Toggle console

2. **Read developer notes first**
   - Understand current state
   - Check known issues
   - Review recent changes

3. **Test as you go**
   - Don't accumulate untested changes
   - Build frequently
   - Check debug ticker

4. **Document decisions**
   - Update developer notes
   - Comment complex code
   - Write good commit messages

### Best Practices

1. **Keep builds clean**
   - No warnings
   - No errors
   - Swift 6.0 compliant

2. **Focus on quality**
   - Fix bugs first
   - Test thoroughly
   - User experience matters

3. **Maintain compatibility**
   - Swift 6.0 features
   - macOS 12.0+ support
   - Vapor 4 compatibility

4. **Collaborate effectively**
   - Clear communication
   - Good documentation
   - Helpful code reviews

---

[← User Guide](User-Guide.md) | [Troubleshooting →](Troubleshooting.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

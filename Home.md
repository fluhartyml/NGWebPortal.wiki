# NGWebPortal

**Un-sandboxed macOS Web Server for Home Hosting**

NGWebPortal (also known as wWw NGPortal) is a production-ready macOS application that transforms your Mac into a powerful home web server for hosting personal blogs, portfolios, and static websites. Built with Swift 6.0 and the Vapor web framework, it provides an elegant graphical interface for managing your local web server with integrated Dynamic DNS (DDNS) support.

## Overview

NGWebPortal is part of the NightGard ecosystem - a collection of macOS tools for self-hosted web services and network management. This application removes the complexity of command-line server management by providing a native macOS interface while maintaining full control over your web hosting environment.

### Key Features

- **Native macOS Application** - SwiftUI-based interface designed for macOS
- **Vapor-Powered Server** - Industrial-strength Swift web framework
- **LAN-Accessible** - Serves content across your local network (0.0.0.0 binding)
- **Static File Serving** - Host HTML, CSS, JavaScript, and media files
- **Integrated DDNS Support** - DuckDNS integration with plans for additional providers
- **Real-Time Debug Logging** - Comprehensive server lifecycle monitoring
- **Un-sandboxed** - Full file system access for flexible hosting
- **Self-Distributed** - Direct distribution outside the Mac App Store

### Project Status

**Current Version:** 1.0.0 (MVP - Production Ready)
**Status:** Fully functional local intranet web server
**Build Status:** Swift 6.0 compatible
**Last Updated:** November 2025

## Use Cases

### Personal Portfolio Hosting
Host your professional portfolio website from your home Mac, making it accessible across your local network or the internet with DDNS.

### Blog Platform
Run your personal blog with complete control over content and design without relying on third-party platforms.

### Development Server
Test and develop web applications locally with a production-grade server environment.

### Home Intranet
Create an internal family or team website accessible only within your local network.

## Technology Stack

- **Language:** Swift 6.0
- **UI Framework:** SwiftUI
- **Web Framework:** Vapor 4
- **Platform:** macOS (Un-sandboxed)
- **Architecture:** Modern Swift Concurrency with @MainActor isolation
- **Bundle ID:** com.inkwell.wWw-NGPortal

## Quick Start

1. Download and install NGWebPortal
2. Launch the application
3. Configure your Nightgard.root/public folder
4. Click "Start Server"
5. Access your website at `http://[your-mac-ip]:8080`

See the [Getting Started](Getting-Started.md) guide for detailed instructions.

## Documentation

- [Getting Started](Getting-Started.md) - Installation and initial setup
- [Features](Features.md) - Complete feature overview
- [User Guide](User-Guide.md) - Operating the server and DDNS
- [Development](Development.md) - Building and contributing
- [Technical Details](Technical-Details.md) - Architecture and implementation
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions

## NightGard Ecosystem

NGWebPortal is part of the broader NightGard system, which includes:

- **wWw NGPortal** - This project (un-sandboxed version)
- **WWW-Portal** - Sandboxed version for App Store distribution
- **NightGardEditor** - Rich text editor module for note-taking apps
- **NightGardFileSystem** - File system management module

## Developer Information

**Developer:** Michael Fluharty
**Contact:** michael@fluharty.com
**Website:** www.fluharty.me
**GitHub:** [@fluhartyml](https://github.com/fluhartyml)
**Repository:** [NGWebPortal](https://github.com/fluhartyml/NGWebPortal)

## License

Licensed under GPL v3 - Share and share alike with attribution required.

## Philosophy

NGWebPortal embodies a philosophy of user ownership and control. By running your own web server on your own hardware, you maintain complete control over your content, data, and online presence. No advertisements, no data mining, no platform restrictions - just your content, your way.

---

[Getting Started →](Getting-Started.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

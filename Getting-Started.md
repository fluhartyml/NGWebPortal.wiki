# Getting Started with NGWebPortal

This guide walks you through installing, configuring, and launching your first web server with NGWebPortal.

## System Requirements

### Minimum Requirements
- **Operating System:** macOS 12.0 (Monterey) or later
- **Processor:** Apple Silicon (M1/M2/M3) or Intel x86_64
- **RAM:** 4 GB minimum, 8 GB recommended
- **Storage:** 50 MB for application, additional space for web content
- **Network:** Active network connection for DDNS features

### Software Requirements
- Xcode 15.0+ (for development only)
- Swift 6.0+ (for development only)

## Installation

### Option 1: Direct Distribution (Recommended)

NGWebPortal is distributed directly as an un-sandboxed macOS application.

1. Download the latest release from the GitHub repository
2. Open the downloaded DMG or ZIP file
3. Drag the NGWebPortal app to your Applications folder
4. Launch NGWebPortal from Applications
5. Accept the security prompt (first launch only)

**Note:** Because NGWebPortal is un-sandboxed and self-distributed, you may need to right-click and select "Open" the first time you launch it to bypass Gatekeeper.

### Option 2: Build from Source

For developers who want to build from source:

```bash
# Clone the repository
git clone https://github.com/fluhartyml/NGWebPortal.git
cd NGWebPortal

# Open in Xcode
open "wWw NGPortal.xcodeproj"

# Build and run (Cmd+R)
```

See the [Development](Development.md) guide for detailed build instructions.

## Initial Configuration

### 1. Set Up Your Web Content Directory

NGWebPortal serves files from the `Nightgard.root/public` directory. On first launch, you'll need to configure this location.

**Default Location:** `~/Nightgard.root/public`

To create the default structure:

```bash
mkdir -p ~/Nightgard.root/public
```

### 2. Add Your Web Content

Place your website files in the public directory:

```bash
# Navigate to your public folder
cd ~/Nightgard.root/public

# Create a simple index.html
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
        }
    </style>
</head>
<body>
    <h1>Welcome to My Web Server</h1>
    <p>This website is hosted on my Mac with NGWebPortal!</p>
</body>
</html>
EOF
```

### 3. Launch the Server

1. Open NGWebPortal
2. Navigate to the **WEB Server** panel in the sidebar
3. Verify the port setting (default: 8080)
4. Click the **Start Server** button
5. Watch the debug ticker for startup messages

You should see messages like:
```
Initializing Vapor application...
Configured server: 0.0.0.0:8080
Serving static files from: /Users/[username]/Nightgard.root/public
Routes configured
Starting HTTP server...
HTTP server listening on http://0.0.0.0:8080
```

### 4. Access Your Website

#### From the Same Mac
Open your web browser and navigate to:
- `http://localhost:8080`
- `http://127.0.0.1:8080`

#### From Another Device on Your Network
First, find your Mac's IP address:

```bash
# On your Mac
ipconfig getifaddr en0
```

Then from any device on your local network, navigate to:
- `http://[your-mac-ip]:8080`

Example: `http://192.168.1.100:8080`

## Understanding the Interface

### Main Window Layout

NGWebPortal uses a split-view interface:

**Left Sidebar (Navigation Panel):**
- WEB Server - Server controls and status
- DDNS - Dynamic DNS configuration
- Configuration - Application settings
- Debug Ticker - Real-time logging

**Right Panel (Content Area):**
- Server controls and configuration
- Real-time status information
- Clickable server URL (when running)

### Server Status Indicators

- **Running (Green)** - Server is active and accepting connections
- **Stopped (Gray)** - Server is not running

### Debug Ticker

The debug ticker at the bottom shows color-coded messages:

- **Blue (Info)** - General information
- **Green (Success)** - Successful operations
- **Yellow (Warning)** - Non-critical warnings
- **Red (Error)** - Error conditions

## File Structure

After setup, your file structure should look like this:

```
~/Nightgard.root/
└── public/
    ├── index.html          # Your homepage
    ├── css/                # Stylesheets
    ├── js/                 # JavaScript files
    ├── images/             # Image assets
    └── [other files]       # Additional content
```

## Testing Your Server

### Test 1: Local Access
Open a browser and navigate to `http://localhost:8080`. You should see your index.html content.

### Test 2: Network Access
From another device on your network (phone, tablet, another computer), navigate to `http://[your-mac-ip]:8080`.

### Test 3: API Endpoints
NGWebPortal includes built-in API endpoints for testing:

```bash
# Test the status endpoint
curl http://localhost:8080/api/status

# Expected response:
# {
#   "status": "online",
#   "server": "wWw NGPortal",
#   "timestamp": "2025-11-07T12:00:00Z"
# }

# Test the info endpoint
curl http://localhost:8080/api/info

# Expected response:
# {
#   "name": "wWw NGPortal",
#   "version": "1.0.0",
#   "framework": "Vapor",
#   "platform": "macOS"
# }
```

## Common First-Launch Issues

### Server Won't Start

**Check 1:** Port already in use
- Another application might be using port 8080
- Try a different port in Configuration settings

**Check 2:** Public folder doesn't exist
- Create the folder: `mkdir -p ~/Nightgard.root/public`
- Restart the server

### Can't Access from Network

**Check 1:** Firewall settings
- Open System Settings > Network > Firewall
- Allow incoming connections for NGWebPortal

**Check 2:** Incorrect IP address
- Verify your Mac's IP: `ipconfig getifaddr en0`
- Ensure devices are on the same network

### Files Not Serving

**Check 1:** File location
- Ensure files are in `~/Nightgard.root/public`
- Check file permissions: `ls -la ~/Nightgard.root/public`

**Check 2:** File names
- Use lowercase for cross-platform compatibility
- Avoid spaces in filenames

## Next Steps

Now that your server is running:

1. **Explore Features** - Read the [Features](Features.md) guide
2. **Configure DDNS** - Set up external access with [User Guide](User-Guide.md)
3. **Customize Settings** - Adjust server configuration
4. **Add Content** - Build your website or blog

## Quick Reference

### Essential Commands

```bash
# Find your Mac's IP address
ipconfig getifaddr en0

# Create public directory
mkdir -p ~/Nightgard.root/public

# Check if port 8080 is available
lsof -i :8080

# Test your server
curl http://localhost:8080
```

### Essential File Paths

- **Public Directory:** `~/Nightgard.root/public`
- **Application:** `/Applications/NGWebPortal.app`
- **Default Homepage:** `~/Nightgard.root/public/index.html`

## Support

If you encounter issues during setup:

1. Check the [Troubleshooting](Troubleshooting.md) guide
2. Review the Debug Ticker for error messages
3. Contact support: michael@fluharty.com

---

[← Home](Home.md) | [Features →](Features.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

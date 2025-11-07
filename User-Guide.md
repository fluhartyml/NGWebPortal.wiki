# User Guide

This comprehensive guide covers all aspects of operating NGWebPortal, from basic server management to advanced DDNS configuration.

## Operating the Web Server

### Starting the Server

1. Launch NGWebPortal from Applications
2. Select **WEB Server** from the sidebar
3. Verify the port setting (default: 8080)
4. Click **Start Server**
5. Monitor the debug ticker for startup confirmation

**Expected Messages:**
```
Initializing Vapor application...
Configured server: 0.0.0.0:8080
Serving static files from: [your public path]
Routes configured
Starting HTTP server...
HTTP server listening on http://0.0.0.0:8080
```

**Server URL:**
Once running, a clickable URL appears. Click it to open your website in your default browser.

### Stopping the Server

1. Select **WEB Server** from the sidebar
2. Click **Stop Server**
3. Wait for shutdown confirmation

**Expected Messages:**
```
Stopping HTTP server...
HTTP server stopped
```

### Server Status

The server status indicator shows current state:

- **Running (Green)** - Server is active
  - URL is clickable
  - Accepting connections
  - Serving files

- **Stopped (Gray)** - Server is inactive
  - No connections accepted
  - URL not accessible
  - Ready to start

### Accessing Your Public Folder

Click the **Open Public Folder** button to:
- Quick access in Finder
- Add/edit web content
- Organize files
- Manage media assets

## Managing Web Content

### File Organization

**Recommended Structure:**
```
~/Nightgard.root/public/
├── index.html              # Homepage
├── css/
│   ├── style.css          # Main stylesheet
│   └── mobile.css         # Mobile styles
├── js/
│   ├── main.js            # Main scripts
│   └── utils.js           # Utility functions
├── images/
│   ├── logo.png           # Logo
│   ├── hero.jpg           # Hero image
│   └── icons/             # Icon assets
├── blog/
│   ├── index.html         # Blog index
│   └── posts/             # Individual posts
└── portfolio/
    ├── index.html         # Portfolio index
    └── projects/          # Project pages
```

### Adding New Content

**Option 1: Via Finder**
1. Click **Open Public Folder**
2. Drag files into the folder
3. Files immediately available via server

**Option 2: Via Terminal**
```bash
# Navigate to public directory
cd ~/Nightgard.root/public

# Create new file
nano newpage.html

# Create new directory
mkdir projects

# Copy files
cp ~/Desktop/mysite/* .
```

### Content Guidelines

**File Naming:**
- Use lowercase for cross-platform compatibility
- Avoid spaces (use hyphens: `my-page.html`)
- Use web-safe extensions (.html, .css, .js)

**Path References:**
- Use relative paths: `./images/logo.png`
- Avoid absolute paths: `/Users/...`
- Root-relative paths: `/css/style.css`

**Example HTML:**
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <img src="/images/logo.png" alt="Logo">
    <script src="/js/main.js"></script>
</body>
</html>
```

### Testing Changes

After adding/modifying content:

1. Save your files
2. Refresh your browser (⌘R)
3. Check the debug ticker for any errors
4. Test across different devices

No server restart required - changes are live immediately.

## Configuring the Server

### Changing the Port

**Default Port:** 8080

**To Change:**
1. Stop the server (if running)
2. Select **Configuration** from sidebar
3. Enter new port number (1024-65535)
4. Return to **WEB Server**
5. Start the server

**Common Ports:**
- **8080** - Default, common alternative HTTP port
- **8000** - Python SimpleHTTPServer default
- **3000** - Node.js/Express default
- **80** - Standard HTTP (requires admin privileges)
- **443** - Standard HTTPS (requires admin/TLS setup)

**Port Considerations:**
- Ports below 1024 require administrator privileges
- Avoid ports used by other applications
- Firewall rules may need adjustment

### Checking Port Availability

```bash
# Check if port is in use
lsof -i :8080

# If in use, you'll see process information
# If available, no output
```

### Appearance Settings

Configure the application's visual appearance:

1. Select **Configuration** from sidebar
2. Choose appearance mode:
   - **Light** - Light mode always
   - **Dark** - Dark mode always
   - **System** - Follow system preference

Changes apply immediately.

## Dynamic DNS (DDNS) Configuration

### What is DDNS?

Dynamic DNS automatically updates your domain name to point to your current IP address. This is essential for home servers because most residential internet connections have dynamic (changing) IP addresses.

**Use Cases:**
- Access your server from the internet
- Maintain a consistent domain name
- Avoid IP address changes breaking access
- Professional web presence from home

### Setting Up DuckDNS

#### Step 1: Register with DuckDNS

1. Visit [https://www.duckdns.org](https://www.duckdns.org)
2. Sign in with GitHub, Google, or other provider
3. Create a subdomain (e.g., `myserver.duckdns.org`)
4. Copy your token (shown on dashboard)

#### Step 2: Configure NGWebPortal

1. Launch NGWebPortal
2. Select **DDNS** from the sidebar
3. Enter your configuration:
   - **Domain:** Your subdomain (e.g., `myserver`)
   - **Token:** Your DuckDNS token
   - **Update Interval:** 300 seconds (5 minutes) recommended

#### Step 3: Start DDNS Service

1. Click **Start DDNS**
2. Monitor the status display
3. Verify successful update

**Status Indicators:**
- **Success** - DNS updated successfully
- **No change** - IP hasn't changed, no update needed
- **Failed: Could not detect IP** - Internet connectivity issue
- **Failed: Update error** - DuckDNS service issue
- **Idle** - Service not started
- **Stopped** - Service manually stopped

### DDNS Operation

**Automatic Updates:**
- Immediate update when service starts
- Periodic updates at configured interval
- Updates only when IP address changes

**IP Detection:**
The service uses multiple fallback methods:
1. api.ipify.org
2. icanhazip.com
3. ifconfig.me

**Update Frequency:**
- **Default:** 5 minutes (300 seconds)
- **Minimum Recommended:** 3 minutes
- **Maximum Recommended:** 15 minutes

More frequent updates provide faster failover but increase API calls.

### Verifying DDNS Operation

**Check Current Status:**
1. Select **DDNS** panel
2. View status indicators:
   - Last update time
   - Current IP address
   - Service status

**Test DNS Resolution:**
```bash
# Check if your domain resolves
nslookup myserver.duckdns.org

# Expected output shows your current IP
# Server: [DNS server]
# Address: [DNS server IP]
#
# Non-authoritative answer:
# Name: myserver.duckdns.org
# Address: [your public IP]
```

**Test External Access:**
From outside your network (mobile data, friend's house):
```
http://myserver.duckdns.org:8080
```

### Stopping DDNS Service

1. Select **DDNS** from sidebar
2. Click **Stop DDNS**
3. Status shows "Stopped"

Your domain will continue to point to your last updated IP until the DNS TTL expires.

## Network Configuration

### Local Network Access

**Automatic Configuration:**
NGWebPortal binds to 0.0.0.0, making it accessible from:
- The Mac running the server (localhost)
- Any device on the local network
- Wi-Fi connected devices
- Ethernet connected devices

**Finding Your Server:**
1. Find your Mac's IP:
   ```bash
   ipconfig getifaddr en0  # Wi-Fi
   ipconfig getifaddr en1  # Ethernet
   ```
2. Access from other devices:
   ```
   http://[mac-ip]:8080
   ```

### Firewall Configuration

**macOS Firewall:**
1. Open **System Settings** > **Network** > **Firewall**
2. Click **Options**
3. Add NGWebPortal to allowed applications
4. Allow incoming connections

**Router Firewall (for Internet Access):**
If using DDNS for external access:
1. Access router admin panel
2. Configure port forwarding:
   - **External Port:** 8080 (or custom)
   - **Internal IP:** Your Mac's local IP
   - **Internal Port:** 8080 (match server port)
3. Save configuration

**Security Note:** Port forwarding exposes your server to the internet. Ensure you understand the security implications.

### Static IP Assignment (Recommended)

For reliable server operation, assign a static local IP to your Mac:

**Router DHCP Reservation:**
1. Access router admin panel
2. Find DHCP settings
3. Reserve IP for Mac's MAC address
4. Note assigned IP address

**macOS Static IP:**
1. System Settings > Network
2. Select active connection (Wi-Fi or Ethernet)
3. Click **Details**
4. Select **TCP/IP** tab
5. Configure IPv4: **Manually**
6. Enter IP address, subnet mask, router

## Monitoring and Debugging

### Using the Debug Ticker

The debug ticker provides real-time insight into server operations.

**Interpreting Messages:**

**Info (Blue) - Normal Operations:**
```
Initializing Vapor application...
Configured server: 0.0.0.0:8080
```

**Success (Green) - Successful Actions:**
```
Routes configured
HTTP server listening on http://0.0.0.0:8080
```

**Warning (Yellow) - Non-Critical Issues:**
```
Warning: Nightgard public folder not found, using default routes
```

**Error (Red) - Problems:**
```
Failed to start server: Address already in use
```

### Common Debug Messages

**Server Startup:**
```
Initializing Vapor application...
Configured server: 0.0.0.0:8080
Serving static files from: /Users/[user]/Nightgard.root/public
Routes configured
Starting HTTP server...
HTTP server listening on http://0.0.0.0:8080
```

**Server Shutdown:**
```
Stopping HTTP server...
HTTP server stopped
```

**DDNS Updates:**
```
Detecting current IP address...
IP detected: [your public IP]
Updating DuckDNS...
DuckDNS update successful
```

### Testing Server Functionality

**Test 1: Server Running**
```bash
curl http://localhost:8080
# Should return your index.html content
```

**Test 2: API Endpoints**
```bash
curl http://localhost:8080/api/status
# Should return JSON status object
```

**Test 3: Static Files**
```bash
curl http://localhost:8080/css/style.css
# Should return CSS content
```

**Test 4: Network Access**
```bash
# From another device on network
curl http://[mac-ip]:8080
# Should return your index.html content
```

## Performance Optimization

### Server Performance

**Optimal File Sizes:**
- HTML: < 100 KB per page
- CSS: < 50 KB per stylesheet
- JavaScript: < 200 KB per script
- Images: Use WebP or optimized JPG/PNG

**Image Optimization:**
```bash
# Using ImageMagick (install via Homebrew)
brew install imagemagick

# Optimize JPG
convert input.jpg -quality 85 -strip output.jpg

# Optimize PNG
convert input.png -strip output.png

# Convert to WebP
convert input.jpg -quality 90 output.webp
```

**File Compression:**
NGWebPortal serves files as-is. For better performance:
- Minify CSS/JavaScript
- Optimize images before uploading
- Use modern formats (WebP, AVIF)

### Network Performance

**Local Network:**
- Use Ethernet instead of Wi-Fi when possible
- Keep server Mac close to router
- Avoid network congestion during peak usage

**Internet Access:**
- Upload speed limits external access
- Monitor bandwidth usage
- Consider CDN for static assets

## Backup and Maintenance

### Backing Up Content

**Manual Backup:**
```bash
# Create timestamped backup
tar -czf ~/Backups/website-$(date +%Y%m%d).tar.gz ~/Nightgard.root/public/
```

**Automated Backup:**
```bash
# Create backup script
cat > ~/backup-website.sh << 'EOF'
#!/bin/bash
BACKUP_DIR=~/Backups
PUBLIC_DIR=~/Nightgard.root/public
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/website-$DATE.tar.gz" "$PUBLIC_DIR"

# Keep only last 10 backups
ls -t "$BACKUP_DIR"/website-*.tar.gz | tail -n +11 | xargs rm -f
EOF

chmod +x ~/backup-website.sh

# Run daily via cron
crontab -e
# Add: 0 2 * * * ~/backup-website.sh
```

### Version Control

Using Git for content versioning:

```bash
# Initialize Git repository
cd ~/Nightgard.root/public
git init

# Create .gitignore
cat > .gitignore << 'EOF'
.DS_Store
*.log
EOF

# Initial commit
git add .
git commit -m "Initial website commit"

# After changes
git add .
git commit -m "Update homepage content"

# View history
git log --oneline
```

### Regular Maintenance

**Weekly Tasks:**
- Check debug ticker for warnings
- Review DDNS update status
- Test external access (if configured)
- Update content as needed

**Monthly Tasks:**
- Create content backup
- Review server logs
- Update website software/frameworks
- Test disaster recovery

**Quarterly Tasks:**
- Review security configuration
- Update macOS and dependencies
- Audit file structure
- Performance testing

## Best Practices

### Security

1. **Don't expose admin interfaces**
2. **Use strong DDNS tokens**
3. **Regular backups**
4. **Monitor debug ticker**
5. **Keep macOS updated**

### Performance

1. **Optimize images**
2. **Minify CSS/JS**
3. **Use caching headers** (future feature)
4. **Monitor file sizes**
5. **Test on slow connections**

### Reliability

1. **Assign static local IP**
2. **Configure firewall rules**
3. **Enable DDNS for external access**
4. **Regular testing**
5. **Maintain backups**

### Content Management

1. **Organized file structure**
2. **Consistent naming conventions**
3. **Version control for content**
4. **Regular content reviews**
5. **Test before publishing**

---

[← Features](Features.md) | [Development →](Development.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

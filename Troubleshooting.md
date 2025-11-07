# Troubleshooting

This guide helps resolve common issues with NGWebPortal. Issues are organized by category with symptoms, causes, and solutions.

## Server Issues

### Server Won't Start

#### Symptom
Click "Start Server" but server remains in Stopped state. Debug ticker shows error message.

#### Common Causes and Solutions

**Cause 1: Port Already in Use**

Debug ticker shows:
```
Failed to start server: Address already in use
```

Solution:
```bash
# Find process using the port
lsof -i :8080

# Kill the process (replace PID with actual number)
kill [PID]

# Or kill all processes on port 8080
lsof -ti :8080 | xargs kill

# Verify port is free
lsof -i :8080
# (no output means port is free)
```

Then restart NGWebPortal server.

**Cause 2: Invalid Port Number**

Debug ticker shows:
```
Failed to start server: Invalid port number
```

Solution:
- Use port between 1024-65535
- Ports below 1024 require admin privileges
- Common safe ports: 8080, 8000, 3000, 8888

**Cause 3: Public Folder Not Found**

Debug ticker shows:
```
Warning: Nightgard public folder not found
```

Solution:
```bash
# Create the public folder
mkdir -p ~/Nightgard.root/public

# Add a test index.html
cat > ~/Nightgard.root/public/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>Test</title></head>
<body><h1>Server Works!</h1></body>
</html>
EOF
```

Restart the server.

**Cause 4: Permissions Issue**

Solution:
```bash
# Check folder permissions
ls -la ~/Nightgard.root/

# Fix permissions if needed
chmod 755 ~/Nightgard.root
chmod 755 ~/Nightgard.root/public
chmod 644 ~/Nightgard.root/public/*
```

### Server Starts But Files Don't Serve

#### Symptom
Server shows "Running" but browser shows 404 Not Found or errors.

#### Solutions

**Check 1: File Location**
```bash
# Verify file exists
ls -la ~/Nightgard.root/public/index.html

# Check file contents
cat ~/Nightgard.root/public/index.html
```

Files must be in the public folder, not subdirectories (unless referenced correctly).

**Check 2: File Paths**
- Use lowercase filenames
- No spaces in names
- Correct extensions (.html not .htm unless intentional)

**Check 3: Browser Cache**
- Hard refresh: ⌘⇧R (Safari/Chrome)
- Clear browser cache
- Try different browser
- Try incognito/private mode

**Check 4: URL**
Correct URLs:
- `http://localhost:8080` → serves index.html
- `http://localhost:8080/page.html` → serves page.html
- `http://localhost:8080/css/style.css` → serves css/style.css

Incorrect URLs:
- `https://localhost:8080` (HTTPS not supported)
- `http://localhost` (missing port)
- `http://localhost:8080/public/index.html` (don't include 'public')

### Server Stops Unexpectedly

#### Symptom
Server runs briefly then stops. Status changes to "Stopped" without user action.

#### Solutions

**Check 1: Debug Ticker**
Look for error messages:
```
Server stopped with error: [error message]
```

**Check 2: System Resources**
```bash
# Check available memory
vm_stat

# Check disk space
df -h

# Check CPU usage
top -l 1 | head -10
```

Free up resources if needed.

**Check 3: macOS Updates**
- Check for pending macOS updates
- Restart Mac if recently updated
- Verify Xcode Command Line Tools installed

**Check 4: Application Logs**
```bash
# View system logs
log show --predicate 'process == "wWw NGPortal"' --last 1h

# Check for crashes
ls -la ~/Library/Logs/DiagnosticReports/ | grep "wWw NGPortal"
```

### Can't Access Server from Network

#### Symptom
Server works on localhost but other devices can't connect.

#### Solutions

**Check 1: Find Mac's IP Address**
```bash
# Wi-Fi
ipconfig getifaddr en0

# Ethernet
ipconfig getifaddr en1

# All interfaces
ifconfig | grep "inet "
```

Use the correct IP (usually starts with 192.168.x.x or 10.x.x.x).

**Check 2: Verify Network Binding**
Debug ticker should show:
```
Configured server: 0.0.0.0:8080
```

NOT:
```
Configured server: 127.0.0.1:8080
```

If showing 127.0.0.1, this is a bug - report it.

**Check 3: Firewall Settings**
macOS Firewall:
1. System Settings > Network > Firewall
2. Turn off to test (temporarily)
3. If this fixes it, add NGWebPortal to allowed apps
4. Turn firewall back on

**Check 4: Network Configuration**
- Ensure devices are on same network
- Check Wi-Fi vs Ethernet confusion
- Try different device to isolate issue
- Disable VPN if active

**Check 5: Router Settings**
- Some routers block client-to-client communication
- Check "AP Isolation" or "Client Isolation" setting
- Disable if enabled (usually in Wi-Fi security settings)

**Check 6: Test Connectivity**
From other device:
```bash
# Test if port is reachable
nc -zv [mac-ip] 8080

# Expected: Connection succeeded
# If fails: Network/firewall issue
```

## DDNS Issues

### DDNS Won't Start

#### Symptom
Click "Start DDNS" but service shows "Idle" or "Stopped".

#### Solutions

**Check 1: Configuration**
Verify all fields filled:
- Domain: Your DuckDNS subdomain (without .duckdns.org)
- Token: Your DuckDNS token (from dashboard)
- Update Interval: Number in seconds (minimum 60)

**Check 2: Internet Connection**
```bash
# Test internet connectivity
ping -c 3 google.com

# Test DuckDNS access
curl https://www.duckdns.org
```

**Check 3: Debug Ticker**
Look for error messages indicating configuration problems.

### DDNS Shows "Failed: Could not detect IP"

#### Symptom
Status shows "Failed: Could not detect IP" after starting DDNS.

#### Solutions

**Check 1: Internet Connection**
```bash
# Test IP detection services
curl https://api.ipify.org
curl https://icanhazip.com
curl https://ifconfig.me/ip
```

If all fail, internet connection issue.

**Check 2: Firewall/Proxy**
- Disable VPN temporarily
- Check corporate firewall
- Try different network
- Check proxy settings

**Check 3: DNS Resolution**
```bash
# Test DNS
nslookup api.ipify.org
nslookup icanhazip.com
```

### DDNS Shows "Failed: Update error"

#### Symptom
IP detected successfully but DuckDNS update fails.

#### Solutions

**Check 1: Credentials**
- Verify domain name (no .duckdns.org suffix)
- Verify token (copy from DuckDNS dashboard)
- Check for extra spaces
- Token is case-sensitive

**Check 2: DuckDNS Service Status**
Visit [https://www.duckdns.org](https://www.duckdns.org) and verify:
- Your domain still exists
- Token is still valid
- Service is operational

**Check 3: Manual Test**
```bash
# Replace with your details
curl "https://www.duckdns.org/update?domains=yoursubdomain&token=yourtoken&ip="

# Expected response: OK
# If not OK: credential issue
```

**Check 4: Rate Limiting**
- DuckDNS may rate limit frequent updates
- Wait 5 minutes and try again
- Increase update interval

### DNS Not Resolving

#### Symptom
DDNS shows "Success" but domain doesn't resolve to your IP.

#### Solutions

**Check 1: DNS Propagation**
DNS updates take time:
- Wait 5-10 minutes
- Clear DNS cache on client device

```bash
# Flush DNS cache (macOS)
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder

# Test resolution
nslookup yoursubdomain.duckdns.org
```

**Check 2: Verify Update**
Check DuckDNS dashboard:
- Current IP shows your public IP
- Last update timestamp recent

**Check 3: Public IP**
```bash
# Check your current public IP
curl https://api.ipify.org

# Compare to DNS resolution
nslookup yoursubdomain.duckdns.org
```

IPs should match.

### External Access Not Working

#### Symptom
DNS resolves correctly but can't access server from internet.

#### Solutions

**Check 1: Port Forwarding**
Configure router:
1. Access router admin panel (usually 192.168.1.1)
2. Find Port Forwarding or NAT settings
3. Add rule:
   - External Port: 8080
   - Internal IP: Your Mac's local IP
   - Internal Port: 8080
   - Protocol: TCP

**Check 2: Double NAT**
```bash
# Check if behind multiple routers
traceroute google.com
```

If shows multiple local IPs (192.168.x.x), you have double NAT:
- Put first router in bridge mode
- Or forward port on BOTH routers

**Check 3: ISP Restrictions**
Some ISPs block incoming connections:
- Try different port (not 80, 443, 8080)
- Contact ISP about business plan
- Consider using reverse proxy service

**Check 4: Test Externally**
```bash
# Use online port checker
# Search "port checker" on phone with mobile data
# Test: [your-public-ip]:8080
```

## Application Issues

### Application Won't Launch

#### Symptom
Double-click app icon but nothing happens or app crashes immediately.

#### Solutions

**Check 1: Security & Privacy**
First launch of downloaded app:
1. Right-click app icon
2. Select "Open"
3. Click "Open" in security dialog

**Check 2: Quarantine Attribute**
```bash
# Remove quarantine flag
xattr -d com.apple.quarantine "/Applications/wWw NGPortal.app"
```

**Check 3: Gatekeeper**
```bash
# Check Gatekeeper status
spctl --assess --verbose "/Applications/wWw NGPortal.app"

# If needed, allow app (temporary)
sudo spctl --master-disable
# Open app
sudo spctl --master-enable
```

**Check 4: Dependencies**
Ensure Xcode Command Line Tools installed:
```bash
xcode-select --install
```

**Check 5: Crash Logs**
```bash
# Check crash reports
ls -la ~/Library/Logs/DiagnosticReports/ | grep "wWw NGPortal"

# View most recent crash
open ~/Library/Logs/DiagnosticReports/
```

### Application Freezes or Hangs

#### Symptom
Application becomes unresponsive, beachball cursor.

#### Solutions

**Check 1: Force Quit**
- Press ⌘⌥⎋ (Command-Option-Escape)
- Select wWw NGPortal
- Click Force Quit

**Check 2: Activity Monitor**
1. Open Activity Monitor
2. Find "wWw NGPortal"
3. Check CPU and Memory usage
4. Force Quit if needed

**Check 3: System Resources**
```bash
# Check available memory
vm_stat

# Free up memory
# Quit other applications
```

**Check 4: Clean Restart**
1. Quit application (Force Quit if needed)
2. Restart Mac
3. Launch application

### UI Elements Not Responding

#### Symptom
Buttons don't work, panels don't switch, or controls don't respond.

#### Solutions

**Check 1: Debug Ticker**
Look for error messages indicating UI issues.

**Check 2: Restart Application**
1. Quit application (⌘Q)
2. Wait 5 seconds
3. Relaunch

**Check 3: Reset Preferences**
```bash
# Delete preferences (app must be quit)
defaults delete com.inkwell.wWw-NGPortal

# Restart application
```

**Check 4: Window State**
- Try resizing window
- Try minimizing and restoring
- Try full screen mode (⌃⌘F)

### Dark/Light Mode Not Working

#### Symptom
Application stuck in one appearance mode or not following system.

#### Solutions

**Check 1: Configuration Panel**
1. Select Configuration from sidebar
2. Check appearance setting
3. Try changing to different option

**Check 2: System Settings**
1. System Settings > Appearance
2. Try changing system appearance
3. Check if app follows

**Check 3: Restart**
Quit and relaunch application.

## Performance Issues

### Slow File Serving

#### Symptom
Pages load slowly from server, even on local network.

#### Solutions

**Check 1: File Sizes**
```bash
# Check file sizes
ls -lh ~/Nightgard.root/public/

# Find large files
find ~/Nightgard.root/public/ -size +1M -ls
```

Optimize large files:
- Compress images
- Minify CSS/JavaScript
- Use modern formats (WebP)

**Check 2: Network**
- Use Ethernet instead of Wi-Fi
- Check for network congestion
- Test with different device

**Check 3: System Performance**
```bash
# Check CPU usage
top -l 1 | head -10

# Check disk I/O
iostat 1 5
```

Close unnecessary applications.

**Check 4: Debug Ticker Overhead**
Debug ticker updates can slow UI:
- Minimize window
- Focus on other app
- Debug ticker only updates when visible

### High CPU Usage

#### Symptom
Activity Monitor shows high CPU usage for wWw NGPortal.

#### Solutions

**Check 1: Server Activity**
High CPU during active serving is normal.

**Check 2: DDNS Updates**
- Check update frequency
- Increase interval if very frequent
- Stop DDNS if not needed

**Check 3: Debug Logging**
- Excessive logging can use CPU
- Normal during active operation

**Check 4: Restart**
If high CPU when idle:
1. Quit application
2. Relaunch

### High Memory Usage

#### Symptom
Activity Monitor shows high memory usage.

#### Solutions

**Check 1: Active Connections**
Multiple simultaneous connections use memory.

**Check 2: Large Files**
Serving large files temporarily uses memory.

**Check 3: Restart**
```bash
# Check memory usage
ps aux | grep "wWw NGPortal"

# Restart app to clear memory
```

**Check 4: Memory Leaks**
If memory grows continuously:
- Note current memory usage
- Use app for 1 hour
- Check if memory increased significantly
- Report as bug if leak detected

## Build Issues (Development)

### Build Errors in Xcode

#### Symptom
Xcode shows build errors when compiling.

#### Common Solutions

**Error: Duplicate Symbol**
```
Duplicate symbol '_$s...'
```

Solution:
- Delete numbered file duplicates (File 2.swift)
- Clean build folder (⌘⇧K)
- Rebuild

**Error: Type Ambiguity**
```
Ambiguous use of 'TypeName'
```

Solution:
- Multiple files define same type
- Check for file duplicates in project navigator
- Remove duplicates

**Error: Swift Version**
```
Swift version not supported
```

Solution:
1. Select project in navigator
2. Build Settings tab
3. Search "Swift Language Version"
4. Set to 6.0

**Error: Missing Dependencies**
```
No such module 'Vapor'
```

Solution:
1. File > Packages > Resolve Package Versions
2. Wait for resolution
3. Clean and rebuild

### Build Warnings

#### Symptom
Xcode shows yellow warning triangles.

#### Solutions

**Warning: Deprecated API**
```
'functionName' is deprecated
```

Update to current API:
- Check debug ticker for details
- Consult developer notes
- Update code to modern alternative

**Warning: Unused Variable**
```
Variable 'name' was never used
```

Either:
- Use the variable
- Remove it
- Prefix with underscore: `_name`

## Data Issues

### Configuration Not Saving

#### Symptom
Changes to port, appearance, or DDNS settings don't persist after quit.

#### Solutions

**Check 1: Permissions**
```bash
# Check preferences file
ls -la ~/Library/Preferences/com.inkwell.wWw-NGPortal.plist

# Fix permissions if needed
chmod 644 ~/Library/Preferences/com.inkwell.wWw-NGPortal.plist
```

**Check 2: Disk Space**
```bash
# Check available space
df -h ~
```

Free up space if needed.

**Check 3: Corrupted Preferences**
```bash
# Delete and reset (app must be quit)
rm ~/Library/Preferences/com.inkwell.wWw-NGPortal.plist

# Restart app, reconfigure
```

### Lost Configuration After Update

#### Symptom
Settings reset after updating application.

#### Solutions

**Backup Preferences:**
```bash
# Before updating, backup
cp ~/Library/Preferences/com.inkwell.wWw-NGPortal.plist ~/Desktop/

# After update, restore
cp ~/Desktop/com.inkwell.wWw-NGPortal.plist ~/Library/Preferences/
```

## Getting Help

### Before Reporting Issues

Collect the following information:

**System Information:**
```bash
# macOS version
sw_vers

# Hardware info
system_profiler SPHardwareDataType | grep -E "Model|Processor|Memory"
```

**Application Information:**
- NGWebPortal version
- Installation method (direct download vs. built from source)
- When issue started

**Debug Ticker Messages:**
- Screenshot of error messages
- Copy relevant log entries

**Steps to Reproduce:**
1. List exact steps to trigger issue
2. Note expected vs. actual behavior
3. Note frequency (every time vs. sometimes)

### Reporting Bugs

**GitHub Issues:**
1. Visit [https://github.com/fluhartyml/NGWebPortal/issues](https://github.com/fluhartyml/NGWebPortal/issues)
2. Search for existing issue
3. If not found, create new issue with:
   - Clear title
   - System information
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Debug ticker messages
   - Screenshots if relevant

**Email Support:**
michael@fluharty.com

Include:
- Subject: "NGWebPortal: [Brief Description]"
- System information
- Detailed description
- Debug ticker messages
- Any error screenshots

### Community Support

**Resources:**
- Wiki documentation
- GitHub Discussions (if enabled)
- Developer notes for known issues

## Known Issues

### Current Known Issues

Check developer notes for up-to-date list:
```bash
# In Claude Code CLI
read wWw devnotes
```

Look for "Known Issues" or "Bugs" section.

### Planned Fixes

Upcoming releases will address:
- Issues listed in GitHub Issues tracker
- Problems documented in developer notes

## Quick Reference

### Essential Troubleshooting Commands

```bash
# Check if port available
lsof -i :8080

# Kill process on port
lsof -ti :8080 | xargs kill

# Create public folder
mkdir -p ~/Nightgard.root/public

# Check Mac's IP
ipconfig getifaddr en0

# Test server
curl http://localhost:8080

# Test DDNS
nslookup yourdomain.duckdns.org

# Flush DNS cache
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder

# Check app logs
log show --predicate 'process == "wWw NGPortal"' --last 1h
```

### Emergency Recovery

**Complete Reset:**
```bash
# Quit application
# Delete all data (WARNING: loses all settings)
rm -rf ~/Nightgard.root
rm ~/Library/Preferences/com.inkwell.wWw-NGPortal.plist

# Restart application
# Reconfigure from scratch
```

---

[← Development](Development.md) | [Technical Details →](Technical-Details.md)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

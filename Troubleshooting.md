# Troubleshooting

## Common Issues

### Wizard Issues

#### "Cannot read properties of undefined (includes)"
- **Cause**: Script command is undefined
- **Solution**: Fixed in v0.4.50+. Update to latest version

#### Wizard panel won't close
- **Cause**: VS Code WebviewView limitation
- **Solution**: v0.4.50+ auto-hides panel. If stuck: Right-click panel → Uncheck "Setup Wizard"

#### Wizard doesn't appear when clicking gear icon
- **Cause**: Panel was manually closed/disposed
- **Solution**: Restart VS Code or reload window: Cmd+R (Mac) / Ctrl+R (Windows)

### Connection Issues

#### DevMirror not capturing any logs
**Check these in order:**
1. Correct port number in configuration
2. Target application is actually running
3. Console output exists (add `console.log('test')`)
4. Check `devmirror-logs/` directory for files
5. Verify firewall isn't blocking connection

#### "Connection refused" error
- **Cause**: Application not ready or wrong port
- **Solutions**:
  - Use "Wait for process/port" mode
  - Increase timeout in Advanced Options
  - Verify port number matches your app

#### Logs are incomplete or cut off
- **Cause**: Page refreshing or reconnection issues
- **Solution**: Enable "Monitor for restart" option

### Interactive CLI Issues

#### Menu/prompts not visible
- **Cause**: DevMirror output interfering
- **Solution**: Use "Companion mode" integration with "Wait for user interaction"

### Port Issues

#### Port already in use
```bash
# Find process using port (Mac/Linux)
lsof -i :9222

# Find process using port (Windows)
netstat -ano | findstr :9222
```

#### Custom port not working
- Verify application configured for that port
- Check for typos (8080 vs 8088)
- Ensure port not blocked by firewall

### File System Issues

#### No logs being created
- Check `devmirror-logs/` directory exists
- Verify write permissions
- Check disk space
- Confirm path in config is correct

### Configuration Issues

#### Generated script doesn't work
- **For ES modules**: Use `.js` extension with ES imports
- **For CommonJS**: Use `require()` syntax

### Platform-Specific Issues

#### Windows
- Use forward slashes in paths: `C:/Users/...`
- Run VS Code as Administrator if permission issues

#### macOS
- Allow VS Code in Security & Privacy settings
- Verify Xcode Command Line Tools installed

#### Linux
- May need to increase file watcher limits
- Check SELinux/AppArmor permissions

## Getting Help

1. Check the [Setup Wizard Guide](Setup-Wizard-Guide)
2. Report issues at [GitHub](https://github.com/ivg-design/devMirror/issues)
3. Include: DevMirror version, VS Code version, error messages
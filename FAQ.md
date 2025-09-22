# Frequently Asked Questions

## General Questions

### Q: Can I add a mirror script without using the wizard?
**A:** Yes! Click the **plus (+) button** next to any script for instant setup with default settings. The gear icon is for advanced configuration via the wizard.

### Q: What's the difference between the + and gear buttons?
**A:**
- **Plus (+)**: Quick setup - adds `:mirror` script immediately with standard settings
- **Gear**: Opens wizard for custom configuration (ports, modes, triggers, etc.)

### Q: Can I use any port number?
**A:** Yes, the Watch Port field accepts any port number. It's a text input, not a dropdown.

### Q: Do I need to install devmirror-cli separately?
**A:** No, it's automatically downloaded when first used via npx.

### Q: Can I use DevMirror with multiple projects?
**A:** Yes, DevMirror detects all package.json files in monorepos and lets you configure each separately.

## Configuration Questions

### Q: My interactive CLI menu is broken, what should I do?
**A:** Use the wizard and select:
- Execution Mode: Wait for process/port
- Start Trigger: After user interaction
- Integration: Companion mode

### Q: How do I capture logs before my app starts?
**A:** Enable "Capture pre-launch output" in Advanced Options.

### Q: Can I filter which logs are captured?
**A:** Yes, add filter options to `devmirror.config.json`. See [API Reference](API-Reference).

### Q: How do I change the log output directory?
**A:** Edit `outputDir` in `devmirror.config.json` or use the wizard.

## Troubleshooting Questions

### Q: Why isn't DevMirror capturing anything?
**A:** Check:
1. Port number matches your app
2. App is actually running and outputting to console
3. Firewall isn't blocking the connection
4. Look in `devmirror-logs/` for files

### Q: The wizard panel won't close, how do I fix it?
**A:** In v0.4.50+ it auto-hides. If stuck, right-click the panel and uncheck "Setup Wizard".

### Q: I get "Webview is disposed" error
**A:** Fixed in v0.4.49+. Update to the latest version.

### Q: My script uses ES modules and fails
**A:** For ES modules (type: "module" in package.json), use import syntax in scripts. For CommonJS, use require.

## Usage Questions

### Q: Can I run multiple DevMirror instances?
**A:** Yes, use different ports and output directories for each.

### Q: Does DevMirror work with Docker?
**A:** Yes, ensure ports are exposed and use the container's external port.

### Q: Can I use DevMirror in production?
**A:** DevMirror is designed for development. For production, use proper logging services.

### Q: How do I undo changes made by DevMirror?
**A:** Right-click on modified scripts (marked with dot) and select "Undo Changes".

## Performance Questions

### Q: DevMirror is using too much CPU
**A:**
- Reduce console output in your app
- Use log level filtering
- Close old log files

### Q: Log files are getting huge
**A:**
- Rotate logs periodically
- Clean old files from `devmirror-logs/`
- Use filtering to capture only what you need

### Q: How many logs are kept?
**A:** All logs are kept until manually deleted. Clean up periodically.

## Integration Questions

### Q: Does DevMirror work with Webpack?
**A:** Yes, use CDP mode with your dev server port (usually 8080).

### Q: Does DevMirror work with Vite?
**A:** Yes, use CDP mode with port 5173 (Vite default).

### Q: Does DevMirror work with Adobe CEP?
**A:** Yes, use CEF mode with port 8555.

### Q: Does DevMirror work with Electron?
**A:** Yes, use CDP mode with port 9222.

### Q: Does DevMirror work with Node.js apps?
**A:** Yes, use Node.js mode with port 9229.

## Need More Help?

- Read the [Setup Wizard Guide](Setup-Wizard-Guide)
- Check [Troubleshooting](Troubleshooting)
- Report issues on [GitHub](https://github.com/ivg-design/devMirror/issues)
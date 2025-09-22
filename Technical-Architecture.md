# Technical Architecture

Understanding how DevMirror works under the hood.

## Core Technology

DevMirror is built on **Puppeteer-core** and the **Chrome DevTools Protocol (CDP)** to capture console output.

### Why Puppeteer-core?

- **Lightweight**: No bundled Chrome/Chromium download
- **Flexible**: Works with any Chrome/Chromium installation
- **Protocol Access**: Direct CDP access for console capture
- **Cross-Platform**: Works on Windows, macOS, Linux
- **Reliable**: Battle-tested by millions of developers

## Architecture Overview

```
VS Code Extension
    ↓
DevMirror CLI
    ↓
Puppeteer-core
    ↓
Chrome DevTools Protocol
    ↓
Target Application (Browser/CEF/Node)
```

## How It Works

### 1. Connection Phase
DevMirror uses Puppeteer-core to:
- Detect running Chrome/Chromium instances
- Connect via WebSocket to debug port
- Establish CDP session

```javascript
// Simplified connection logic
const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://localhost:9222/devtools/browser/...',
  defaultViewport: null
});
```

### 2. Console Capture
Using Chrome DevTools Protocol events:
- `Runtime.consoleAPICalled` - Console method calls
- `Runtime.exceptionThrown` - Uncaught exceptions
- `Log.entryAdded` - Browser logs
- `Page.javascriptDialogOpening` - Alerts/confirms

### 3. Log Processing
DevMirror processes each console event:
1. Extracts message type (log, warn, error, info)
2. Serializes complex objects
3. Preserves stack traces
4. Formats timestamps
5. Writes to log file

## Chrome DevTools Protocol (CDP)

### What is CDP?
- Protocol for debugging/profiling Chrome
- WebSocket-based communication
- JSON-RPC message format
- Used by Chrome DevTools, Puppeteer, Playwright

### Key CDP Domains Used

**Runtime Domain:**
- Execute JavaScript
- Monitor console API
- Handle exceptions

**Page Domain:**
- Page lifecycle events
- Navigation monitoring
- Dialog handling

**Network Domain:**
- Request/response tracking
- WebSocket monitoring
- Cache control

**Log Domain:**
- Browser logs
- Violation reports
- Deprecation warnings

## Connection Modes

### CDP Mode (Standard Browser)
```javascript
// Connect to standard Chrome
puppeteer.connect({
  browserURL: 'http://localhost:9222',
  defaultViewport: null
});
```

- Default port: 9222
- Works with: Chrome, Chromium, Edge, Brave
- Use for: Web applications

### CEF Mode (Chrome Embedded Framework)
```javascript
// Connect to CEF application
puppeteer.connect({
  browserURL: 'http://localhost:8555',
  defaultViewport: null
});
```

- Default port: 8555
- Works with: Adobe CEP, Electron with CEF
- Use for: Desktop applications

### Node Mode (Planned)
```javascript
// Future implementation for Node.js inspector
// Currently not supported - use CDP mode for browser debugging
```

- Default port: 9229
- Works with: Node.js applications
- Use for: Backend services
- **Status: Coming in future release**

## Puppeteer-core vs Puppeteer

| Feature | Puppeteer | Puppeteer-core |
|---------|-----------|----------------|
| Chrome included | Yes (~170MB) | No |
| Package size | ~170MB | ~3MB |
| Auto-download | Yes | No |
| Chrome detection | Automatic | Manual |
| Use case | Testing | Connecting to existing Chrome |

DevMirror uses **puppeteer-core** because:
1. Smaller package size
2. Uses your existing Chrome
3. Works with any Chromium-based browser
4. No unnecessary Chrome downloads

## Chrome Detection

DevMirror finds Chrome in this order:

### Windows
1. `CHROME_PATH` environment variable
2. Registry keys
3. Common installation paths:
   - `C:\Program Files\Google\Chrome\Application\chrome.exe`
   - `C:\Program Files (x86)\Google\Chrome\Application\chrome.exe`
   - Edge, Brave paths

### macOS
1. `CHROME_PATH` environment variable
2. Common paths:
   - `/Applications/Google Chrome.app`
   - `/Applications/Chromium.app`
   - `/Applications/Microsoft Edge.app`

### Linux
1. `CHROME_PATH` environment variable
2. Which command: `which google-chrome`
3. Common paths:
   - `/usr/bin/google-chrome`
   - `/usr/bin/chromium-browser`

## Performance Considerations

### Memory Usage
- Puppeteer-core: ~30MB
- CDP connection: ~10MB per page
- Log buffering: Configurable

### CPU Impact
- Minimal when idle: <1%
- During capture: 2-5%
- Serialization overhead: Negligible

### Network Overhead
- WebSocket connection: Minimal
- Message size: ~1KB per log
- Compression: Supported

## Security

### Local-Only by Default
- Connections restricted to localhost
- No external network access
- No data sent outside

### Permission Model
- Read-only console access
- No page modification
- No script injection (default)

### Isolation
- Separate CDP session
- No interference with DevTools
- Independent of page state

## Advanced Features

### Object Serialization
Complex objects are serialized:
```javascript
console.log({ deep: { nested: { object: true }}});
// Captured as formatted JSON
```

### Stack Trace Preservation
Error stack traces maintained:
```javascript
Error: Something went wrong
  at function1 (app.js:10:5)
  at function2 (app.js:20:10)
```

### Async Log Handling
Handles async console calls:
```javascript
setTimeout(() => console.log('Delayed'), 1000);
// Still captured
```

### Multi-Page Support
Captures from all pages/frames:
- Main page
- iframes
- Pop-ups
- Web Workers

## Troubleshooting Protocol Issues

### Debug CDP Connection
```bash
# Check if CDP is available
curl http://localhost:9222/json

# Response shows debuggable targets
```

### Enable Verbose Logging
```javascript
DEBUG=puppeteer:* npx devmirror-cli
```

### Monitor WebSocket Traffic
```bash
# Using Chrome DevTools
chrome://inspect/#devices
```

### Common CDP Errors

**Target closed**
- Page was closed
- Browser crashed
- Connection lost

**Protocol error**
- Incompatible Chrome version
- Invalid CDP command
- Timeout exceeded

**WebSocket error**
- Port not available
- Firewall blocking
- Wrong endpoint

## Browser Compatibility

| Browser | Version | Support |
|---------|---------|---------|
| Chrome | 89+ | Full |
| Chromium | 89+ | Full |
| Edge | 89+ | Full |
| Brave | 1.20+ | Full |
| Opera | 75+ | Partial |
| Firefox | - | No (uses different protocol) |
| Safari | - | No (uses different protocol) |

## Future Enhancements

- WebDriver BiDi support (cross-browser)
- Firefox DevTools Protocol support
- Safari Web Inspector support
- Native Node.js integration
- Performance profiling capture
- Network request logging

## Resources

- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [Puppeteer Documentation](https://pptr.dev/)
- [CDP Viewer](https://chromedevtools.github.io/devtools-protocol/tot/)
- [Puppeteer-core API](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md)
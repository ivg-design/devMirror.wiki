# API Reference

## Configuration File

### devmirror.config.json

Complete configuration options for DevMirror.

```json
{
  "mode": "string",           // Target mode: "cdp" | "cef" | "node" | "auto"
  "outputDir": "string",      // Log output directory (default: "./devmirror-logs")
  "port": "number",           // Debug port to connect to
  "host": "string",           // Host address (default: "localhost")
  "cefPort": "number",        // CEF specific port (default: 8555)
  "autoOpenBrowser": "boolean", // Auto-open browser in CEF mode (default: false)
  "cdpPort": "number",        // CDP specific port (default: 9222)
  "nodePort": "number",       // Node.js debug port (default: 9229)
  "waitMode": "boolean",      // Wait for port/process before starting
  "companion": "boolean",     // Run alongside existing loggers
  "preserveLogger": "boolean", // Keep existing logger intact
  "autoDetectPort": "boolean", // Auto-detect available port
  "reconnect": "boolean",     // Auto-reconnect on disconnect
  "capturePreLaunch": "boolean", // Capture output before main process
  "timeout": "number",        // Connection timeout in ms (default: 60000)
  "silent": "boolean",        // Suppress DevMirror output
  "filter": "object"          // Log filtering options
}
```

### Filter Options

```json
{
  "filter": {
    "levels": ["log", "warn", "error", "info", "debug"],
    "include": ["pattern1", "pattern2"],  // Include only matching logs
    "exclude": ["pattern3", "pattern4"],  // Exclude matching logs
    "sources": ["file1.js", "file2.js"]   // Include only from these sources
  }
}
```

## VS Code Commands

Commands available via Command Palette (Cmd/Ctrl+Shift+P):

| Command | Description |
|---------|-------------|
| `DevMirror: Setup Project` | Initial project setup (creates config) |
| `DevMirror: Start Capture` | Manually start capturing |
| `DevMirror: Stop Capture` | Stop current capture session |
| `DevMirror: Show Logs` | Open logs directory |
| `DevMirror: Open Settings` | Open DevMirror settings |
| `DevMirror: Add Mirror Script` | Quick add mirror script (plus button) |
| `DevMirror: Refresh Scripts` | Reload package.json scripts |
| `DevMirror: Undo Mirror Script` | Restore original package.json |

## Tree View Actions

Actions available in DevMirror Scripts panel:

| Icon | Action | Description |
|------|--------|-------------|
| + | Add Mirror Script | Quick setup (simple mode) |
| gear | Setup Wizard | Advanced configuration |
| undo | Undo Changes | Revert script modifications |
| play | Run Script | Execute the script |
| refresh | Refresh | Reload script list |

## Script Modifications

### Generated Script Patterns

DevMirror generates scripts following these patterns:

#### Standard Mode
```json
"script:mirror": "concurrently \"npx devmirror-cli\" \"npm run script\""
```

#### Wait Mode
```json
"script:mirror": "npm run script & npx devmirror-cli --wait"
```

#### Companion Mode
```json
"script:mirror": "npm run script & npx devmirror-cli --companion"
```

#### Background Mode (Interactive CLIs)
```json
"script:mirror": "node scripts/devmirror-background.js & npm run script"
```

## CLI Options

When using `devmirror-cli` directly:

```bash
npx devmirror-cli [options]

Options:
  --mode <mode>      Set target mode (cdp|cef|node|auto)
  --port <port>      Specify debug port
  --output <dir>     Set output directory
  --wait             Wait for port to open
  --companion        Run in companion mode
  --timeout <ms>     Set connection timeout
  --silent           Suppress output
  --config <file>    Use specific config file
  --help             Show help
  --version          Show version
```

## Environment Variables

DevMirror respects these environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `DEVMIRROR_MODE` | Target mode | "auto" |
| `DEVMIRROR_PORT` | Debug port | Auto-detect |
| `DEVMIRROR_OUTPUT` | Log directory | "./devmirror-logs" |
| `DEVMIRROR_SILENT` | Suppress output | false |
| `DEVMIRROR_TIMEOUT` | Connection timeout | 60000 |
| `DEVMIRROR_CONFIG` | Config file path | "./devmirror.config.json" |

## Log File Format

### File Naming
```
YYYY-MM-DD-HHMMSS.log
Example: 2025-09-22-143052.log
```

### Log Entry Format
```
[YYMMDD'T'HH:MM:SS.ms] [LEVEL] Message
[250922T14:30:52.123] [INFO] Application started
```

### Special Files
- `current.log` - Symlink to active log file
- `.devmirror.lock` - Lock file for single instance

## Programmatic API

For extension developers:

```typescript
// Register with DevMirror
// Setup project (creates config)
vscode.commands.executeCommand('devmirror.setup');

// Start capture
vscode.commands.executeCommand('devmirror.start');

// Stop capture
vscode.commands.executeCommand('devmirror.stop');

// Show logs directory
vscode.commands.executeCommand('devmirror.showLogs');

// Open settings
vscode.commands.executeCommand('devmirror.openSettings');

// Refresh package scripts tree
vscode.commands.executeCommand('devmirror.refreshPackages');
```

## Configuration Examples

### Basic Configuration
```json
{
  "mode": "cdp",
  "port": 9222,
  "outputDir": "./logs"
}
```

### CEF Configuration
```json
{
  "mode": "cef",
  "cefPort": 8555,
  "companion": true,
  "preserveLogger": true
}
```

### Node.js Configuration
```json
{
  "mode": "node",
  "nodePort": 9229,
  "capturePreLaunch": true
}
```

### Interactive CLI Configuration
```json
{
  "mode": "cef",
  "cefPort": 8555,
  "waitMode": true,
  "companion": true,
  "startTrigger": "user-input"
}
```

### Advanced Configuration
```json
{
  "mode": "auto",
  "outputDir": "./devmirror-logs",
  "timeout": 120000,
  "reconnect": true,
  "filter": {
    "levels": ["warn", "error"],
    "exclude": ["Debug.*", "Verbose.*"]
  },
  "silent": false,
  "capturePreLaunch": true
}
```

## WebSocket Events

DevMirror emits these events (when in API mode):

| Event | Description | Payload |
|-------|-------------|---------|
| `connected` | Connected to target | `{ port, mode }` |
| `disconnected` | Lost connection | `{ reason }` |
| `log` | Log entry received | `{ level, message, source, timestamp }` |
| `error` | Error occurred | `{ error, code }` |

## Error Codes

| Code | Description | Solution |
|------|-------------|----------|
| `ECONNREFUSED` | Connection refused | Check port and target |
| `ETIMEDOUT` | Connection timeout | Increase timeout or check target |
| `EADDRINUSE` | Port in use | Use different port |
| `EACCES` | Permission denied | Check file permissions |
| `ENOENT` | File not found | Verify paths |

## Package.json Integration

### Scripts Section
DevMirror adds scripts with `:mirror` suffix:

```json
{
  "scripts": {
    "dev": "vite",
    "dev:mirror": "concurrently \"npx devmirror-cli\" \"npm run dev\""
  }
}
```

### DevMirror Section (Optional)
Custom configuration in package.json:

```json
{
  "devmirror": {
    "defaultMode": "cdp",
    "defaultPort": 3000,
    "exclude": ["test", "build"]
  }
}
```

## Backup System

DevMirror automatically backs up modified files:

### Backup Location
```
~/.devmirror/backups/
```

### Restore Command
```
Click the Undo button in DevMirror Scripts panel
```

### Backup Format
```json
{
  "file": "package.json",
  "timestamp": 1234567890,
  "original": { ... },
  "modified": { ... }
}
```

## VS Code Settings

Available in VS Code settings (Preferences → Settings → DevMirror):

| Setting | Description | Default |
|---------|-------------|---------|
| Setting | Description | Default |
|---------|-------------|---------|
| `devmirror.chromePath` | Path to Chrome executable | Auto-detect |

Note: Other settings are managed through the devmirror.config.json file.

## Integration APIs

### VS Code Extension Context

```javascript
// In your extension
const devmirror = vscode.extensions.getExtension('IVGDesign.devmirror');
if (devmirror && !devmirror.isActive) {
  await devmirror.activate();
}
// DevMirror commands are now available
```

### Node.js Module (Future)

```javascript
const DevMirror = require('devmirror');
const mirror = new DevMirror({
  mode: 'cdp',
  port: 9222
});

mirror.on('log', (entry) => {
  console.log(entry);
});

await mirror.connect();
```

## Log Filtering

### Level Filtering
```json
{
  "filter": {
    "levels": ["error", "warn"]
  }
}
```

### Pattern Filtering
```json
{
  "filter": {
    "include": ["API", "Database"],
    "exclude": ["Debug", "Trace"]
  }
}
```

### Source Filtering
```json
{
  "filter": {
    "sources": ["app.js", "api/*.js"]
  }
}
```

## Performance Tuning

### Reduce Memory Usage
```json
{
  "bufferSize": 1000,
  "maxLogSize": 10485760
}
```

### Optimize for High Volume
```json
{
  "batchWrites": true,
  "writeInterval": 1000
}
```

## Version Compatibility

| DevMirror | VS Code | Node.js | Chrome |
|-----------|---------|---------|--------|
| 0.4.50+ | 1.104+ | 14+ | 89+ |
| 0.3.x | 1.82+ | 12+ | 85+ |
| 0.2.x | 1.74+ | 12+ | 80+ |

## Supported Browsers

| Browser | CDP Port | Support |
|---------|----------|---------|
| Chrome | 9222 | Full |
| Chromium | 9222 | Full |
| Edge | 9222 | Full |
| Brave | 9222 | Full |
| Opera | 9222 | Partial |
| Vivaldi | 9222 | Partial |

## Debug Protocols

| Protocol | Default Port | Use Case |
|----------|--------------|----------|
| CDP | 9222 | Web browsers |
| CEF | 8555 | Adobe extensions |
| Node Inspector | 9229 | Node.js apps |
| V8 Inspector | 9229 | V8 runtime |
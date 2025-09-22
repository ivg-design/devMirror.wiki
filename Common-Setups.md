# Common Setup Configurations

Quick configuration templates for popular development setups.

## Adobe CEP Panel Development

For Adobe Creative Cloud extensions with interactive CLI tools:

```
Execution Mode: Wait for process/port
Start Trigger: After user interaction
Target Mode: CEF/Chrome Extension
Watch Port: 8555
Integration: Companion mode
[x] Wait for user interaction
[x] Monitor for restart
```

## React Applications

### Create React App
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 3000
Integration: Replace existing logger
[x] Monitor for restart
```

### Next.js
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 3000
Integration: Replace existing logger
[x] Monitor for restart
[x] Capture pre-launch output
```

## Vue.js Applications

### Vue with Vite
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 5173
Integration: Replace existing logger
[x] Monitor for restart
```

### Vue with Webpack
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 8080
Integration: Replace existing logger
[x] Monitor for restart
```

## Angular Applications

```
Execution Mode: Wait for process/port
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 4200
Integration: Replace existing logger
[x] Monitor for restart
[x] Capture pre-launch output
Timeout: 90
```

## Node.js Backend

### Express Server
```
Execution Mode: Run immediately
Start Trigger: When process starts
Target Mode: Node.js Application
Watch Port: 9229
Integration: Replace existing logger
[x] Monitor for restart
[x] Capture pre-launch output
```

### NestJS
```
Execution Mode: Run immediately
Start Trigger: When process starts
Target Mode: Node.js Application
Watch Port: 9229
Integration: Replace existing logger
[x] Monitor for restart
```

## Electron Applications

```
Execution Mode: Smart detection
Start Trigger: When process starts
Target Mode: Standard Browser (CDP)
Watch Port: 9222
Integration: Replace existing logger
[x] Monitor for restart
[x] Capture pre-launch output
```

## Test Runners

### Jest with Browser
```
Execution Mode: Smart detection
Start Trigger: When process starts
Target Mode: Standard Browser (CDP)
Watch Port: 9222
Integration: Replace existing logger
[x] Capture pre-launch output
Timeout: 120
```

### Cypress
```
Execution Mode: Wait for process/port
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: Auto-detect
Integration: Companion mode
[x] Monitor for restart
```

## Development Tools

### Storybook
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 6006
Integration: Replace existing logger
[x] Monitor for restart
```

### Webpack Dev Server
```
Execution Mode: Run immediately
Start Trigger: When port opens
Target Mode: Standard Browser (CDP)
Watch Port: 8080
Integration: Replace existing logger
[x] Monitor for restart
```

## Interactive CLI Tools

For tools with menus, prompts, or user interaction:

```
Execution Mode: Wait for process/port
Start Trigger: After user interaction
Target Mode: [Your app type]
Watch Port: [Your port]
Integration: Companion mode
[x] Wait for user interaction
[x] Capture pre-launch output
```

## Custom Ports

You can manually enter any port number in the Watch Port field. Common alternatives:

- **3001, 3002** - When 3000 is busy
- **8000, 8001** - Python dev servers
- **5000, 5001** - Flask default
- **4000, 4001** - Phoenix/Elixir
- **1234** - Parcel bundler
- **7000-7999** - Custom services

## Tips

1. **Port conflicts**: If default port is busy, enter a custom port
2. **Multiple projects**: Use different ports for each
3. **Docker containers**: Use exposed port, not internal
4. **WSL/Remote**: Ensure port forwarding is configured
5. **Firewall**: Allow DevMirror to connect to your ports
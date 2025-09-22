# Integration Guide

Complete guide to integrating DevMirror into your development workflow.

## Integration Strategies

### 1. Simple Integration (Default)
Best for new projects without existing logging.

```json
"dev:mirror": "concurrently \"npx devmirror-cli\" \"npm run dev\""
```

- DevMirror runs alongside your dev server
- All console output captured
- No interference with existing tools

### 2. Companion Mode
For projects with existing loggers (like CEF logger).

```json
"dev:mirror": "npm run dev & npx devmirror-cli --companion"
```

**devmirror.config.json:**
```json
{
  "companion": true,
  "preserveLogger": true
}
```

- Preserves existing logger functionality
- DevMirror captures additional output
- No conflicts with current setup

### 3. Wait Mode
For interactive CLIs and delayed starts.

```json
"dev:mirror": "npm run dev & npx devmirror-cli --wait"
```

**devmirror.config.json:**
```json
{
  "waitMode": true,
  "waitForPort": true,
  "port": 8555
}
```

- Waits for specific conditions before starting
- Perfect for menu-driven tools
- Doesn't interfere with user interaction

### 4. Background Mode
For complex interactive environments.

**scripts/devmirror-background.js:**
```javascript
import { spawn } from 'child_process';
import net from 'net';

function checkPort(port) {
    return new Promise((resolve) => {
        const socket = net.createConnection(port, 'localhost');
        socket.on('connect', () => {
            socket.destroy();
            resolve(true);
        });
        socket.on('error', () => resolve(false));
    });
}

async function waitForPort() {
    while (true) {
        if (await checkPort(8555)) {
            console.log('Port detected! Starting DevMirror...');
            return true;
        }
        await new Promise(r => setTimeout(r, 1000));
    }
}

async function start() {
    await waitForPort();
    spawn('npx', ['devmirror-cli'], {
        stdio: ['ignore', 'ignore', 'inherit'],
        env: { ...process.env, DEVMIRROR_SILENT: 'true' }
    });
}

start().catch(console.error);
```

## Framework-Specific Integration

### React (Create React App)
```json
{
  "scripts": {
    "start:mirror": "concurrently \"npx devmirror-cli --port 3000\" \"react-scripts start\""
  }
}
```

### Vue (Vite)
```json
{
  "scripts": {
    "dev:mirror": "concurrently \"npx devmirror-cli --port 5173\" \"vite\""
  }
}
```

### Angular
```json
{
  "scripts": {
    "start:mirror": "concurrently \"npx devmirror-cli --port 4200\" \"ng serve\""
  }
}
```

### Next.js
```json
{
  "scripts": {
    "dev:mirror": "concurrently \"npx devmirror-cli\" \"next dev\""
  }
}
```

### Node.js Express
```json
{
  "scripts": {
    "dev:mirror": "concurrently \"npx devmirror-cli --mode node\" \"nodemon server.js\""
  }
}
```

## Build Tool Integration

### Webpack
```javascript
// webpack.config.js
module.exports = {
  devServer: {
    port: 8080,
    onListening: function(devServer) {
      // DevMirror will connect when port is ready
      console.log('Webpack dev server ready on port:', devServer.port);
    }
  }
};
```

### Vite
```javascript
// vite.config.js
export default {
  server: {
    port: 5173,
    open: true
  }
};
```

### Parcel
```json
{
  "scripts": {
    "dev:mirror": "concurrently \"npx devmirror-cli --port 1234\" \"parcel index.html\""
  }
}
```

## CI/CD Integration

### GitHub Actions
```yaml
- name: Run tests with DevMirror
  run: |
    npm run test:mirror
  env:
    DEVMIRROR_OUTPUT: ./test-logs
```

### Jenkins
```groovy
stage('Dev with logging') {
    steps {
        sh 'npm run dev:mirror'
        archiveArtifacts 'devmirror-logs/**/*.log'
    }
}
```

## Docker Integration

**docker-compose.yml:**
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
      - "9222:9222"  # Chrome DevTools
    environment:
      - DEVMIRROR_PORT=9222
    command: npm run dev:mirror
```

## Environment Variables

Set these in `.env` or shell:

```bash
export DEVMIRROR_MODE=cdp
export DEVMIRROR_PORT=9222
export DEVMIRROR_OUTPUT=./logs
export DEVMIRROR_SILENT=false
```

## Conditional Integration

Only run DevMirror in development:

```json
{
  "scripts": {
    "dev": "NODE_ENV=development npm run dev:mirror || npm run dev:normal"
  }
}
```

## Multiple Environments

**package.json:**
```json
{
  "scripts": {
    "dev:local": "DEVMIRROR_CONFIG=local.config.json npm run dev:mirror",
    "dev:staging": "DEVMIRROR_CONFIG=staging.config.json npm run dev:mirror",
    "dev:test": "DEVMIRROR_CONFIG=test.config.json npm run dev:mirror"
  }
}
```

## Debugging Integration Issues

1. **Test connection manually:**
```bash
curl http://localhost:9222/json
```

2. **Check if port is open:**
```bash
lsof -i :9222
```

3. **Verbose mode:**
```bash
DEVMIRROR_DEBUG=true npm run dev:mirror
```

4. **Direct CLI test:**
```bash
npx devmirror-cli --port 9222 --mode cdp
```

## Best Practices

1. **Always use specific ports** instead of auto-detection in production workflows
2. **Set appropriate timeouts** for slow-starting applications
3. **Use companion mode** when you have existing loggers
4. **Enable reconnect** for hot-reloading dev servers
5. **Clean up logs periodically** to save disk space
6. **Use environment-specific configs** for different setups
7. **Document your setup** in README for team members

## Troubleshooting Integration

### DevMirror starts too early
- Use wait mode with port detection
- Increase timeout value
- Add startup delay in script

### Conflicts with existing tools
- Use companion mode
- Run on different port
- Use background script approach

### Performance issues
- Reduce log verbosity
- Use filtering
- Disable in production builds

### Port conflicts
- Use custom ports
- Check for processes using ports
- Use port ranges for auto-detection
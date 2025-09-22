# Custom Scripts

Advanced script customization and manual configuration.

## Manual Script Creation

Instead of using the wizard or plus button, you can manually create scripts:

### Basic Mirror Script
```json
{
  "scripts": {
    "dev": "vite",
    "dev:mirror": "concurrently \"npx devmirror-cli\" \"npm run dev\""
  }
}
```

### With Custom Options
```json
{
  "scripts": {
    "dev:mirror": "npx devmirror-cli --port 3000 --mode cdp --output ./logs && npm run dev"
  }
}
```

### Sequential Execution
```json
{
  "scripts": {
    "dev:mirror": "npm run build && npx devmirror-cli & npm run serve"
  }
}
```

## Script Patterns

### Pre/Post Hooks
```json
{
  "scripts": {
    "premirror": "echo 'Starting DevMirror...'",
    "mirror": "npx devmirror-cli",
    "postmirror": "echo 'DevMirror started'"
  }
}
```

### Conditional Scripts
```json
{
  "scripts": {
    "dev": "NODE_ENV=development npm run dev:mirror || npm run dev:normal",
    "dev:mirror": "npx devmirror-cli & npm run dev:normal",
    "dev:normal": "vite"
  }
}
```

### Platform-Specific
```json
{
  "scripts": {
    "dev:mirror": "npm run dev:mirror:os",
    "dev:mirror:os": "run-script-os",
    "dev:mirror:win32": "set DEVMIRROR_MODE=cdp && npx devmirror-cli & npm run dev",
    "dev:mirror:darwin:linux": "DEVMIRROR_MODE=cdp npx devmirror-cli & npm run dev"
  }
}
```

## Environment Variables in Scripts

### Setting Variables
```json
{
  "scripts": {
    "dev:mirror": "DEVMIRROR_PORT=3000 DEVMIRROR_MODE=cdp npx devmirror-cli"
  }
}
```

### Cross-Platform with cross-env
```json
{
  "scripts": {
    "dev:mirror": "cross-env DEVMIRROR_PORT=3000 npx devmirror-cli"
  }
}
```

### Using .env Files
```json
{
  "scripts": {
    "dev:mirror": "dotenv -e .env.development npx devmirror-cli"
  }
}
```

## Complex Script Examples

### Multi-Service Development
```json
{
  "scripts": {
    "dev:all": "npm run dev:frontend & npm run dev:backend & npm run dev:mirror",
    "dev:frontend": "cd frontend && npm start",
    "dev:backend": "cd backend && npm start",
    "dev:mirror": "npx devmirror-cli --config multi.config.json"
  }
}
```

### Build and Watch
```json
{
  "scripts": {
    "dev:mirror": "npm run build:watch & npx devmirror-cli --wait",
    "build:watch": "webpack --watch"
  }
}
```

### Test with Coverage
```json
{
  "scripts": {
    "test:mirror": "npx devmirror-cli --mode node & jest --coverage"
  }
}
```

## Script Functions

### Delay Start
```json
{
  "scripts": {
    "dev:mirror": "sleep 2 && npx devmirror-cli & npm run dev"
  }
}
```

### Retry Logic
```json
{
  "scripts": {
    "dev:mirror": "until npx devmirror-cli; do sleep 1; done & npm run dev"
  }
}
```

### Port Detection
```json
{
  "scripts": {
    "dev:mirror": "wait-on tcp:3000 && npx devmirror-cli || npm run dev"
  }
}
```

## Custom Script Files

### Node.js Script
**scripts/run-with-mirror.js:**
```javascript
const { spawn } = require('child_process');
const config = require('../devmirror.config.json');

// Start DevMirror
const mirror = spawn('npx', ['devmirror-cli'], {
  stdio: 'inherit',
  env: { ...process.env, DEVMIRROR_CONFIG: JSON.stringify(config) }
});

// Start dev server after delay
setTimeout(() => {
  spawn('npm', ['run', 'dev'], { stdio: 'inherit' });
}, 2000);
```

### Shell Script
**scripts/dev-mirror.sh:**
```bash
#!/bin/bash

# Check if port is available
if lsof -Pi :9222 -sTCP:LISTEN -t >/dev/null ; then
    echo "Port 9222 is already in use"
    exit 1
fi

# Start DevMirror in background
npx devmirror-cli &
MIRROR_PID=$!

# Start dev server
npm run dev

# Cleanup on exit
trap "kill $MIRROR_PID" EXIT
```

### PowerShell Script
**scripts/dev-mirror.ps1:**
```powershell
# Start DevMirror
Start-Process -NoNewWindow -FilePath "npx" -ArgumentList "devmirror-cli"

# Wait for port
Start-Sleep -Seconds 2

# Start dev server
npm run dev
```

## Dynamic Configuration

### Based on Branch
```json
{
  "scripts": {
    "dev:mirror": "node -e \"require('./scripts/mirror-config.js')()\" && npm run dev"
  }
}
```

**scripts/mirror-config.js:**
```javascript
module.exports = function() {
  const branch = require('child_process')
    .execSync('git branch --show-current')
    .toString().trim();

  const config = {
    main: { port: 3000 },
    develop: { port: 3001 },
    feature: { port: 3002 }
  };

  const branchConfig = config[branch] || config.develop;
  process.env.DEVMIRROR_PORT = branchConfig.port;
};
```

## Script Composition

### Using npm-run-all
```json
{
  "scripts": {
    "dev:mirror": "run-p mirror dev",
    "mirror": "npx devmirror-cli",
    "dev": "vite"
  }
}
```

### Using concurrently with names
```json
{
  "scripts": {
    "dev:mirror": "concurrently -n MIRROR,APP \"npx devmirror-cli\" \"npm run dev\""
  }
}
```

### Using parallel execution
```json
{
  "scripts": {
    "dev:mirror": "npm-run-all --parallel mirror dev",
    "mirror": "npx devmirror-cli",
    "dev": "vite"
  }
}
```

## Error Handling

### Fallback Scripts
```json
{
  "scripts": {
    "dev:safe": "npm run dev:mirror || npm run dev",
    "dev:mirror": "npx devmirror-cli && npm run dev",
    "dev": "vite"
  }
}
```

### Error Recovery
```json
{
  "scripts": {
    "dev:mirror": "npx devmirror-cli || (echo 'DevMirror failed, continuing...' && npm run dev)"
  }
}
```

## Performance Scripts

### Memory Limits
```json
{
  "scripts": {
    "dev:mirror": "node --max-old-space-size=4096 node_modules/.bin/devmirror-cli"
  }
}
```

### CPU Priority
```json
{
  "scripts": {
    "dev:mirror": "nice -n 10 npx devmirror-cli & npm run dev"
  }
}
```

## Debugging Scripts

### Verbose Mode
```json
{
  "scripts": {
    "dev:mirror:debug": "DEBUG=* npx devmirror-cli --verbose"
  }
}
```

### With Node Inspector
```json
{
  "scripts": {
    "dev:mirror:inspect": "node --inspect node_modules/.bin/devmirror-cli"
  }
}
```

## Best Practices

1. **Keep scripts simple** - Complex logic belongs in separate files
2. **Use descriptive names** - `dev:mirror` is clearer than `dm`
3. **Document custom scripts** in your README
4. **Test scripts** on all target platforms
5. **Use environment variables** for configuration
6. **Handle errors gracefully** with fallbacks
7. **Clean up processes** on exit

## Common Patterns Summary

| Pattern | Script | Use Case |
|---------|--------|----------|
| Simple | `concurrently "npx devmirror-cli" "npm run dev"` | Most projects |
| Wait | `npm run dev & npx devmirror-cli --wait` | Interactive CLIs |
| Sequential | `npm run build && npx devmirror-cli` | Build first |
| Conditional | `[ -z "$CI" ] && npm run dev:mirror` | Skip in CI |
| Fallback | `npm run dev:mirror \\|\\| npm run dev` | Optional DevMirror |
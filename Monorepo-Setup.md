# Monorepo Setup

Guide for using DevMirror in monorepo projects with multiple packages.

## Automatic Detection

DevMirror automatically detects all `package.json` files in your workspace:

1. Open monorepo root in VS Code
2. DevMirror Scripts panel shows all packages
3. Each package appears as a collapsible folder
4. Configure each package independently

## Monorepo Structure Support

### Lerna
```
monorepo/
├── package.json           # Root package
├── lerna.json
└── packages/
    ├── app/
    │   └── package.json   # Detected
    ├── lib/
    │   └── package.json   # Detected
    └── cli/
        └── package.json   # Detected
```

### Yarn Workspaces
```
monorepo/
├── package.json
└── packages/
    ├── frontend/
    │   └── package.json
    ├── backend/
    │   └── package.json
    └── shared/
        └── package.json
```

### PNPM Workspaces
```
monorepo/
├── package.json
├── pnpm-workspace.yaml
└── apps/
    ├── web/
    │   └── package.json
    └── api/
        └── package.json
```

### Nx
```
monorepo/
├── package.json
├── nx.json
└── packages/
    └── [packages detected]
```

## Configuration Strategies

### 1. Root Configuration
Single config at monorepo root:

**devmirror.config.json** (root):
```json
{
  "mode": "auto",
  "outputDir": "./logs",
  "packages": {
    "frontend": { "port": 3000 },
    "backend": { "port": 8080 },
    "admin": { "port": 4000 }
  }
}
```

### 2. Package-Level Configuration
Each package has its own config:

**packages/frontend/devmirror.config.json:**
```json
{
  "mode": "cdp",
  "port": 3000,
  "outputDir": "../../logs/frontend"
}
```

**packages/backend/devmirror.config.json:**
```json
{
  "mode": "node",
  "port": 9229,
  "outputDir": "../../logs/backend"
}
```

### 3. Shared Configuration
Base config with overrides:

**devmirror.base.json:**
```json
{
  "mode": "auto",
  "reconnect": true,
  "timeout": 60000
}
```

**packages/app/devmirror.config.json:**
```json
{
  "extends": "../../devmirror.base.json",
  "port": 3000
}
```

## Port Management

Avoid port conflicts in monorepos:

### Sequential Ports
```json
{
  "packages": {
    "app1": { "port": 3000, "cdpPort": 9222 },
    "app2": { "port": 3001, "cdpPort": 9223 },
    "app3": { "port": 3002, "cdpPort": 9224 }
  }
}
```

### Port Ranges
```json
{
  "portRange": {
    "start": 3000,
    "end": 3010
  },
  "cdpPortRange": {
    "start": 9222,
    "end": 9232
  }
}
```

## Running Multiple Packages

### Concurrent Execution
**Root package.json:**
```json
{
  "scripts": {
    "dev:all": "lerna run dev:mirror --parallel",
    "dev:apps": "lerna run dev:mirror --scope=@myorg/app-*"
  }
}
```

### With npm workspaces:
```json
{
  "scripts": {
    "dev:all": "npm run dev:mirror --workspaces",
    "dev:frontend": "npm run dev:mirror -w frontend",
    "dev:backend": "npm run dev:mirror -w backend"
  }
}
```

### With yarn workspaces:
```json
{
  "scripts": {
    "dev:all": "yarn workspaces run dev:mirror",
    "dev:frontend": "yarn workspace frontend dev:mirror"
  }
}
```

### With pnpm:
```json
{
  "scripts": {
    "dev:all": "pnpm -r run dev:mirror",
    "dev:apps": "pnpm --filter './apps/**' run dev:mirror"
  }
}
```

## Log Organization

### Separate Directories
```
logs/
├── frontend/
│   ├── 2025-09-22-143052.log
│   └── current.log
├── backend/
│   ├── 2025-09-22-143052.log
│   └── current.log
└── shared/
    └── build.log
```

### Timestamped Folders
```
logs/
├── 2025-09-22/
│   ├── frontend/
│   ├── backend/
│   └── admin/
```

### Package Prefixes
```
logs/
├── frontend-2025-09-22-143052.log
├── backend-2025-09-22-143052.log
└── admin-2025-09-22-143052.log
```

## Workspace Scripts

### Root-level coordination:
```json
{
  "scripts": {
    "mirror:setup": "node scripts/setup-devmirror.js",
    "mirror:all": "npm run mirror:frontend & npm run mirror:backend",
    "mirror:frontend": "cd packages/frontend && npm run dev:mirror",
    "mirror:backend": "cd packages/backend && npm run dev:mirror",
    "mirror:clean": "rm -rf **/devmirror-logs"
  }
}
```

## VS Code Multi-Root Workspaces

**myproject.code-workspace:**
```json
{
  "folders": [
    { "path": "packages/frontend" },
    { "path": "packages/backend" },
    { "path": "packages/shared" }
  ],
  "settings": {
    "devmirror.autoDetect": true,
    "devmirror.showAllPackages": true
  }
}
```

## Filtering and Scoping

### Run specific packages:
```bash
# Lerna
lerna run dev:mirror --scope=frontend

# Yarn
yarn workspace frontend dev:mirror

# PNPM
pnpm --filter frontend dev:mirror

# Nx
nx run frontend:dev:mirror
```

### Exclude packages:
```json
{
  "devmirror": {
    "exclude": ["packages/test-utils", "packages/docs"]
  }
}
```

## Cross-Package Communication

### Shared ports configuration:
**config/ports.js:**
```javascript
module.exports = {
  frontend: 3000,
  backend: 8080,
  admin: 4000,
  cdp: {
    frontend: 9222,
    backend: 9223,
    admin: 9224
  }
};
```

### Environment variables:
**.env:**
```
FRONTEND_PORT=3000
BACKEND_PORT=8080
FRONTEND_CDP_PORT=9222
BACKEND_CDP_PORT=9223
```

## Best Practices

1. **Use consistent port numbering** across packages
2. **Centralize log output** to monorepo root
3. **Add .gitignore entries** for all log directories
4. **Document port assignments** in README
5. **Use workspace scripts** for coordination
6. **Set up CI/CD** to handle multiple packages
7. **Clean logs regularly** with workspace scripts

## Common Issues

### Port conflicts between packages
- Use sequential port numbers
- Configure each package with unique ports
- Use port detection with ranges

### Logs scattered across packages
- Configure central log directory
- Use consistent outputDir paths
- Create cleanup scripts

### Configuration duplication
- Use shared base configuration
- Set defaults at root level
- Use environment variables

### Performance with many packages
- Run only needed packages
- Use filtering and scoping
- Disable unused packages

## Example Setup Script

**scripts/setup-devmirror.js:**
```javascript
const fs = require('fs');
const path = require('path');

const packages = ['frontend', 'backend', 'admin'];
const basePorts = { frontend: 3000, backend: 8080, admin: 4000 };

packages.forEach(pkg => {
  const config = {
    mode: 'auto',
    port: basePorts[pkg],
    outputDir: `../../logs/${pkg}`
  };

  const configPath = path.join('packages', pkg, 'devmirror.config.json');
  fs.writeFileSync(configPath, JSON.stringify(config, null, 2));

  console.log(`Created config for ${pkg}`);
});
```
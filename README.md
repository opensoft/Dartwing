# Dartwing Orchestration

This is the root directory of the Dartwing Project Orchestrator. This repository serves as the main setup and coordination point for the complete Dartwing project ecosystem.

## Quick Start

1. **Clone this repository:**
   ```bash
   git clone https://github.com/opensoft/Dartwing.git dartwing
   cd dartwing
   ```

2. **Run the setup script:**
   ```bash
   bash scripts/setup-dartwing-project.sh --skip-update-project
   ```

3. **Initialize the app's pinned Flutter library:**
   ```bash
   git -C app submodule sync -- lib/dart_wing
   git -C app submodule update --init -- lib/dart_wing
   ```

All component checkouts use public HTTPS URLs. The
[installation guide](install.md#building-the-app) covers the Android APK build.

## Project Components

The Dartwing project has four component repositories:

| Component | Directory | Description | Repository |
|-----------|-----------|-------------|------------|
| **Flutter App** | `app/` | Mobile application built with Flutter | [dartwing-app](https://github.com/opensoft/dartwing-app) |
| **Gateway Service** | `gateway/` | .NET backend API service | [dartwing-gateway](https://github.com/opensoft/dartwing-gateway) |
| **Flutter Library** | `flutter/` | Shared Flutter components and utilities | [dartwing-flutter](https://github.com/opensoft/dartwing-flutter) |
| **Frappe Integration** | `frappe/` | Frappe ERP integration module | [dartwing-frappe](https://github.com/opensoft/dartwing-frappe) |

## Development Workflow

### Making Changes
1. Navigate to the appropriate component directory (`app/`, `gateway/`, `flutter/`, or `frappe/`)
2. Make your changes
3. Commit and push changes within that component's git repository
4. Each component maintains its own git history and workflow

### Updating to Latest
To pull the latest changes from all component repositories:
```bash
./scripts/setup-dartwing-project.sh
```

### Setup Script Options
```bash
# Clone/update specific branch (default: main)
./scripts/setup-dartwing-project.sh --branch feature/my-branch

# Skip running the update-project configuration script  
./scripts/setup-dartwing-project.sh --skip-update-project

# Show help
./scripts/setup-dartwing-project.sh --help
```

## Architecture

```
<project-root>/ (orchestrator)
├── bin/
│   ├── new-workspace.sh           # Smart script resolver
│   └── del-workspace.sh           # Smart script resolver
├── scripts/
│   └── setup-project.sh           # Main setup script
├── README.md                      # This file
├── docs/                          # Documentation
├── .gitignore                     # Excludes cloned components
│
├── app/                           # Flutter mobile app (cloned)
│   └── .devcontainer/             # Development environment
│
├── gateway/                       # .NET backend service (cloned)
│   ├── .devcontainer/             # Development environment
│   └── src/                       # Source code
│
├── flutter/                       # Shared Flutter library (cloned)
│   ├── core/                      # Core utilities
│   ├── network/                   # API clients  
│   └── gui/                       # UI components
│
└── frappe/                        # Frappe ERP integration (cloned)
    ├── workspaces/                # Multi-branch workspaces
    ├── scripts/                   # Workspace management
    └── .devcontainer/             # Development environment
```

## Requirements

- **Git** with SSH keys or HTTPS access to GitHub
- **WSL/Linux environment** (for the update-project script)
- **Flutter SDK** (configured by the setup process)
- **.NET SDK** (for gatekeeper service development)

## Benefits of This Approach

- **Modular Development**: Each component can be developed, versioned, and deployed independently
- **Clean Separation**: Frontend, backend, and shared code are properly separated
- **Easy Onboarding**: New developers just need to run one script
- **Consistent Environment**: All developers get the same setup via update-project script
- **Flexible Deployment**: Components can be deployed to different environments independently

## Documentation

- **[CLAUDE.md](CLAUDE.md)** - Guidance for AI assistants working with this codebase
- **[arch.md](arch.md)** - Detailed architecture documentation
- **Component READMEs** - Each component directory has its own README with specific instructions

## Support

This orchestrator is designed to work with the Dartwingers development environment and toolchain. It integrates with:
- DevBench development environment
- Update-project configuration scripts  
- Azure DevOps repositories
- WSL-based development workflow

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

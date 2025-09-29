# FreeAllegiance Build System Guide
## Comprehensive Build Configuration and Development Setup

**Source**: [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)  
**Purpose**: Detailed build system documentation for FreeAllegiance development

---

## 🎯 OVERVIEW

FreeAllegiance uses a multi-version Visual Studio solution approach with support for both Visual Studio projects and CMake builds. The build system accommodates different development environments and target configurations.

---

## 🏗️ BUILD SYSTEM ARCHITECTURE

### Visual Studio Solutions
The repository maintains multiple Visual Studio solution versions:
- **VS2005**: Legacy Visual Studio 2005 support
- **VS2008**: Visual Studio 2008 support  
- **VS2010**: Visual Studio 2010 support
- **VS2015**: Visual Studio 2015 support
- **VS2017**: Visual Studio 2017 support
- **VS2022**: Current Visual Studio 2022 support (recommended)

### CMake Integration
Modern CMake support for cross-platform development:
- CMake 3.1+ required
- Steam integration option
- Module-based build system

---

## 🛠️ DEVELOPMENT ENVIRONMENT SETUP

### Prerequisites Installation

#### 1. Visual Studio Community Edition
- Download: [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)
- Required Workloads:
  - .NET desktop development
  - Desktop development with C++

#### 2. Required Components
- **C++ MFC for latest v143 build tools** (x86 & x64)
- **Windows 10/11 SDK**
- **MSVC v143 compiler toolset**

#### 3. DirectX SDK (June 2010)
- Download: [https://www.microsoft.com/en-us/download/details.aspx?id=6812](https://www.microsoft.com/en-us/download/details.aspx?id=6812)
- Alternative: Extract `include` and `lib` folders and set `DXSDK_DIR` environment variable

### Environment Variables
Set the following environment variables:
```bash
DXSDK_DIR=C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)
```

---

## 🔨 BUILD CONFIGURATIONS

### Visual Studio Build Configurations
- **Debug**: Standard debug build
- **FZDebug**: FreeAllegiance debug configuration
- **FZRelease**: FreeAllegiance release configuration  
- **Release**: Standard release build

### Recommended Build Configuration
Use **FZDebug** or **FZRelease** configurations for FreeAllegiance-specific optimizations.

---

## 📁 PROJECT ORGANIZATION

### Main Application Projects
```
src/
├── WinTrek/          # Main client application
├── FedSrv/           # Game server
├── lobby/            # Lobby system
└── Igc/              # Game logic library
```

### Support Libraries
```
src/
├── zlib/             # Compression library
├── engine/           # 3D graphics engine
├── effect/           # Visual effects system
├── clintlib/         # Client-side library
├── _Utility/         # Utility framework
├── soundengine/      # Audio engine
└── training/         # Training missions
```

### Legacy/Deprecated Projects
- **AGC**: Legacy administrative interface
- **AllSrvUI**: Legacy server administration
- **AutoUpdate**: Legacy update system
- **cvh**: Legacy collision hull tools
- **mdlc**: Legacy model compiler
- **reloader**: Legacy reloading system

---

## 🚀 BUILD PROCESS

### Visual Studio Build
1. Open `src\VS2022\Allegiance.sln`
2. Select build configuration (FZDebug/FZRelease recommended)
3. Build solution (Ctrl+Shift+B)
4. Check output for any missing dependencies

### CMake Build
```bash
mkdir build
cd build
cmake .. -DUSE_STEAM=OFF
cmake --build . --config Release
```

### Steam Integration
To enable Steam integration:
```bash
cmake .. -DUSE_STEAM=ON
```

---

## 🔧 BUILD TROUBLESHOOTING

### Common Issues

#### Missing DirectX SDK
**Error**: Cannot find DirectX headers or libraries
**Solution**: 
- Install DirectX SDK (June 2010)
- Set `DXSDK_DIR` environment variable
- Verify `d3d9.h` is accessible

#### MFC Not Found
**Error**: MFC libraries not found
**Solution**:
- Install "C++ MFC for latest v143 build tools"
- Use Visual Studio Installer to add missing components

#### Build Configuration Issues
**Error**: Debug configuration fails
**Solution**:
- Switch to FZDebug or FZRelease configuration
- These configurations have FreeAllegiance-specific settings

#### NuGet Package Restore
**Error**: Package restore fails
**Solution**:
```bash
nuget restore VS2022/Allegiance.sln
```

---

## 📊 CI/CD INTEGRATION

### AppVeyor Configuration
The project includes AppVeyor CI/CD configuration:

```yaml
version: 1.0.{build}
image: Visual Studio 2017
configuration:
- FZDebug
- FZRetail
before_build:
  - nuget restore VS2017/Allegiance.sln
build:
  project: VS2017/Allegiance.sln
  parallel: true
  verbosity: minimal
```

### Build Status
[![Build status](https://ci.appveyor.com/api/projects/status/mllnn7jx72ge8u6s/branch/master?svg=true)](https://ci.appveyor.com/project/BackTrak/allegiance)

---

## 🎮 DEVELOPMENT WORKFLOW

### Recommended Development Process
1. **Clone Repository**: Get latest source code
2. **Setup Environment**: Install Visual Studio and DirectX SDK
3. **Build Solution**: Use FZDebug configuration for development
4. **Test Build**: Verify all components compile successfully
5. **Run Application**: Test client, server, and lobby components

### Code Organization
- **Client Code**: `src/WinTrek/`
- **Server Code**: `src/FedSrv/`
- **Shared Libraries**: `src/_Utility/`, `src/engine/`
- **Game Logic**: `src/Igc/`

---

## 🔗 RESOURCES AND DOCUMENTATION

### Community Resources
- **Official Forums**: [https://www.freeallegiance.org/forums/](https://www.freeallegiance.org/forums/)
- **Discord Community**: [https://discord.gg/TXGmynB](https://discord.gg/TXGmynB)
- **Code Documentation**: [http://www.freeallegiance.org/FAW/index.php/Code_documentation](http://www.freeallegiance.org/FAW/index.php/Code_documentation)

### Build Resources
- **Detailed Build Instructions**: [https://paper.dropbox.com/doc/FreeAllegiance-build-instructions-LVrOqhj4PnD0UWkohmxmW](https://paper.dropbox.com/doc/FreeAllegiance-build-instructions-LVrOqhj4PnD0UWkohmxmW)
- **Issue Tracking**: [https://trello.com/b/0ApAZt6p/steam-release-testing-dx9](https://trello.com/b/0ApAZt6p/steam-release-testing-dx9)

---

*This guide provides comprehensive build system documentation for FreeAllegiance development, integrating information from the official repository.*

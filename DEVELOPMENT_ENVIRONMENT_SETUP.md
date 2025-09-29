# FreeAllegiance Development Environment Setup
## Complete Development Environment Configuration Guide

**Source**: [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)  
**Purpose**: Step-by-step development environment setup for FreeAllegiance contributors

---

## 🎯 OVERVIEW

This guide provides a complete setup process for developing FreeAllegiance, including all required tools, dependencies, and configuration steps.

---

## 📋 SYSTEM REQUIREMENTS

### Operating System
- **Windows 10/11** (recommended)
- **Windows 8.1** (minimum supported)
- **64-bit architecture** (required for modern development tools)

### Hardware Requirements
- **RAM**: 8GB minimum, 16GB recommended
- **Storage**: 10GB free space for development tools and source code
- **Graphics**: DirectX 9 compatible graphics card
- **CPU**: Multi-core processor recommended

---

## 🛠️ REQUIRED SOFTWARE INSTALLATION

### 1. Visual Studio Community Edition

#### Download and Installation
1. Visit [Visual Studio Downloads](https://www.visualstudio.com/downloads/)
2. Download **Visual Studio Community 2022** (free)
3. Run installer as Administrator

#### Required Workloads
During installation, select these workloads:
- ✅ **.NET desktop development**
- ✅ **Desktop development with C++**

#### Required Individual Components
Under **Individual Components** tab, ensure these are selected:
- ✅ **C++ MFC for latest v143 build tools (x86 and x64)**
- ✅ **Windows 10/11 SDK** (latest version)
- ✅ **MSVC v143 - VS 2022 C++ x64/x86 build tools**
- ✅ **CMake tools for Visual Studio**
- ✅ **Git for Windows**

### 2. Microsoft DirectX SDK

#### Download
1. Visit [DirectX SDK Downloads](https://www.microsoft.com/en-us/download/details.aspx?id=6812)
2. Download **Microsoft DirectX SDK (June 2010)**
3. Run installer as Administrator

#### Alternative Installation (Recommended)
If the full installer fails:
1. Extract the DirectX SDK ZIP file
2. Copy `include` and `lib` folders to `C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)\`
3. Set environment variable `DXSDK_DIR=C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)`

### 3. Git Configuration

#### Install Git for Windows
```bash
# Verify Git installation
git --version

# Configure Git (replace with your information)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

#### Clone Repository
```bash
git clone https://github.com/FreeAllegiance/Allegiance.git
cd Allegiance
```

---

## ⚙️ ENVIRONMENT CONFIGURATION

### Environment Variables Setup

#### Windows Environment Variables
Add these to your system PATH or user environment variables:

```bash
# DirectX SDK
DXSDK_DIR=C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)

# Add DirectX to PATH
PATH=%DXSDK_DIR%\Lib\x64;%DXSDK_DIR%\Lib\x86;%PATH%
```

#### Verification
Open Command Prompt and verify:
```bash
echo %DXSDK_DIR%
# Should output: C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)

dir "%DXSDK_DIR%\Include\d3d9.h"
# Should find the DirectX header file
```

### Visual Studio Configuration

#### Solution Setup
1. Open Visual Studio 2022
2. Open `src\VS2022\Allegiance.sln`
3. Wait for solution to load and install required tools if prompted

#### Build Configuration
- Select **FZDebug** configuration for development
- Select **FZRelease** configuration for testing
- Avoid using standard **Debug** configuration

---

## 🔨 BUILD VERIFICATION

### Initial Build Test
1. **Clean Solution**: Build → Clean Solution
2. **Rebuild Solution**: Build → Rebuild Solution
3. **Check Output**: Verify no errors in Build Output window

### Expected Build Output
```
========== Rebuild All: 45 succeeded, 0 failed, 0 skipped ==========
```

### Common Build Issues and Solutions

#### Issue: "Cannot open include file: 'd3d9.h'"
**Solution**: 
- Verify DirectX SDK installation
- Check DXSDK_DIR environment variable
- Restart Visual Studio after setting environment variables

#### Issue: "MFC libraries not found"
**Solution**:
- Use Visual Studio Installer
- Add "C++ MFC for latest v143 build tools"
- Restart Visual Studio

#### Issue: "Package restore failed"
**Solution**:
```bash
# In Package Manager Console
Update-Package -reinstall
# Or manually restore
nuget restore src\VS2022\Allegiance.sln
```

---

## 🧪 DEVELOPMENT TESTING

### Test Build Configurations

#### Debug Testing
1. Set configuration to **FZDebug**
2. Build solution
3. Run client application from `src\WinTrek\Debug\`
4. Verify application launches without errors

#### Release Testing
1. Set configuration to **FZRelease**
2. Build solution
3. Test performance and stability

### Component Testing

#### Client Application
- Launch: `src\WinTrek\FZDebug\Allegiance.exe`
- Verify: Graphics initialization, audio systems, UI loading

#### Server Application
- Launch: `src\FedSrv\FZDebug\FedSrv.exe`
- Verify: Server startup, network initialization

#### Lobby System
- Launch: `src\lobby\FZDebug\lobby.exe`
- Verify: Lobby interface, server connectivity

---

## 🔧 DEVELOPMENT TOOLS

### Recommended Extensions
Install these Visual Studio extensions:
- **Visual Assist** (optional, for enhanced C++ development)
- **GitLens** (Git integration)
- **Productivity Power Tools** (development productivity)

### Debugging Tools
- **Visual Studio Debugger**: Integrated debugging support
- **Application Verifier**: Memory debugging (optional)
- **DirectX Debug Runtime**: Graphics debugging (optional)

### Code Analysis
Enable code analysis:
1. Project Properties → Code Analysis
2. Enable "Run Code Analysis on Build"
3. Configure analysis rules for C++ projects

---

## 📊 PROJECT STRUCTURE UNDERSTANDING

### Main Components
```
Allegiance/
├── src/
│   ├── WinTrek/          # Client application
│   ├── FedSrv/           # Game server
│   ├── lobby/            # Lobby system
│   ├── Igc/              # Game logic library
│   ├── engine/           # 3D graphics engine
│   ├── effect/           # Visual effects
│   ├── soundengine/      # Audio system
│   ├── _Utility/         # Utility framework
│   ├── training/         # Training missions
│   └── zlib/             # Compression library
├── artwork/              # Game assets
├── VS2022/               # Visual Studio 2022 solution
└── cmake/                # CMake configuration
```

### Key Development Areas
- **Client Development**: `src/WinTrek/`
- **Server Development**: `src/FedSrv/`
- **Game Logic**: `src/Igc/`
- **Graphics Engine**: `src/engine/`
- **Audio Systems**: `src/soundengine/`
- **Network Code**: `src/_Utility/`

---

## 🚀 NEXT STEPS

### Development Workflow
1. **Make Changes**: Edit source code in appropriate directories
2. **Build Solution**: Use FZDebug configuration
3. **Test Changes**: Run client/server applications
4. **Debug Issues**: Use Visual Studio debugger
5. **Commit Changes**: Use Git to track modifications

### Contributing Guidelines
1. **Fork Repository**: Create your own fork
2. **Create Branch**: Use descriptive branch names
3. **Make Changes**: Follow existing code style
4. **Test Thoroughly**: Ensure builds and runs correctly
5. **Submit Pull Request**: Provide clear description of changes

### Community Resources
- **Forums**: [FreeAllegiance Forums](https://www.freeallegiance.org/forums/)
- **Discord**: [FreeAllegiance Discord](https://discord.gg/TXGmynB)
- **Documentation**: [Code Documentation](http://www.freeallegiance.org/FAW/index.php/Code_documentation)

---

## ✅ VERIFICATION CHECKLIST

Before starting development, verify:
- [ ] Visual Studio 2022 installed with required workloads
- [ ] DirectX SDK installed and DXSDK_DIR set
- [ ] Git configured and repository cloned
- [ ] Solution builds successfully with FZDebug configuration
- [ ] Client application launches without errors
- [ ] Development environment variables configured
- [ ] Build output shows no errors or warnings

---

*This setup guide ensures a complete and functional FreeAllegiance development environment for contributors and developers.*

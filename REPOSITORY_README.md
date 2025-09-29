# FreeAllegiance Repository Documentation
## Official Repository Information and Build Instructions

**Source**: [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)  
**Purpose**: Integration of official repository documentation into Allegiance2 specifications

---

## 🎯 BUILD STATUS

[![Build status](https://ci.appveyor.com/api/projects/status/mllnn7jx72ge8u6s/branch/master?svg=true)](https://ci.appveyor.com/project/BackTrak/allegiance)

## 📦 INSTALLATION REQUIREMENTS

### Visual Studio Setup
Download and install the latest **Visual Studio Community Edition**: [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)

### DirectX SDK
Download and install the latest **Microsoft DirectX SDK (June 2010)**: [https://www.microsoft.com/en-us/download/details.aspx?id=6812](https://www.microsoft.com/en-us/download/details.aspx?id=6812)

> **Note**: If you don't want to install the full SDK, just extract the DirectX `include` and `lib` folders somewhere and set the environment variable `DXSDK_DIR` to their parent directory.

### Build Setup
Launch Visual Studio and open the main solution: `src\VS2022\Allegiance.sln`

There should be a prompt in the solution view to install required tools. If this is not the case, the installation will need to be modified. This can be accessed from the installer, or from the Tab `Tools` → `Get Tools And Features`.

## 🛠️ REQUIRED TOOLS

### Workloads
#### Desktop & Mobile
- .NET desktop development
- Desktop development with C++

### Individual Components
#### SDK's, libraries, and frameworks
- C++ MFC for latest v143 build tools (x86 & x64)

## 🔨 BUILD INSTRUCTIONS

Once the solution is open, there is a button at the top to build. The configuration might need to change from `Debug` to `FZDebug`, `FZRelease`, or `Release`, if `Debug` does not build correctly.

## 🏗️ PROJECT STRUCTURE

### Main Projects
- **Allegiance** (`WinTrek` folder): The main client program
- **Server** (`FedSrv` folder): The game server
- **Lobby** (`lobby` folder): The game lobby
- **IGC** (`Igc` folder): Game logic library

### Sub Projects
- **`zlib`**: Various low level libraries used by all projects
- **`engine`**: 3D graphics engine
- **`effect`**: Visual effects engine above `engine`
- **`clintlib`**: Client library
- **`utility`** (folder name is `_Utility`): Various high level libraries used by the main projects (notably: network code and collision detection)
- **`soundengine`**: Sound engine
- **`training`**: Single player training missions

### Obsolete Projects
- **AGC**
- **AllSrvUI**
- **AutoUpdate**
- **cvh**
- **mdlc**
- **reloader**

## 🔗 COMMUNITY LINKS

- **Forums**: [https://www.freeallegiance.org/forums/](https://www.freeallegiance.org/forums/)
- **Discord**: [https://discord.gg/TXGmynB](https://discord.gg/TXGmynB)
- **Kage Code Documentation**: [http://www.freeallegiance.org/FAW/index.php/Code_documentation](http://www.freeallegiance.org/FAW/index.php/Code_documentation)
- **Dropbox Build Instructions**: [https://paper.dropbox.com/doc/FreeAllegiance-build-instructions-LVrOqhj4PnD0UWkohmxmW](https://paper.dropbox.com/doc/FreeAllegiance-build-instructions-LVrOqhj4PnD0UWkohmxmW)
- **Trello Bug Reports/Feature Requests**: [https://trello.com/b/0ApAZt6p/steam-release-testing-dx9](https://trello.com/b/0ApAZt6p/steam-release-testing-dx9)

---

## 📋 CMake Configuration

The repository includes CMake support with the following configuration:

```cmake
CMAKE_MINIMUM_REQUIRED(VERSION 3.1)
PROJECT(Allegiance)

OPTION(USE_STEAM "Use steam" OFF)

MACRO(SET_MODULE MODULE_NAME)
    ADD_DEFINITIONS(-D__MODULE__="${MODULE_NAME}")
    INCLUDE_DIRECTORIES(../Inc)
    IF (USE_STEAM)
        INCLUDE_DIRECTORIES(../Lib/steam)
    ELSE()
        ADD_DEFINITIONS(-DNO_STEAM)
    ENDIF()
ENDMACRO()

ADD_SUBDIRECTORY(src)
```

## 🚀 CI/CD Configuration

The project uses AppVeyor for continuous integration:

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

---

*This documentation integrates official repository information from FreeAllegiance/Allegiance into the Allegiance2 specification system.*

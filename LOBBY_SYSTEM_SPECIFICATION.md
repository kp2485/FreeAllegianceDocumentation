# LOBBY SYSTEM SPECIFICATION
## Comprehensive Guide to Lobby Architecture in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) codebase and community documentation  
**Purpose**: Technical specification for understanding and documenting lobby systems in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The lobby system in Allegiance serves as the central hub for multiplayer matchmaking, server management, and player coordination. It acts as an intermediary between game clients and game servers, handling authentication, mission creation, player tracking, and real-time game state synchronization. The lobby architecture supports both free and authenticated modes, integrates with Steam for modern authentication, and provides comprehensive server discovery and management capabilities.

---

## 🏗️ LOBBY ARCHITECTURE OVERVIEW

### **Core System Components**

1. **Lobby Application (CLobbyApp)**: Central coordinator managing all lobby operations
2. **Client Management**: Handles connections from game clients seeking to join games
3. **Server Management**: Manages connections from game servers hosting missions
4. **Mission Management**: Tracks active games and their state information
5. **Authentication System**: Validates player credentials and manages access control
6. **Message Routing**: Facilitates communication between clients, servers, and lobby

### **Network Architecture**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Game Client   │    │   Lobby Server  │    │  Game Server    │
│                 │    │                 │    │                 │
│ - Authentication│◄──►│ - Client Mgmt   │◄──►│ - Mission Host  │
│ - Server Browse │    │ - Server Mgmt   │    │ - Player Host   │
│ - Join Games    │    │ - Mission Track │    │ - Game State    │
│ - Chat/Comm     │    │ - Auth System   │    │ - Updates       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 📋 LOBBY COMPONENT SPECIFICATIONS

### **1. LOBBY APPLICATION (CLobbyApp)**

#### **Core Responsibilities**
- **Session Management**: Hosts separate sessions for clients and servers
- **Message Processing**: Routes and processes all inter-system communications
- **Performance Monitoring**: Tracks system performance and connection statistics
- **Configuration Management**: Handles registry-based configuration and settings
- **Steam Integration**: Manages Steam authentication and DRM hash distribution

#### **Key Features**
- **Dual Session Hosting**: Separate FedMessaging sessions for clients (port 2302) and servers (port 2303)
- **Performance Counters**: Real-time monitoring of connections, missions, and player counts
- **Auto-Update System**: Manages client file updates and version synchronization
- **Zone Integration**: Reports game information to Zone web servers for public visibility

#### **Configuration Options**
```cpp
// Registry-based configuration
- ClientPort: 2302 (default lobby client port)
- fProtocol: true (enable protocol validation)
- fFreeLobby: true/false (free vs authenticated mode)
- fCheckCDKey: true/false (CD key validation)
- AUTH_ON: 0/1 (authentication system enable)
- GameInfoServers: IP addresses for Zone reporting
- GameInfoInterval: 25 (seconds between Zone reports)
```

### **2. CLIENT MANAGEMENT SYSTEM**

#### **Client Connection Handling**
- **Connection Validation**: Verifies client authenticity and protocol compatibility
- **Authentication Processing**: Handles Steam authentication and CD key validation
- **Player Tracking**: Maintains active player lists and mission assignments
- **Message Routing**: Forwards client requests to appropriate servers

#### **Client States**
- **Connected**: Successfully connected to lobby
- **Authenticated**: Passed authentication checks
- **In Mission**: Currently participating in a game
- **In Lobby**: Connected but not in a game

#### **Key Client Operations**
- **Server Discovery**: Browse available game servers and missions
- **Mission Joining**: Connect to specific game missions
- **Chat Communication**: Lobby-wide and mission-specific messaging
- **File Updates**: Download required game files and updates

### **3. SERVER MANAGEMENT SYSTEM**

#### **Server Registration**
- **Connection Establishment**: Servers connect to lobby on startup
- **Capability Reporting**: Servers report their supported game types and limits
- **Health Monitoring**: Lobby monitors server health and connection status
- **Load Balancing**: Distributes players across available servers

#### **Server States**
- **Connected**: Successfully connected to lobby
- **Active**: Hosting missions and accepting players
- **Paused**: Temporarily not accepting new missions
- **Overloaded**: At capacity and not accepting new players

#### **Server Capabilities**
- **Mission Hosting**: Create and manage game missions
- **Player Management**: Handle player connections and disconnections
- **Game State Updates**: Report mission status and player counts
- **Core File Management**: Distribute game core files to clients

### **4. MISSION MANAGEMENT SYSTEM**

#### **Mission Lifecycle**
1. **Creation**: Server creates mission with specific parameters
2. **Configuration**: Set game rules, player limits, and mission type
3. **Player Assignment**: Lobby assigns players to missions
4. **State Tracking**: Monitor mission progress and player status
5. **Termination**: Clean up mission resources when game ends

#### **Mission Information Structure**
```cpp
struct FMD_LS_LOBBYMISSIONINFO {
    char szGameName[c_cbName];           // Mission name
    char szGameDetailsFiles[c_cbFileName]; // Game configuration files
    char szIGCStaticFile[c_cbFileName];   // Core game file
    char szServerName[c_cbName];         // Hosting server name
    char szServerAddr[c_cbName];         // Server IP address
    DWORD dwPort;                        // Server port
    DWORD dwCookie;                      // Unique mission identifier
    unsigned dwStartTime;                // Mission start timestamp
    short nMinRank, nMaxRank;            // Player rank requirements
    unsigned nNumPlayers:11;             // Current player count
    unsigned nMaxPlayersPerGame:11;      // Maximum players allowed
    unsigned nMinPlayersPerTeam:8;       // Minimum team size
    unsigned nMaxPlayersPerTeam:8;       // Maximum team size
    unsigned nTeams:3;                   // Number of teams
    bool fCountdownStarted:1;            // Game countdown active
    bool fInProgress:1;                  // Game in progress
    bool fMSArena:1;                     // Microsoft Arena mode
    bool fScoresCount:1;                 // Scores count for ranking
    bool fInvulnerableStations:1;        // Stations invulnerable
    bool fAllowDevelopments:1;           // Allow technology development
    bool fLimitedLives:1;                // Limited respawns
    bool fConquest:1;                    // Conquest game mode
    bool fDeathMatch:1;                  // Deathmatch mode
    bool fCountdown:1;                   // Countdown timer enabled
    bool fProsperity:1;                  // Prosperity game mode
    bool fArtifacts:1;                   // Artifacts enabled
    bool fFlags:1;                       // Flag capture mode
    bool fTerritorial:1;                 // Territorial control
    bool fGuaranteedSlotsAvailable:1;    // Guaranteed player slots
    bool fAnySlotsAvailable:1;           // Any slots available
    bool fSquadGame:1;                   // Squad-based gameplay
    bool fEjectPods:1;                   // Eject pods enabled
};
```

#### **Mission Types and Modes**
- **Conquest**: Territory control and base capture
- **Deathmatch**: Elimination-based combat
- **Prosperity**: Economic victory conditions
- **Artifacts**: Special objective collection
- **Flags**: Capture the flag gameplay
- **Territorial**: Zone control mechanics
- **Squad Games**: Team-based organized play

---

## 🔐 AUTHENTICATION SYSTEM

### **Steam Integration**

#### **Steam Authentication Process**
1. **Client Authentication**: Client provides Steam ID and authentication ticket
2. **Ticket Validation**: Lobby validates Steam authentication ticket
3. **Player Identification**: Extract Steam ID for player tracking
4. **Ban Checking**: Verify player against ban database
5. **Session Creation**: Create authenticated player session

#### **Steam API Integration**
```cpp
// Steam authentication validation
EBeginAuthSessionResult result = SteamGameServer()->BeginAuthSession(
    steamAuthTicket, 
    steamAuthTicketLen, 
    steamID
);

// Ban checking via web API
std::string url = banCheckUrl + "?apiKey=" + apiKey + "&steamID=" + steamID;
```

#### **Authentication Modes**
- **Free Lobby**: No authentication required, open access
- **Authenticated Lobby**: Steam authentication required
- **CD Key Validation**: Legacy CD key checking (deprecated)
- **Hybrid Mode**: Supports both authenticated and free players

### **Player Management**

#### **Player Tracking**
- **CD Key Mapping**: Track players by CD key for duplicate prevention
- **Name Management**: Handle player name conflicts and changes
- **Mission Assignment**: Track which mission each player is in
- **Connection State**: Monitor player connection status

#### **Duplicate Prevention**
- **Name Conflicts**: Boot existing players with same name
- **CD Key Conflicts**: Prevent multiple logins with same key
- **IP Tracking**: Monitor connections from same IP address
- **Session Management**: Clean up disconnected player sessions

---

## 📡 MESSAGE PROTOCOL SYSTEM

### **Message Categories**

#### **Client-to-Lobby Messages**
- **Authentication**: Login and credential validation
- **Server Discovery**: Request list of available servers
- **Mission Joining**: Request to join specific mission
- **Chat Messages**: Lobby and mission communication
- **File Requests**: Download game files and updates

#### **Server-to-Lobby Messages**
- **Registration**: Server startup and capability reporting
- **Mission Updates**: Mission state and player count changes
- **Player Management**: Player join/leave notifications
- **Health Reports**: Server status and performance data
- **Core File Updates**: New game core file availability

#### **Lobby-to-Client Messages**
- **Server Lists**: Available servers and missions
- **Mission Information**: Detailed mission parameters
- **Player Updates**: Other players' status changes
- **System Messages**: Lobby announcements and notifications
- **File Update Notifications**: New files available for download

#### **Lobby-to-Server Messages**
- **Player Assignments**: New players joining missions
- **Player Removals**: Players leaving or being kicked
- **Mission Commands**: Start, stop, or modify missions
- **System Updates**: Lobby configuration changes
- **DRM Hash Updates**: New Steam DRM hash files

### **Message Structure**
```cpp
// Base message structure
struct FEDMESSAGE {
    DWORD dwMessageID;        // Message type identifier
    DWORD dwSize;            // Total message size
    DWORD dwTime;            // Timestamp
    BYTE data[];             // Message-specific data
};

// Example: Mission information message
DEFINE_FEDMSG(LS, LOBBYMISSIONINFO, 301)
    FM_VAR_ITEM(szGameName);
    FM_VAR_ITEM(szGameDetailsFiles);
    FM_VAR_ITEM(szIGCStaticFile);
    FM_VAR_ITEM(szServerName);
    FM_VAR_ITEM(szServerAddr);
    DWORD dwPort;
    DWORD dwCookie;
    // ... additional mission parameters
END_FEDMSG
```

---

## 🎮 GAME DISCOVERY AND MATCHMAKING

### **Server Discovery Process**

#### **Client Server Browsing**
1. **Connection**: Client connects to lobby
2. **Server Request**: Client requests list of available servers
3. **Server List**: Lobby returns active servers and missions
4. **Mission Selection**: Client chooses mission to join
5. **Connection Redirect**: Lobby provides server connection details

#### **Server Information Structure**
```cpp
struct ServerInfo {
    char szServerName[c_cbName];        // Server display name
    char szServerAddr[c_cbName];        // Server IP address
    DWORD dwPort;                       // Server port
    int nMaxPlayers;                    // Maximum players supported
    int nCurrentPlayers;                // Current player count
    int nMissionCount;                  // Number of active missions
    bool fPaused;                       // Server paused state
    char szLocation[c_cbFileName];      // Server location
    char szVersion[18];                 // Server version
};
```

### **Mission Filtering and Sorting**

#### **Filter Criteria**
- **Player Count**: Minimum/maximum players
- **Game Mode**: Conquest, Deathmatch, etc.
- **Rank Requirements**: Minimum player rank
- **Server Location**: Geographic proximity
- **Mission Status**: In progress, waiting, etc.

#### **Sorting Options**
- **Player Count**: Most/least players
- **Server Load**: Server capacity utilization
- **Ping/Latency**: Network performance
- **Mission Type**: Game mode preference
- **Creation Time**: Newest/oldest missions

---

## 🔧 PERFORMANCE MONITORING

### **Performance Counters**

#### **Lobby Performance Metrics**
```cpp
struct LOBBY_COUNTERS {
    DWORD cPlayersLobby;           // Players in lobby
    DWORD cPlayersMissions;        // Players in missions
    DWORD cServers;                // Connected servers
    DWORD cMissions;               // Active missions
    DWORD cOutboundQueueLength;    // Outbound message queue
    DWORD cOutboundQueueSize;      // Outbound queue size
    DWORD cInboundQueueLength;     // Inbound message queue
    DWORD cInboundQueueSize;       // Inbound queue size
    float timeInnerLoop;           // Main loop timing
};
```

#### **Per-Server Performance Metrics**
```cpp
struct PER_SERVER_COUNTERS {
    DWORD cMissions;               // Missions on this server
    DWORD cPlayers;                // Players on this server
    DWORD percentLoad;             // Server load percentage
};
```

### **Health Monitoring**

#### **Server Health Checks**
- **Roll Call System**: Periodic server status verification
- **Connection Monitoring**: Track server connection stability
- **Performance Tracking**: Monitor server load and capacity
- **Automatic Cleanup**: Remove unresponsive servers

#### **Client Health Monitoring**
- **Connection Stability**: Track client connection quality
- **Message Processing**: Monitor client message handling
- **Authentication Status**: Verify client authentication state
- **Session Management**: Clean up disconnected clients

---

## 🌐 ZONE INTEGRATION

### **Game Information Reporting**

#### **Zone Protocol Integration**
The lobby reports game information to Zone web servers using the ZGameInfo protocol:

```cpp
struct ZGameServerInfoMsg {
    uint32 protocolSignature;      // 'guis' signature
    uint32 protocolVersion;        // Protocol version (6)
    uint16 numEntries;             // Number of game instances
    ZGameInstanceInfoMsg info[1];  // Game instance data
};

struct ZGameInstanceInfoMsg {
    uint32 gameAddr;               // Game IP address
    uint16 gamePort;               // Game port
    uint16 serviceType;            // Service type (GAME)
    byte order;                    // Display order
    byte gameState;                // Game state (Active/Full)
    uint32 gameVersion;            // Game version
    uint32 numPlayers;             // Current players
    uint32 numGamesServed;         // Total games served
    uint16 numTables;              // Number of tables
    uint16 numTablesInUse;         // Tables in use
    char gameInternalName[16];     // Internal game name
    char gameFriendlyName[64];     // Display name
    char gameRoomDescription[32];  // Room description
    char setupToken[64];           // Setup token
    uint16 blobsize;               // Additional data size
    uint32 maxPopulation;          // Maximum players
    uint32 numNotPlaying;          // Players in lobby
    uint32 numSysops;              // System operators
    FILETIME timeGameStart;        // Game start time
    uint32 timestamp;              // Report timestamp
};
```

#### **Reporting Configuration**
- **GameInfoServers**: List of Zone web server IP addresses
- **GameInfoInterval**: Reporting frequency (default 25 seconds)
- **Service Type**: GAMEINFO_SERVICE_TYPE_GAME (2)
- **Protocol Version**: zGameInfoCurrentProtocolVersion (6)

---

## 🛠️ IMPLEMENTATION CONSIDERATIONS

### **Technical Requirements**

#### **Network Architecture**
- **Dual Port System**: Separate ports for clients (2302) and servers (2303)
- **FedMessaging Protocol**: Reliable message delivery with guaranteed ordering
- **UDP Game Info**: Zone reporting via UDP to web servers
- **TCP Client/Server**: Reliable TCP connections for game traffic

#### **Performance Optimization**
- **Message Queuing**: Efficient message processing and queuing
- **Connection Pooling**: Reuse connections for better performance
- **Memory Management**: Efficient allocation and cleanup of resources
- **Thread Safety**: Thread-safe operations for concurrent access

#### **Scalability Considerations**
- **Server Load Balancing**: Distribute load across multiple servers
- **Mission Distribution**: Spread missions across available servers
- **Player Capacity**: Support for large numbers of concurrent players
- **Geographic Distribution**: Support for multiple lobby instances

### **Security Implementation**

#### **Authentication Security**
- **Steam Integration**: Secure Steam authentication validation
- **Ticket Validation**: Proper Steam ticket verification
- **Ban System**: Integration with ban checking services
- **Session Management**: Secure session creation and cleanup

#### **Network Security**
- **Protocol Validation**: Verify message protocol compatibility
- **Connection Validation**: Validate client and server connections
- **Message Integrity**: Ensure message integrity and authenticity
- **Rate Limiting**: Prevent message flooding and abuse

---

## 📊 VALIDATION AND TESTING

### **Functional Testing**

#### **Core Functionality**
- **Client Connection**: Verify client connection and authentication
- **Server Registration**: Test server registration and health monitoring
- **Mission Management**: Validate mission creation and player assignment
- **Message Routing**: Ensure proper message delivery and processing

#### **Performance Testing**
- **Load Testing**: Test with maximum concurrent connections
- **Stress Testing**: Verify system stability under high load
- **Latency Testing**: Measure message delivery times
- **Memory Testing**: Monitor memory usage and leaks

### **Integration Testing**

#### **Steam Integration**
- **Authentication Flow**: Test complete Steam authentication process
- **Ticket Validation**: Verify Steam ticket validation
- **Ban Checking**: Test ban system integration
- **DRM Hash Distribution**: Verify DRM hash file distribution

#### **Zone Integration**
- **Game Info Reporting**: Test Zone web server reporting
- **Protocol Compatibility**: Verify ZGameInfo protocol compliance
- **Reporting Frequency**: Test reporting interval and reliability
- **Web Server Integration**: Validate Zone web server communication

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **FreeAllegiance Repository**: [https://github.com/FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)
- **Key Files**: `src/lobby/lobbyapp.cpp`, `src/lobby/client.cpp`, `src/lobby/server.cpp`
- **Message Definitions**: `src/lobby/messagesall.h`, `src/lobby/messageslc.h`, `src/lobby/messagesls.h`
- **Zone Integration**: `src/lobby/zgameinfo.h`, `src/lobby/zgameinfo.cpp`

### **Community Resources**
- **FreeAllegiance Wiki**: [https://www.freeallegiance.org/FAW/](https://www.freeallegiance.org/FAW/)
- **Developer Forums**: Technical discussion and collaboration
- **Steam Integration**: Steam API documentation and examples
- **Zone Protocol**: Microsoft Zone platform documentation

### **Technical Documentation**
- **FedMessaging Protocol**: Inter-system communication protocol
- **Steam API**: Steam Game Server API documentation
- **ZGameInfo Protocol**: Zone game information reporting protocol
- **Windows Registry**: Configuration and settings management

---

## ✅ CONCLUSION

The lobby system in Allegiance represents a sophisticated multiplayer infrastructure that successfully bridges game clients and servers while providing comprehensive matchmaking, authentication, and management capabilities.


**Key Success Criteria:**
- ✅ Robust client and server connection management
- ✅ Comprehensive mission and player tracking systems
- ✅ Secure authentication and authorization mechanisms
- ✅ Efficient message routing and protocol handling
- ✅ Performance monitoring and health management
- ✅ Zone integration for public server discovery
- ✅ Scalable architecture supporting large player counts
- ✅ Modern authentication integration (Steam, OAuth, etc.)

---

*This document serves as the definitive technical specification for lobby systems in FreeAllegiance, based on comprehensive analysis of the original FreeAllegiance codebase and community resources.*

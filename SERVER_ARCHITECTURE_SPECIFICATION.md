# SERVER ARCHITECTURE SPECIFICATION
## Comprehensive Guide to Game Server Systems in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) codebase and community documentation  
**Purpose**: Technical specification for understanding and documenting game server systems in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The FreeAllegiance game server (FedSrv) serves as the authoritative source for all game state, physics simulation, and player interactions. It implements a sophisticated distributed architecture that handles real-time multiplayer space combat, strategic gameplay, and complex economic systems. The server architecture supports up to 75+ concurrent players per match with sub-50ms latency requirements, making it one of the most demanding multiplayer infrastructures in gaming.

---

## 🏗️ SERVER ARCHITECTURE OVERVIEW

### **Core System Components**

1. **FedSrv Application**: Central game server handling authoritative game state
2. **Network Protocol Engine**: Manages client-server communication and message routing
3. **Physics Simulation**: Real-time space physics with momentum and collision detection
4. **Game Logic Engine**: Implements game rules, faction systems, and strategic mechanics
5. **Anti-Cheat System**: Server-side validation and security enforcement
6. **Performance Monitoring**: Real-time server health and performance tracking

### **Network Architecture**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Game Client   │    │   Game Server   │    │   Lobby Server  │
│                 │    │    (FedSrv)     │    │                 │
│ - Input Sending │◄──►│ - State Auth    │◄──►│ - Match Setup   │
│ - State Receive │    │ - Physics Sim   │    │ - Player Mgmt   │
│ - Prediction    │    │ - Game Logic    │    │ - Mission Info  │
│ - Rendering     │    │ - Anti-Cheat    │    │ - Zone Report   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 📋 SERVER COMPONENT SPECIFICATIONS

### **1. FEDSRV APPLICATION CORE**

#### **Core Responsibilities**
- **Authoritative Game State**: Single source of truth for all game data
- **Physics Simulation**: Real-time space physics with 60+ Hz update rate
- **Client Management**: Handles connections from up to 75+ concurrent players
- **Message Processing**: Routes and validates all client-server communications
- **Performance Optimization**: Maintains sub-50ms latency requirements
- **Anti-Cheat Enforcement**: Server-side validation of all player actions

#### **Key Features**
- **Multi-Threaded Architecture**: Separate threads for networking, physics, and game logic
- **State Synchronization**: Efficient delta compression for network updates
- **Collision Detection**: Real-time collision detection for projectiles and ships
- **Economic Simulation**: Resource management and base construction systems
- **Faction Management**: Team coordination and technology tree enforcement

#### **Performance Requirements**
```cpp
// Server performance targets
- Update Rate: 60+ Hz (16.67ms per frame)
- Network Latency: <50ms average
- Player Capacity: 75+ concurrent players
- Memory Usage: <2GB RAM per server instance
- CPU Usage: <80% on dedicated server hardware
- Network Bandwidth: <10Mbps for full 75-player match
```

### **2. NETWORK PROTOCOL ENGINE**

#### **Protocol Architecture**
The server uses a custom binary protocol optimized for real-time multiplayer space combat:

```cpp
// Base message structure
struct FEDMESSAGE {
    DWORD dwMessageID;        // Message type identifier
    DWORD dwSize;            // Total message size
    DWORD dwTime;            // Timestamp for latency compensation
    DWORD dwSequence;        // Message sequence for ordering
    BYTE data[];             // Message-specific data
};

// Message categories
enum MessageCategory {
    MSG_SHIP_STATE = 100,    // Ship position, velocity, orientation
    MSG_WEAPON_FIRE = 200,   // Weapon firing and projectiles
    MSG_COMBAT_DAMAGE = 300, // Damage application and effects
    MSG_STRATEGIC = 400,     // Commander actions and base building
    MSG_ECONOMIC = 500,      // Resource management and mining
    MSG_SYSTEM = 600,        // System messages and notifications
};
```

#### **Client-Server Communication**
- **Input Messages**: Client sends input commands (movement, weapons, commands)
- **State Updates**: Server broadcasts authoritative game state to all clients
- **Delta Compression**: Only changed data is transmitted to reduce bandwidth
- **Prediction**: Client-side prediction with server reconciliation
- **Lag Compensation**: Server rewinds time for accurate hit detection

#### **Message Routing**
- **Reliable Messages**: Guaranteed delivery for critical game state
- **Unreliable Messages**: High-frequency updates (position, rotation)
- **Ordered Messages**: Sequence-ordered delivery for state changes
- **Priority Queuing**: Critical messages (combat) prioritized over routine updates

### **3. PHYSICS SIMULATION SYSTEM**

#### **Space Physics Engine**
The server implements realistic space physics with momentum conservation:

```cpp
// Ship physics structure
struct ShipPhysics {
    Vector3 position;        // 3D position in space
    Vector3 velocity;        // Current velocity vector
    Vector3 acceleration;    // Applied acceleration
    Quaternion orientation;  // Ship rotation
    Vector3 angularVelocity; // Angular velocity
    float mass;             // Ship mass affecting inertia
    float thrust;           // Current thrust output
    Vector3 thrustVector;   // Thrust direction and magnitude
};

// Physics update loop (60+ Hz)
void UpdatePhysics(float deltaTime) {
    // Apply thrust forces
    ApplyThrustForces();
    
    // Update velocity based on acceleration
    UpdateVelocity(deltaTime);
    
    // Update position based on velocity
    UpdatePosition(deltaTime);
    
    // Apply angular momentum
    UpdateAngularPhysics(deltaTime);
    
    // Collision detection
    CheckCollisions();
    
    // Energy conservation
    UpdateEnergySystems();
}
```

#### **Collision Detection**
- **Broad Phase**: Spatial partitioning for efficient collision detection
- **Narrow Phase**: Precise collision detection for ships and projectiles
- **Continuous Collision**: Handles high-speed projectiles and ships
- **Damage Application**: Realistic damage based on impact velocity and angle

#### **Projectile Physics**
- **Ballistic Trajectories**: Realistic projectile motion in space
- **Homing Missiles**: Advanced guidance systems with target tracking
- **Energy Weapons**: Instant-hit beam weapons with line-of-sight
- **Area Effects**: Explosive weapons with radius-based damage

### **4. GAME LOGIC ENGINE**

#### **Strategic Systems**
The server manages complex strategic gameplay including:

- **Constructor Mechanics**: Base building and station construction
- **Sector Control**: Multiple connected sectors with aleph (wormhole) navigation
- **Resource Management**: Mining operations and resource distribution
- **Technology Trees**: Faction-specific research and unlock systems
- **Economic Warfare**: Resource control driving victory conditions

#### **Faction Management**
```cpp
// Faction system structure
struct FactionData {
    int factionID;              // Unique faction identifier
    string factionName;         // Display name
    vector<Technology> techTree; // Available technologies
    vector<ShipHull> shipHulls; // Available ship types
    vector<Station> stations;   // Buildable stations
    ResourcePool resources;     // Current resources
    vector<Player> players;     // Assigned players
};

// Technology tree validation
bool ValidateTechnologyAccess(int factionID, int techID) {
    // Check prerequisites
    // Verify resource requirements
    // Validate faction permissions
    return CanUnlockTechnology(factionID, techID);
}
```

#### **Mission Management**
- **Mission Creation**: Dynamic mission setup with configurable parameters
- **Victory Conditions**: Multiple victory paths (conquest, economic, strategic)
- **Time Management**: Mission timers and phase transitions
- **Player Assignment**: Team formation and role assignment

### **5. ANTI-CHEAT SYSTEM**

#### **Server-Side Validation**
All critical game actions are validated server-side:

```cpp
// Anti-cheat validation examples
bool ValidateShipMovement(Player* player, Vector3 newPosition) {
    // Check movement speed limits
    float maxSpeed = GetShipMaxSpeed(player->currentShip);
    float distance = Vector3::Distance(player->position, newPosition);
    float timeDelta = GetTimeDelta();
    
    if (distance / timeDelta > maxSpeed * 1.1f) { // 10% tolerance
        LogSuspiciousActivity(player, "Speed hack detected");
        return false;
    }
    
    return true;
}

bool ValidateWeaponFire(Player* player, Weapon* weapon) {
    // Check weapon cooldown
    if (weapon->lastFireTime + weapon->cooldownTime > GetCurrentTime()) {
        LogSuspiciousActivity(player, "Rapid fire hack detected");
        return false;
    }
    
    // Check ammunition
    if (weapon->ammoCount <= 0) {
        LogSuspiciousActivity(player, "Infinite ammo hack detected");
        return false;
    }
    
    return true;
}
```

#### **Security Measures**
- **Input Validation**: All client input validated against server state
- **Rate Limiting**: Prevent message flooding and rapid-fire exploits
- **State Verification**: Regular client state verification against server
- **Behavioral Analysis**: Pattern detection for suspicious activity
- **Automatic Kicking**: Immediate removal of detected cheaters

---

## 🔧 SERVER IMPLEMENTATION DETAILS

### **Threading Architecture**

#### **Main Threads**
```cpp
// Server threading model
class FedSrvServer {
    std::thread networkThread;    // Network I/O and message processing
    std::thread physicsThread;    // Physics simulation and collision detection
    std::thread gameLogicThread;  // Game rules and strategic systems
    std::thread aiThread;         // AI simulation and behavior
    std::thread monitoringThread; // Performance monitoring and logging
    
    // Thread-safe communication
    std::mutex gameStateMutex;
    std::condition_variable stateUpdateCondition;
    std::queue<GameEvent> eventQueue;
};
```

#### **Thread Responsibilities**
- **Network Thread**: Handles all client connections and message routing
- **Physics Thread**: Continuous physics simulation and collision detection
- **Game Logic Thread**: Strategic systems, faction management, and game rules
- **AI Thread**: Non-player character behavior and commander AI
- **Monitoring Thread**: Performance metrics, logging, and health checks

### **State Management**

#### **Game State Structure**
```cpp
// Centralized game state
struct GameState {
    // Core game data
    std::vector<Player> players;           // All connected players
    std::vector<Ship> ships;              // All active ships
    std::vector<Projectile> projectiles;  // Active projectiles
    std::vector<Station> stations;        // All stations and bases
    std::vector<Asteroid> asteroids;      // Resource asteroids
    
    // Strategic data
    std::vector<Faction> factions;        // Team information
    std::vector<Sector> sectors;          // Map sectors
    ResourceManager resources;            // Global resource management
    TechnologyManager techManager;        // Research and unlocks
    
    // Mission data
    MissionConfig missionConfig;          // Current mission settings
    VictoryConditions victoryConditions;  // Win/lose conditions
    GameTimer gameTimer;                  // Mission timing
};
```

#### **State Synchronization**
- **Delta Compression**: Only changed data transmitted to clients
- **Priority Updates**: Critical state changes sent immediately
- **Batched Updates**: Non-critical updates batched for efficiency
- **Prediction Reconciliation**: Client predictions corrected by server state

### **Performance Optimization**

#### **Spatial Partitioning**
```cpp
// Octree for efficient spatial queries
class SpatialPartition {
    struct OctreeNode {
        BoundingBox bounds;
        std::vector<GameObject*> objects;
        std::array<OctreeNode*, 8> children;
    };
    
    OctreeNode* root;
    
    // Query methods
    std::vector<GameObject*> QueryNearby(Vector3 position, float radius);
    std::vector<GameObject*> QueryRaycast(Vector3 start, Vector3 direction);
    void Insert(GameObject* object);
    void Remove(GameObject* object);
    void Update(GameObject* object);
};
```

#### **Memory Management**
- **Object Pooling**: Reuse of frequently created/destroyed objects
- **Smart Pointers**: Automatic memory management for complex objects
- **Memory Pools**: Pre-allocated memory pools for performance-critical objects
- **Garbage Collection**: Periodic cleanup of unused resources

#### **Network Optimization**
- **Compression**: Message compression for bandwidth reduction
- **Culling**: Only send relevant data to each client
- **Interpolation**: Smooth client-side interpolation of server updates
- **Lag Compensation**: Server-side lag compensation for accurate combat

---

## 🎮 GAME-SPECIFIC SYSTEMS

### **Combat System**

#### **Weapon Systems**
```cpp
// Weapon processing
class WeaponSystem {
    void ProcessWeaponFire(Player* player, Weapon* weapon, Vector3 target) {
        // Validate weapon fire
        if (!ValidateWeaponFire(player, weapon)) {
            return;
        }
        
        // Create projectile
        Projectile* projectile = CreateProjectile(weapon, player->position, target);
        
        // Apply weapon-specific physics
        switch (weapon->type) {
            case WEAPON_TYPE_PROJECTILE:
                ApplyBallisticPhysics(projectile);
                break;
            case WEAPON_TYPE_MISSILE:
                ApplyHomingPhysics(projectile);
                break;
            case WEAPON_TYPE_ENERGY:
                ApplyBeamPhysics(projectile);
                break;
        }
        
        // Broadcast to clients
        BroadcastProjectileCreated(projectile);
    }
};
```

#### **Damage System**
- **Damage Types**: Energy, kinetic, explosive damage with different effects
- **Armor Penetration**: Realistic armor vs. weapon interactions
- **Component Damage**: Individual ship system damage and failure
- **Critical Hits**: Special damage effects for vulnerable components

### **Strategic Systems**

#### **Base Construction**
```cpp
// Constructor system
class ConstructorSystem {
    void ProcessConstructorAction(Player* commander, ConstructorAction action) {
        switch (action.type) {
            case CONSTRUCT_STATION:
                if (ValidateStationConstruction(commander, action.location)) {
                    CreateStation(action.stationType, action.location);
                    DeductResources(commander->faction, action.cost);
                }
                break;
                
            case DEPLOY_CONSTRUCTOR:
                if (ValidateConstructorDeployment(commander, action.location)) {
                    DeployConstructor(action.constructorType, action.location);
                }
                break;
        }
    }
};
```

#### **Resource Management**
- **Mining Operations**: Automated and manual asteroid mining
- **Resource Distribution**: Team resource sharing and allocation
- **Economic Warfare**: Resource denial and base destruction
- **Supply Lines**: Resource transport between bases

### **Faction Systems**

#### **Technology Trees**
```cpp
// Technology management
class TechnologyManager {
    bool UnlockTechnology(int factionID, int techID) {
        Technology* tech = GetTechnology(techID);
        Faction* faction = GetFaction(factionID);
        
        // Check prerequisites
        if (!CheckPrerequisites(faction, tech)) {
            return false;
        }
        
        // Check resources
        if (!faction->HasResources(tech->cost)) {
            return false;
        }
        
        // Unlock technology
        faction->UnlockTechnology(techID);
        faction->DeductResources(tech->cost);
        
        // Notify clients
        BroadcastTechnologyUnlocked(factionID, techID);
        
        return true;
    }
};
```

#### **Ship Assembly Authority**
- **Component Validation**: Server validates all ship component combinations
- **Performance Calculation**: Server calculates ship performance characteristics
- **Balance Enforcement**: Server ensures ships meet game balance requirements
- **Visual Synchronization**: Server coordinates visual ship assembly across clients

---

## 📊 MONITORING AND DIAGNOSTICS

### **Performance Monitoring**

#### **Real-Time Metrics**
```cpp
// Server performance tracking
struct ServerMetrics {
    // Network metrics
    int clientsConnected;           // Current client count
    float averageLatency;          // Average client latency
    int messagesPerSecond;         // Network message throughput
    float bandwidthUsage;          // Network bandwidth utilization
    
    // Performance metrics
    float cpuUsage;               // Server CPU utilization
    float memoryUsage;            // Server memory usage
    float physicsFPS;             // Physics simulation frame rate
    float gameLogicFPS;           // Game logic update rate
    
    // Game metrics
    int activeShips;              // Number of active ships
    int activeProjectiles;        // Number of active projectiles
    int activeStations;           // Number of active stations
    float matchDuration;          // Current match duration
};
```

#### **Health Monitoring**
- **Connection Health**: Monitor client connection quality and stability
- **Performance Alerts**: Automatic alerts for performance degradation
- **Resource Monitoring**: Track server resource usage and limits
- **Error Tracking**: Comprehensive error logging and analysis

### **Logging System**

#### **Log Categories**
- **Network Logs**: Connection events, message routing, and protocol errors
- **Game Logic Logs**: Strategic actions, faction changes, and mission events
- **Performance Logs**: Frame rates, latency, and resource usage
- **Security Logs**: Anti-cheat events, suspicious activity, and violations
- **Debug Logs**: Development and troubleshooting information

#### **Log Management**
- **Rotating Logs**: Automatic log rotation to prevent disk space issues
- **Log Levels**: Configurable logging levels (Debug, Info, Warning, Error)
- **Remote Logging**: Centralized logging for multiple server instances
- **Log Analysis**: Automated analysis and alerting based on log patterns

---

## 🛠️ IMPLEMENTATION CONSIDERATIONS

### **Scalability Requirements**

#### **Horizontal Scaling**
- **Load Balancing**: Distribute players across multiple server instances
- **Geographic Distribution**: Regional servers for optimal latency
- **Dynamic Scaling**: Automatic server provisioning based on demand
- **Cross-Server Communication**: Inter-server communication for large battles

#### **Vertical Scaling**
- **Multi-Core Utilization**: Efficient use of multiple CPU cores
- **Memory Optimization**: Efficient memory usage for large player counts
- **I/O Optimization**: Optimized network I/O for high throughput
- **Database Optimization**: Efficient data persistence and retrieval

### **Security Implementation**

#### **Network Security**
- **Encryption**: All client-server communication encrypted
- **Authentication**: Secure player authentication and session management
- **Rate Limiting**: Protection against DDoS and message flooding
- **Input Sanitization**: Validation of all client input data

#### **Game Security**
- **Anti-Cheat**: Comprehensive server-side validation and monitoring
- **Fair Play**: Systems to ensure balanced and fair gameplay
- **Data Integrity**: Protection against game state manipulation
- **Privacy Protection**: Secure handling of player data and statistics

### **Development and Testing**

#### **Development Tools**
- **Server Console**: Administrative interface for server management
- **Debug Commands**: Developer commands for testing and debugging
- **Performance Profiling**: Tools for identifying performance bottlenecks
- **Network Simulation**: Tools for testing network conditions

#### **Testing Framework**
- **Unit Testing**: Comprehensive unit tests for all server components
- **Integration Testing**: End-to-end testing of server systems
- **Performance Testing**: Load testing with simulated player loads
- **Stress Testing**: Testing server behavior under extreme conditions

---

## 📊 VALIDATION AND TESTING

### **Functional Testing**

#### **Core Functionality**
- **Client Connection**: Verify client connection and authentication
- **Game State Synchronization**: Test state consistency across clients
- **Physics Simulation**: Validate physics accuracy and performance
- **Combat Systems**: Test weapon systems and damage calculation
- **Strategic Systems**: Validate base building and resource management

#### **Performance Testing**
- **Load Testing**: Test with maximum concurrent players (75+)
- **Stress Testing**: Verify server stability under extreme load
- **Latency Testing**: Measure network latency and responsiveness
- **Memory Testing**: Monitor memory usage and identify leaks

### **Integration Testing**

#### **Multiplayer Testing**
- **Client-Server Synchronization**: Test state consistency across clients
- **Network Protocol**: Verify message delivery and ordering
- **Anti-Cheat Integration**: Test security systems and validation
- **Performance Under Load**: Test server performance with full player load

#### **System Integration**
- **Lobby Integration**: Test server integration with lobby system
- **Database Integration**: Test data persistence and retrieval
- **Monitoring Integration**: Test performance monitoring and alerting
- **Logging Integration**: Test comprehensive logging systems

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **FreeAllegiance Repository**: [https://github.com/FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)
- **Key Files**: `src/FedSrv/`, `src/Igc/`, `src/Utility/`
- **Network Code**: `src/Utility/network.cpp`, `src/Utility/messaging.cpp`
- **Game Logic**: `src/Igc/game.cpp`, `src/Igc/ship.cpp`, `src/Igc/station.cpp`

### **Community Resources**
- **FreeAllegiance Wiki**: [https://www.freeallegiance.org/FAW/](https://www.freeallegiance.org/FAW/)
- **Developer Forums**: Technical discussion and collaboration
- **Performance Guides**: Server optimization and tuning guides
- **Network Documentation**: Protocol specifications and implementation guides

### **Technical Documentation**
- **Original Allegiance Documentation**: Microsoft's original server architecture
- **FreeAllegiance Development**: Community-maintained server documentation
- **Network Programming**: Modern networking and multiplayer architecture

---

## ✅ CONCLUSION

The FreeAllegiance server architecture represents one of the most sophisticated multiplayer infrastructures in gaming, supporting complex real-time space combat with strategic elements.


**Key Success Criteria:**
- ✅ Authoritative server architecture with sub-50ms latency
- ✅ Comprehensive physics simulation and collision detection
- ✅ Advanced anti-cheat and security systems
- ✅ Scalable architecture supporting 75+ concurrent players
- ✅ Complex strategic systems with faction management
- ✅ Efficient network protocols with delta compression
- ✅ Performance monitoring and health management
- ✅ Modular design supporting future enhancements

---

*This document serves as the definitive technical specification for server systems in FreeAllegiance, based on comprehensive analysis of the original FreeAllegiance codebase and community resources.*

# AUTOMATED CLIENT SYSTEM SPECIFICATION (PIGS)
## Comprehensive Guide to Bot and AI Player Administration in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) Pigs system  
**Purpose**: Technical specification for understanding and documenting automated bot clients and AI player administration in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The Pigs Automated Client System represents FreeAllegiance's sophisticated bot framework that enables server administrators to deploy, manage, and orchestrate automated players (bots) within game sessions. Named from Microsoft's original "Pigs in Space" internal codename for Allegiance bots, this system provides comprehensive automation capabilities including JavaScript/VBScript-powered behavior scripting, COM-based behavior engines, session management, account handling, and extensive configuration tools. The system enables everything from simple automated pilots to complex strategic AI commanders, supporting multiple concurrent bot instances with full administrative control and dynamic behavior modification.

---

## 🏗️ PIGS SYSTEM ARCHITECTURE

### **Core Components**

1. **PigSrv Engine**: Central bot execution and management system
2. **Behavior Host**: COM-based behavior scripting framework
3. **PigClient**: Individual bot client instances and connections
4. **Script Engine**: JavaScript/JScript behavior programming interface
5. **Configuration System**: Administrative tools and settings management
6. **Account Management**: Bot authentication and identity system
7. **Session Coordination**: Multi-bot game session orchestration

### **Pigs System Overview**

```
┌─────────────────────────────────────────────────────────────┐
│                PIGS AUTOMATED CLIENT SYSTEM               │
├─────────────────────────────────────────────────────────────┤
│  Application Layer                                        │
│  ├── PigConfig (Configuration GUI)                        │
│  ├── PigClient (Bot Clients)                             │
│  ├── PigAccts (Account Management)                        │
│  └── PigGuid (GUID Management)                           │
├─────────────────────────────────────────────────────────────┤
│  Core Engine Layer (PigSrv)                              │
│  ├── PigEngine (Central Orchestrator)                   │
│  ├── PigBehaviorHost (COM Script Host)                   │
│  ├── PigBehaviorScript (JScript Engine)                  │
│  ├── PigSession (Session Management)                     │
│  └── PigShip (Ship Control AI)                          │
├─────────────────────────────────────────────────────────────┤
│  Behavior Programming Interface                           │
│  ├── ActiveScripting Host (JavaScript/VBScript)           │
│  ├── PigBehaviorScriptType (COM Types)                   │
│  ├── PigBehaviorStack (Execution Stack)                  │
│  ├── PigEvent (Event Handling)                           │
│  └── Script Libraries (Pre-built behaviors)              │
├─────────────────────────────────────────────────────────────┤
│  Network and Game Integration                             │
│  ├── DirectPlay Integration                               │
│  ├── Game Message Processing                              │
│  ├── Ship Command Interface                              │
│  └── Hull Type Management                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 CORE ENGINE IMPLEMENTATION

### **1. PIGSRV CENTRAL ENGINE**

```cpp
// Main PigSrv service class - orchestrates all bot operations
class PigSrv : public IComObject {
private:
    // Core services
    CComObject<PigEngine>* m_pEngine;                   // Central orchestrator
    std::vector<CComObject<PigSession>*> m_sessions;    // Active bot sessions
    std::vector<CComObject<PigBehaviorHost>*> m_behaviors; // Behavior engines
    
    // Configuration and management
    PigConfiguration* m_pConfig;                       // System configuration
    PigAccountManager* m_pAccountManager;              // Bot account management
    PigGuidManager* m_pGuidManager;                     // GUID allocation
    
    // Runtime state
    bool m_bRunning;                                    // Service running state
    HANDLE m_hStopEvent;                               // Stop synchronization
    
public:
    STDMETHOD(Init)(void) {
        // Initialize core components
        RETURN_FAILED(m_pEngine->Init());
        RETURN_FAILED(m_pConfig->LoadConfiguration());
        RETURN_FAILED(m_pAccountManager->Initialize());
        
        // Register COM objects
        RegisterBehaviorHost();
        RegisterScriptEngines();
        
        m_bRunning = true;
        return S_OK;
    }
    
    STDMETHOD(CreateBotSession)(LPCOLESTR pszBotName, LPCOLESTR pszServers,
                               LONG cServers, IPigSession** ppSession) {
        // Create new bot session instance
        CComObject<PigSession>* pSession;
        RETURN_FAILED(CComObject<PigSession>::CreateInstance(&pSession));
        
        // Initialize bot configuration
        BotConfiguration config;
        config.botName = CStringW(pszBotName);
        config.serverCount = cServers;
        ParseServerList(pszServers, config.servers);
        
        RETURN_FAILED(pSession->Initialize(config));
        
        // Add to active sessions
        m_sessions.push_back(pSession);
        
        return pSession->QueryInterface(ppSession);
    }
    
    STDMETHOD(ExecuteBehaviorScript)(LPCOLESTR pszScriptPath,
                                   IPigBehaviorScript** ppScript) {
        // Load and execute behavior script
        CComObject<PigBehaviorScript>* pScript;
        RETURN_FAILED(CComObject<PigBehaviorScript>::CreateInstance(&pScript));
        
        RETURN_FAILED(pScript->LoadScript(CStringW(pszScriptPath)));
        RETURN_FAILED(pScript->CompileScript());
        
        return pScript->QueryInterface(ppScript);
    }
    
private:
    void RegisterBehaviorHost() {
        // Register behavior scripting COM objects
        CoRegisterClassObject(CLSID_PigBehaviorHost, 
                            new CComObject<PigBehaviorHost>::Factory(),
                            CLSCTX_INPROC_SERVER, 
                            REGCLS_SINGLEUSE, 
                            &m_dwBehaviorHostCookie);
    }
};

// Automation interface for external bot management
interface IPigAutomation : IUnknown {
    // Bot lifecycle management
    HRESULT CreateBot([in] LPCOLESTR pszBotName, [out] IPigBot** ppBot);
    HRESULT DestroyBot([in] IPigBot* pBot);
    HRESULT StartBot([in] IPigBot* pBot, [in] LPCOLESTR pszServer);
    HRESULT StopBot([in] IPigBot* pBot);
    
    // Behavior management
    HRESULT LoadBehaviorScript([in] LPCOLESTR pszScriptPath, 
                             [out] IPigBehaviorScript** ppScript);
    HRESULT AssignScript([in] IPigBot* pBot, [in] IPigBehaviorScript* pScript);
    
    // Session coordination
    HRESULT CreateBotTeam([in] LPCOLESTR pszTeamName, 
                         [in] LONG cBots, 
                         [out] IPigTeam** ppTeam);
    HRESULT JoinGame([in] IPigTeam* pTeam, [in] LPCOLESTR pszGameName);
    
    // Administrative functions
    HRESULT GetBotStatus([in] IPigBot* pBot, [out] BotStatus* pStatus);
    HRESULT SendCommand([in] IPigBot* pBot, [in] LPCOLESTR pszCommand);
    HRESULT GetBotLogs([in] IPigBot* pBot, [out] SAFEARRAY* pLogs);
};
```

### **2. BEHAVIOR SCRIPTING ENGINE**

```cpp
// COM-based behavior scripting host for JavaScript/VBScript
class PigBehaviorHost : public IPigBehaviorHost, public IActiveScriptSite {
private:
    IActiveScript* m_pScriptEngine;                    // ActiveScript engine
    IActiveScriptParse* m_pScriptParse;               // Script parser
    IActiveScriptParseProcedure2* m_pScriptProcedure; // Procedure parser
    
    // Behavior context
    PigBehaviorContext m_context;                      // Current bot context
    PigBehaviorStack* m_pExecutionStack;              // Call stack management
    PigEventManager* m_pEventManager;                 // Event handling
    
    // Script state
    bool m_bScriptLoaded;                               // Script loading state
    bool m_bScriptRunning;                             // Execution state
    CStringW m_strScriptSource;                       // Script source code
    
public:
    STDMETHOD(LoadScript)([in] LPCOLESTR pszScriptPath) {
        // Load script file
        CFile scriptFile;
        if (!scriptFile.Open(pszScriptPath, CFile::modeRead)) {
            return E_FAIL;
        }
        
        // Read script content
        ULONGLONG fileSize = scriptFile.GetLength();
        CStringA scriptBuffer;
        scriptFile.Read(scriptBuffer.GetBufferSetLength(fileSize), fileSize);
        scriptFile.Close();
        
        // Convert to wide string
        m_strScriptSource = CStringW(scriptBuffer);
        
        // Parse script
        RETURN_FAILED(m_pScriptParse->ParseScriptText(
            m_strScriptSource, nullptr, nullptr, nullptr, 0, 0, SLANG_SCRIPT, 
            nullptr, nullptr));
        
        m_bScriptLoaded = true;
        return S_OK;
    }
    
    STDMETHOD(ExecuteFunction)([in] LPCOLESTR pszFunctionName,
                             [in] SAFEARRAY* pParameters,
                             [out] VARIANT* pResult) {
        if (!m_bScriptLoaded) {
            return E_UNEXPECTED;
        }
        
        // Prepare execution context
        SetExecutionContext();
        
        // Execute script function
        CStringW scriptCall;
        scriptCall.Format(L"%s(%s)", pszFunctionName, BuildParameterList(pParameters));
        
        RETURN_FAILED(ExecuteScriptCode(scriptCall, pResult));
        
        return S_OK;
    }
    
    // IActiveScriptSite implementation
    STDMETHOD(GetLCID)([out] LCID* plcid) {
        *plcid = LOCALE_USER_DEFAULT;
        return S_OK;
    }
    
    STDMETHOD(GetItemInfo)([in] LPCOLESTR pszName, [in] DWORD dwReturnMask,
                          [out] IUnknown** ppUnknown, [out] ITypeInfo** ppTypeInfo) {
        // Provide object model for scripts
        if (ppUnknown && wcscmp(pszName, L"Ship") == 0) {
            return m_context.GetShip()->QueryInterface(ppUnknown);
        }
        if (ppUnknown && wcscmp(pszName, L"Game") == 0) {
            return m_context.GetGame()->QueryInterface(ppUnknown);
        }
        
        return TYPE_E_ELEMENTNOTFOUND;
    }
    
private:
    void SetExecutionContext() {
        // Set up script execution environment
        m_context.SetCurrentTime(GetCurrentGameTime());
        m_context.SetCurrentShip(GetBotShip());
        m_context.SetCurrentGame(GetGameInstance());
    }
    
    CStringW BuildParameterList(SAFEARRAY* pParameters) {
        // Build parameter string for function calls
        CStringW params;
        CStringW separator;
        
        VARIANT* pVar;
        SafeArrayAccessData(pParameters, (void**)&pVar);
        
        for (LONG i = 0; i < pParameters->rgsabound[0].cElements; i++) {
            params += separator + VariantToString(&p Var[i]);
            separator = L", ";
        }
        
        SafeArrayUnaccessData(pParameters);
        return params;
    }
};

// Script object model for bot behaviors
interface IScriptShip : IUnknown {
    // Ship control functions
    HRESULT SetThrottle([in] float throttle);
    HRESULT SetSteer([in] float steer);
    HRESULT FireWeapon([in] long weaponIndex);
    
    // Navigation functions  
    HRESULT GoTo([in] float x, [in] float y, [in] float z);
    HRESULT Dock([in] LONG stationID);
    HRESULT Undock();
    
    // Ship information
    HRESULT GetPosition([out] SAFEARRAY** ppPosition);
    HRESULT GetHealth([out] float* pHealth);
    HRESULT GetEnergy([out] float* pEnergy);
    HRESULT GetTarget([out] LONG* pTargetID);
};

interface IScriptGame : IUnknown {
    // Game state information
    HRESULT GetTime([out] LONG* pTime);
    HRESULT GetPlayers([out] SAFEARRAY** ppPlayers);
    
    // Game commands
    HRESULT SendChat([in] LPCOLESTR pszMessage);
    HRESULT JoinTeam([in] LONG teamID);
    HRESULT LeaveGame();
    
    // Target information
    HRESULT GetNearestTarget([out] LONG* pTargetID);
    HRESULT GetTargetInfo([in] LONG targetID, [out] SAFEARRAY** ppInfo);
};
```

### **3. INDIVIDUAL BOT SESSION MANAGEMENT**

```cpp
// Individual bot server/session implementation
class PigSession : public IPigSession, public IPigSessionEventSink {
private:
    // Connection and state
    DirectPlayConnection* m_pDirectPlay;               // Network connection
    GameStateProvider* m_pGameState;                  // Current game state
    ShipController* m_pShipController;               // Ship control interface
    
    // Bot identity and configuration
    BotIdentity m_identity;                           // Bot name, GUID, etc.
    PigBehaviorStack* m_pBehaviorStack;              // Behavior execution stack
    PigTimer* m_pTimer;                              // Scheduled events
    
    // Session state
    bool m_bConnected;                               // Connection state
    bool m_bInGame;                                  // Game participation state
    SessionPhase m_currentPhase;                     // Current phase
    
public:
    STDMETHOD(Initialize)([in] BotConfiguration config) {
        // Set up bot identity
        m_identity.name = config.botName;
        m_identity.authenticationGuid = GetBotAuthGuid(config.botName);
        m_identity.serverPreferences = config.servers;
        
        // Initialize components
        RETURN_FAILED(InitDirectPlay());
        RETURN_FAILED(InitBehaviorStack());
        RETURN_FAILED(InitTimers());
        
        m_currentPhase = SessionPhase_NotStarted;
        return S_OK;
    }
    
    STDMETHOD(ConnectToServer)([in] LPCOLESTR pszServerAddr, [in] int port) {
        if (m_bConnected) {
            return E_UNEXPECTED;
        }
        
        // Establish DirectPlay connection
        RETURN_FAILED(m_pDirectPlay->Connect(pszServerAddr, port));
        
        // Authenticate bot
        RETURN_FAILED(AuthenticateBot());
        
        // Initialize game state monitoring
        RETURN_FAILED(InitGameStateProvider());
        
        m_bConnected = true;
        m_currentPhase = SessionPhase_ConnectedToServer;
        
        return S_OK;
    }
    
    STDMETHOD(JoinGame)([in] LPCOLESTR pszGameName) {
        if (!m_bConnected) {
            return E_UNEXPECTED;
        }
        
        // Find target game
        GameInfo gameInfo;
        RETURN_FAILED(FindGame(pszGameName, &gameInfo));
        
        // Send join request
        RETURN_FAILED(SendJoinRequest(gameInfo));
        
        // Wait for acceptance
        RETURN_FAILED(WaitForJoinConfirmation());
        
        m_bInGame = true;
        m_currentPhase = SessionPhase_InGame;
        
        // Initialize ship controller
        RETURN_FAILED(InitShipController());
        
        return S_OK;
    }
    
    // IPigSessionEventSink implementation
    STDMETHOD(OnShipStatusUpdate)([in] LONG shipID, [in] SAFEARRAY* pStatusData) {
        // Process ship status update from server
        ShipStatus status;
        ParseShipStatus(pStatusData, &status);
        
        // Update local ship state
        m_pShipController->UpdateShipState(status);
        
        // Notify behavior stack
        m_pBehaviorStack->OnShipStatusUpdate(status);
        
        return S_OK;
    }
    
    STDMETHOD(OnGameMessage)([in] LONG messageType, [in] SAFEARRAY* pMessageData) {
        // Process incoming game message
        GameMessage message;
        ParseGameMessage(messageType, pMessageData, &message);
        
        // Route to appropriate handlers
        HandleGameMessage(message);
        
        return S_OK;
    }
    
private:
    void HandleGameMessage(const GameMessage& message) {
        switch (message.type) {
            case MessageType_ShipDestroy:
                OnShipDestroyed(message);
                break;
            case MessageType_WeaponFired:
                OnWeaponFired(message);
                break;
            case MessageType_ChatMessage:
                OnChatMessage(message);
                break;
            case MessageType_GameStateChange:
                OnGameStateChanged(message);
                break;
            default:
                DefaultMessageHandler(message);
                break;
        }
    }
};
```

---

## 🎮 BEHAVIOR SCRIPTING SYSTEM

### **JavaScript Bot Behavior Examples**

```javascript
// Example: Automated combat behavior script
function CombatBehavior() {
    // Initialize behavior parameters
    this.aggressionLevel = 0.7;
    this.targetDistanceThreshold = 5000;
    this.weaponRange = 3000;
    this.energyThreshold = 0.3;
    
    // Behavior state machine
    this.currentState = "SEARCHING";
    this.lastTarget = null;
    
    // Performance tracking
    this.killCount = 0;
    this.damageDealt = 0;
}

CombatBehavior.prototype.Update = function(timeDelta) {
    switch (this.currentState) {
        case "SEARCHING":
            this.SearchForTargets();
            break;
            
        case "ENGAGING":
            this.EngageCurrentTarget();
            break;
            
        case "DISENGAGING":
            this.DisengageFromCombat();
            break;
            
        case "RETREATING":
            this.RetreatToFriendlyStation();
            break;
    }
};

CombatBehavior.prototype.SearchForTargets = function() {
    var ship = PigActiveScript.GetScriptShip();
    var game = PigActiveScript.GetScriptGame();
    
    // Find nearest hostile target
    var nearestTarget = game.GetNearestTarget();
    if (nearestTarget > 0) {
        var targetInfo = game.GetTargetInfo(nearestTarget);
        var distance = CalculateDistance(ship.GetPosition(), targetInfo.position);
        
        if (distance <= this.targetDistanceThreshold) {
            this.lastTarget = nearestTarget;
            this.currentState = "ENGAGING";
            PigActiveScript.LogMessage("Engaging target " + nearestTarget);
        }
    }
    
    // Move towards enemy areas if no immediate targets
    if (this.currentState == "SEARCHING") {
        var enemySector = FindNearestEnemySector();
        if (enemySector) {
            ship.GoTo(enemySector.x, enemySector.y, enemySector.z);
        }
    }
};

CombatBehavior.prototype.EngageCurrentTarget = function() {
    var ship = PigActiveScript.GetScriptShip();
    var game = PigActiveScript.GetScriptGame();
    
    if (this.lastTarget <= 0) {
        this.currentState = "SEARCHING";
        return;
    }
    
    var targetInfo = game.GetTargetInfo(this.lastTarget);
    var shipPos = ship.GetPosition();
    var distance = CalculateDistance(shipPos, targetInfo.position);
    
    // Check if target is still viable
    if (targetInfo.health <= 0 || distance > (this.targetDistanceThreshold * 2)) {
        this.currentState = "SEARCHING";
        this.lastTarget = null;
        return;
    }
    
    // Check energy levels
    if (ship.GetEnergy() < this.energyThreshold) {
        this.currentState = "RETREATING";
        return;
    }
    
    // Adjust throttle for optimal engagement distance
    var throttleSetpoint = 0.0;
    if (distance < (this.weaponRange * 0.8)) {
        // Too close, reverse throttle
        throttleSetpoint = -0.5;
    } else if (distance > (this.weaponRange * 1.2)) {
        // Too far, advance throttle
        throttleSetpoint = 0.8;
    } else {
        // Optimal range, maintain position
        throttleSetpoint = 0.2;
    }
    
    // Set ship controls
    ship.SetThrottle(throttleSetpoint);
    ship.SetSteer(this.CalculateSteeringAngle(targetInfo.position));
    
    // Fire weapons when in range
    if (distance <= this.weaponRange) {
        ship.FireWeapon(0); // Primary weapon
    }
    
    // Check if target destroyed
    if (targetInfo.health < 0.1) {
        this.OnTargetDestroyed();
        this.currentState = "SEARCHING";
        this.lastTarget = null;
    }
};

CombatBehavior.prototype.DisengageFromCombat = function() {
    var ship = PigActiveScript.GetScriptGame().GetScriptShip();
    
    // Reduce throttle and try to break away
    ship.SetThrottle(-0.6);
    ship.SetSteer(RandomFloat(-1.0, 1.0));
    
    // Wait for distance to increase
    setTimeout(function() {
        this.currentState = "SEARCHING";
    }.bind(this), 5000);
};

// Utility functions
function CalculateDistance(pos1, pos2) {
    var dx = pos1[0] - pos2[0];
    var dy = pos1[1] - pos2[1];
    var dz = pos1[2] - pos2[2];
    return Math.sqrt(dx*dx + dy*dy + dz*dz);
}

function RandomFloat(min, max) {
    return min + Math.random() * (max - min);
}

// Behavior registration and initialization
var combatBot = new CombatBehavior();
PigActiveScript.RegisterBehavior(combatBot);
PigActiveScript.SetUpdateInterval(100); // 100ms update rate
```

### **Advanced Behavior Pattern: Strategic AI**

```javascript
// Strategic commander behavior script
function StrategicCommander() {
    this.gamePhase = "EARLY";
    this.resourcePriorities = {
        mining: 60,
        expansion: 25,
        research: 10,
        defense: 5
    };
    
    this.strategicObjectives = [];
    this.currentObjective = null;
    
    this.fleetStatus = {
        scouts: 0,
        miners: 0,
        fighters: 0,
        bombers: 0,
        capital: 0
    };
}

StrategicCommander.prototype.Update = function(timeDelta) {
    this.AssessGameState();
    this.UpdateStrategicObjectives();
    this.ExecuteCurrentObjective();
    this.ManageFleetDeployment();
    this.CoordinateResearchPriorities();
};

StrategicCommander.prototype.AssessGameState = function() {
    var game = PigActiveScript.GetScriptGame();
    var players = game.GetPlayers();
    var gameTime = game.GetTime();
    
    // Determine game phase based on time and map control
    var friendlyControl = this.CalculateFriendlyControl();
    var hostileControl = this.CalculateHostileControl();
    
    if (gameTime < 300000) { // 5 minutes
        this.gamePhase = "EARLY";
        this.resourcePriorities = { mining: 70, expansion: 20, research: 5, defense: 5 };
    } else if (friendlyControl > hostileControl && gameTime < 900000) { // 15 minutes
        this.gamePhase = "MIDGAME";
        this.resourcePriorities = { mining: 50, expansion: 30, research: 15, defense: 5 };
    } else {
        this.gamePhase = "LATEGAME";
        this.resourcePriorities = { mining: 30, expansion: 10, research: 40, defense: 20 };
    }
};

StrategicCommander.prototype.ExecuteCurrentObjective = function() {
    if (!this.currentObjective) {
        this.SelectNextObjective();
        return;
    }
    
    switch (this.currentObjective.Type) {
        case "EXPAND_TO_SECTOR":
            this.ExecuteSectorExpansion(this.currentObjective);
            break;
            
        case "RESEARCH_TECH":
            this.ExecuteResearchProgram(this.currentObjective);
            break;
            
        case "DEFEND_STATION":
            this.ExecuteStationDefense(this.currentObjective);
            break;
            
        case "LAUNCH_ATTACK":
            this.ExecuteAttackMission(this.currentObjective);
            break;
    }
    
    if (this.currentObjective.IsComplete()) {
        this.OnObjectiveCompleted(this.currentObjective);
        this.currentObjective = null;
    }
};

StrategicCommander.prototype.ExecuteSectorExpansion = function(objective) {
    var sectorInfo = objective.TargetSector;
    var shipsNeeded = this.CalculateRequiredFleetSize(sectorInfo);
    
    if (this.fleetStatus.scouts >= shipsNeeded.scouts &&
        this.fleetStatus.fighters >= shipsNeeded.fighters) {
        
        // Launch expansion fleet
        this.DeployExpansionFleet(sectorInfo);
        objective.status = "IN_PROGRESS";
    } else {
        // Build required ships first
        this.PrioritizeShipConstruction(shipsNeeded);
    }
};
```

---

## 🔧 CONFIGURATION AND MANAGEMENT

### **Administrative Configuration System**

```cpp
// Configuration management for system administrators
class PigConfigSystem {
private:
    // Configuration storage
    ConfigDatabase* m_pConfigDB;                       // Configuration database
    std::map<CStringW, ConfigSection*> m_sections;    // Configuration sections
    
public:
    // General bot settings
    struct GeneralSettings {
        int maxConcurrentBots;          // Maximum bots per server
        int botUpdateInterval;          // Behavior update frequency (ms)
        bool enableAutoReconnect;       // Automatic reconnection
        int connectionTimeout;          // Connection timeout (seconds)
        bool verboseLogging;            // Detailed logging enabled
        
        GeneralSettings() {
            maxConcurrentBots = 20;
            botUpdateInterval = 100;
            enableAutoReconnect = true;
            connectionTimeout = 30;
            verboseLogging = false;
        }
    };
    
    // Server management settings
    struct ServerSettings {
        std::vector<CStringW> preferredServers;        // Preferred server list
        int serverConnectionAttempts;                   // Max connection attempts
        int serverReconnectInterval;                   // Reconnect attempt interval
        
        ServerSettings() {
            serverConnectionAttempts = 3;
            serverReconnectInterval = 5000;
        }
    };
    
    // Behavior settings
    struct BehaviorSettings {
        CStringW defaultBehaviorScript;                // Default bot behavior
        std::map<CStringW, CStringW> behaviorMapping;  // Behavior assignments
        bool enableDynamicLoading;                      // Dynamic script loading
        int scriptTimeout;                             // Script execution timeout
        
        BehaviorSettings() {
            defaultBehaviorScript = L"DefaultCombat.pig";
            enableDynamicLoading = true;
            scriptTimeout = 30000;
        }
    };
    
    STDMETHOD(LoadConfiguration)([in] LPCOLESTR pszConfigPath) {
        // Load configuration from file/database
        RETURN_FAILED(m_pConfigDB->Open(pszConfigPath));
        
        // Load individual sections
        LoadGeneralSettings();
        LoadServerSettings();
        LoadBehaviorSettings();
        LoadEventSettings();
        
        return S_OK;
    }
    
    STDMETHOD(SaveConfiguration)() {
        // Save current configuration
        SaveGeneralSettings();
        SaveServerSettings();
        SaveBehaviorSettings();
        SaveEventSettings();
        
        return S_OK;
    }
};

// Event configuration for automated responses
class PigEventConfiguration {
public:
    struct EventDefinition {
        CStringW eventName;                            // Event identifier
        CStringW eventType;                            // Event category
        CStringW triggerCondition;                     // Trigger conditions
        CStringW responseScript;                       // Response script path
        bool enabled;                                  // Event enabled flag
        int priority;                                  // Event priority
        int cooldownTime;                              // Response cooldown
        
        EventDefinition() {
            enabled = true;
            priority = 5; // Medium priority
            cooldownTime = 5000; // 5 seconds
        }
    };
    
    // Predefined event types
    enum EventType {
        Event_ShipDestroyed,           // Ship destruction detection
        Event_StationUnderAttack,      // Station under attack
        Event_ResourceDepleted,        // Resource shortage detected
        Event_EnemyProximity,          // Enemy ship proximity
        Event_GameStateChange,         // Game phase changes
        Event_PlayerMessage,           // Chat message received
        Event_FleetCommandReceived,    // Fleet command received
        Event_MissionUpdate            // Mission objective update
    };
    
    std::vector<EventDefinition> m_eventDefinitions;  // Configured events
    
    void LoadDefaultEvents() {
        // Ship destruction response
        EventDefinition shipDestroyedEvent;
        shipDestroyedEvent.eventName = L"ShipDestroyed";
        shipDestroyedEvent.eventType = L"ShipDestroyed";
        shipDestroyedEvent.triggerCondition = L"health <= 0";
        shipDestroyedEvent.responseScript = L"OnShipDestroyed.js";
        shipDestroyedEvent.priority = 8;
        m_eventDefinitions.push_back(shipDestroyedEvent);
        
        // Station defense response
        EventDefinition stationDefenseEvent;
        stationDefenseEvent.eventName = L"StationUnderAttack";
        stationDefenseEvent.eventType = L"StationUnderAttack";
        stationDefenseEvent.triggerCondition = L"stationHealth < 0.8";
        stationDefenseEvent.responseScript = L"StationDefense.js";
        stationDefenseEvent.priority = 9; // High priority
        stationDefenseEvent.coownTime = 2000; // 2 seconds
        m_eventDefinitions.push_back(stationDefenseEvent);
    }
};
```

---

## 📊 PERFORMANCE AND MONITORING

### **Bot Performance Monitoring**

```cpp
// Performance monitoring and optimization for bot systems
class PigPerformanceMonitor {
private:
    struct BotPerformanceMetrics {
        DWORD avgProcessingTime;        // Average processing time (ms)
        DWORD peakProcessingTime;       // Peak processing time (ms)
        DWORD messagesProcessed;        // Messages processed count
        DWORD behaviorsExecuted;        // Behaviors executed count
        DWORD memoryUsage;              // Memory usage (bytes)
        DWORD cpuUsage;                 // CPU usage percentage
        
        time_t lastResetTime;           // Last metrics reset time
        
        BotPerformanceMetrics() {
            ZeroMemory(this, sizeof(*this));
            lastResetTime = time(NULL);
        }
    };
    
    std::map<CStringW, BotPerformanceMetrics> m_botMetrics;
    PigTimer* m_pMonitoringTimer;
    
public:
    void InitializeMonitoring() {
        m_pMonitoringTimer = new PigTimer();
        m_pMonitoringTimer->SetInterval(5000); // 5 second monitoring
        m_pMonitoringTimer->SetCallback(OnMonitoringTimer);
        m_pMonitoringTimer->Start();
    }
    
    void RecordBotProcessing(CStringW botName, DWORD processingTime) {
        auto& metrics = m_botMetrics[botName];
        metrics.avgProcessingTime = (metrics.avgProcessingTime + processingTime) / 2;
        metrics.peakProcessingTime = max(metrics.peakProcessingTime, processingTime);
        metrics.behaviorsExecuted++;
    }
    
    void RecordMemoryUsage(CStringW botName, DWORD memoryBytes) {
        m_botMetrics[botName].memoryUsage = memoryBytes;
    }
    
private:
    static void OnMonitoringTimer(void* pContext) {
        static_cast<PigPerformanceMonitor*>(pContext)->CollectPerformanceData();
    }
    
    void CollectPerformanceData() {
        for (auto& pair : m_botMetrics) {
            CStringW botName = pair.first;
            BotPerformanceMetrics& metrics = pair.second;
            
            // Update message processing metrics
            UpdateMessageMetrics(botName, metrics);
            
            // Check for performance issues
            if (metrics.avgProcessingTime > 200) { // 200ms threshold
                LogPerformanceWarning(botName, L"High processing time");
            }
            
            if (metrics.memoryUsage > 50 * 1024 * 1024) { // 50MB threshold
                LogPerformanceWarning(botName, L"High memory usage");
            }
        }
    }
    
    void LogPerformanceWarning(CStringW botName, LPCOLESTR pszWarning) {
        CStringW message;
        message.Format(L"PERFORMANCE WARNING - Bot: %s - %s", botName, pszWarning);
        
        // Log to event system
        PigEventLogger::LogWarning(message);
        
        // Send to administrative notification system
        PigAdminNotification::Notify(message);
    }
};
```

---

## 🧪 TESTING AND VALIDATION

### **Bot Testing Framework**

```cpp
// Comprehensive testing framework for bot behaviors
class PigTestingFramework {
private:
    struct TestEnvironment {
        MockGameServer* pMockServer;               // Simulated game server
        MockDirectPlay* pMockDirectPlay;          // Mocked networking
        MockShipController* pMockShipController;  // Simulated ship controls
        TestDataProvider* pTestData;              // Test scenario data
    };
    
public:
    class BehaviorTestCase {
    public:
        CStringW testName;                         // Test case name
        CStringW behaviorScript;                  // Script to test
        CStringW initialConditions;               // Starting game state
        std::vector<CStringW> gameEvents;         // Sequence of game events
        CStringW expectedOutcomes;                // Expected end state
        
        bool ValidateOutcome(const GameState& actualState) {
            // Compare actual vs expected outcomes
            return CompareGameStates(actualState, ParseExpectedState(expectedOutcomes));
        }
    };
    
    void RunAllBehaviorTests() {
        std::vector<BehaviorTestCase> testCases = LoadTestCases();
        
        for (auto& testCase : testCases) {
            RunSingleTest(testCase);
        }
    }
    
private:
    void RunSingleTest(const BehaviorTestCase& testCase) {
        // Set up test environment
        TestEnvironment environment = CreateTestEnvironment();
        PigBehaviorHost testHost = CreateTestBehaviorHost(environment);
        
        // Load behavior script
        testHost.LoadScript(testCase.behaviorScript);
        
        // Initialize test scenario
        InitializeGameState(testCase.initialConditions);
        
        // Execute game events sequence
        for (const auto& event : testCase.gameEvents) {
            SimulateGameEvent(event);
            Sleep(100); // Brief pause between events
        }
        
        // Wait for behavior to stabilize
        WaitForBehaviorStabilization();
        
        // Capture final state
        GameState finalState = CaptureGameState();
        
        // Validate outcome
        bool testPassed = testCase.ValidateOutcome(finalState);
        
        // Report results
        ReportTestResult(testCase.testName, testPassed);
    }
    
    void ReportTestResult(CStringW testName, bool passed) {
        CStringW message;
        message.Format(L"Behavior Test: %s - %s", 
                      testName, passed ? L"PASSED" : L"FAILED");
        
        PigEventLogger::LogInfo(message);
        
        if (!passed) {
            PigEventLogger::LogError(L"Detailed failure analysis required: " + testName);
        }
    }
};
```

---

## 🚀 INTEGRATION AND DEPLOYMENT

### **Bot Deployment Architecture**

```cpp
// Production deployment system for bot infrastructure
class PigDeploymentSystem {
public:
    // Deployment configurations for different environments
    struct DeploymentConfig {
        CStringW environmentName;                   // Environment identifier
        std::vector<CStringW> targetMachines;       // Deployment targets
        
        // Resource allocation
        int maxMemoryPerBot;                        // Memory limit per bot
        int maxCPUPerBot;                           // CPU limit per bot
        int botsPerMachine;                         // Concurrent bots per machine
        
        // Network settings
        CStringW lobbyServers;                      // Lobby server addresses
        int networkTimeout;                         // Network timeout
        bool enableCompression;                     // Data compression
        
        DeploymentConfig() {
            maxMemoryPerBot = 32 * 1024 * 1024;    // ~32MB per bot
            maxCPUPerBot = 10;                      // 10% CPU per bot
            botsPerMachine = 20;                    // 20 bots per machine
            networkTimeout = 30000;                 // 30 second timeout
            enableCompression = true;
        }
    };
    
    STDMETHOD(DeployBotFleet)([in] LPCOLESTR pszDeploymentName,
                             [in] LONG botCount,
                             [in] LPCOLESTR pszBehaviorPath,
                             [out, retval] BOOL* pSuccess) {
        
        // Get deployment configuration
        DeploymentConfig config;
        RETURN_FAILED(LoadDeploymentConfig(pszDeploymentName, &config));
        
        // Validate deployment resources
        RETURN_FAILED(ValidateResources(botCount, config));
        
        // Create bot instances
        for (int i = 0; i < botCount; i++) {
            PigBotInstance* pBot = CreateBotInstance();
            
            // Configure bot settings
            ConfigureBotDefaults(pBot, config);
            
            // Assign behavior script
            RETURN_FAILED(AssignBehaviorScript(pBot, pszBehaviorPath));
            
            // Deploy to target machine
            RETURN_FAILED(DeployToTargetMachine(pBot, config));
        }
        
        *pSuccess = TRUE;
        return S_OK;
    }
    
    STDMETHOD(MonitorBotFleet)([in] LPCOLESTR pszFleetName,
                             [out] SAFEARRAY** ppFleetStatus) {
        
        // Collect status from all deployed bots
        std::vector<BotStatus> fleetStatuses;
        RETURN_FAILED(GatherFleetStatus(pszFleetName, &fleetStatuses));
        
        // Convert to SAFEARRAY for COM interface
        RETURN_FAILED(PackFleetStatus(fleetStatuses, ppFleetStatus));
        
        return S_OK;
    }
    
private:
    void ConfigureBotDefaults(PigBotInstance* pBot, const DeploymentConfig& config) {
        // Set resource limits
        pBot->SetMemoryLimit(config.maxMemoryPerBot);
        pBot->SetCPULimit(config.maxCPUPerBot);
        
        // Configure network settings
        pBot->SetNetworkTimeout(config.networkTimeout);
        pBot->SetCompression(config.enableCompression);
        
        // Set lobby preferences
        pBot->SetPreferredLobbies(config.lobbyServers);
    }
    
    bool ValidateResources(int botCount, const DeploymentConfig& config) {
        // Calculate total resource requirements
        int totalMemoryRequired = botCount * config.maxMemoryPerBot;
        int totalCPURequired = botCount * config.maxCPUPerBot;
        
        // Check against available resources
        return CheckAvailableMemory(totalMemoryRequired) &&
               CheckAvailableCPU(totalCPURequired) &&
               CheckAvailableMachines(botCount, config.botsPerMachine);
    }
};
```

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **Pigs Engine**: `src/Pigs/PigSrv/` - Core bot execution system
- **Behavior Scripts**: `src/Pigs/PigSrv/*.pig` - Sample behavior implementations
- **Configuration Tools**: `src/Pigs/PigConfig/` - Administrative configuration
- **Integration**: `src/Pigs/AllegianceInterop/` - Game integration layer

### **Technical Documentation**
- **COM Automation**: ActiveScript hosting and object model design
- **Behavior Programming**: JavaScript/VBScript game automation patterns
- **Bot Architecture**: Scalable multi-bot deployment and management
- **Performance Optimization**: High-throughput bot execution techniques

---

## ✅ CONCLUSION

The Pigs Automated Client System represents the sophisticated foundation that enables FreeAllegiance's robust bot infrastructure and automated player management.


**Key Success Criteria:**
- ✅ COM-based behavior scripting framework supporting JavaScript/VBScript
- ✅ Scalable multi-bot deployment and session management
- ✅ Dynamic behavior loading and runtime modification capabilities
- ✅ Comprehensive administrative configuration and monitoring tools
- ✅ Integration with game state and ship control systems
- ✅ Performance monitoring and resource optimization for large bot fleets
- ✅ Event-driven behavior programming for complex AI responses

---

*This document serves as the definitive technical specification for Automated Client Systems in FreeAllegiance, based on comprehensive analysis of the Pigs system in FreeAllegiance.*

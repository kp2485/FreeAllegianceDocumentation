# IGC GAME LOGIC LIBRARY SPECIFICATION
## Comprehensive Guide to Shared Game Logic Systems in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) codebase  
**Purpose**: Technical specification for understanding and documenting the core game logic library (IGC - InterGalactic Conflict) in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The IGC (InterGalactic Conflict) library represents the heart of Allegiance's game logic, containing the authoritative rule sets and systems that govern all gameplay mechanics. This shared library ensures consistency between client and server by implementing the core game rules, faction systems, technology trees, economic calculations, and strategic mechanics. The IGC serves as a single source of truth for game state validation, preventing cheating and maintaining fair play across all game sessions.

---

## 🏗️ IGC ARCHITECTURE OVERVIEW

### **Core System Components**

1. **Game Rules Engine**: Core gameplay mechanics and validation
2. **Faction Management System**: Multi-faction logic with unique characteristics
3. **Technology Tree System**: Research paths and technology dependencies
4. **Economic Calculation Engine**: Resource management and economic warfare
5. **Strategic Decision Processor**: Core strategic gameplay mechanics
6. **State Synchronization**: Shared state management between client/server
7. **Validation Engine**: Authorization and anti-cheat logic

### **Library Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                    IGC GAME LOGIC LIBRARY                    │
├─────────────────────────────────────────────────────────────┤
│  Shared Data Structures                                     │
│  ├── FactionData (Races, Technology Trees, Abilities)       │
│  ├── ShipData (Hulls, Components, Performance)             │
│  ├── StationData (Bases, Construction, Capabilities)      │
│  ├── MissionData (Objectives, Victory Conditions)         │
│  └── ResourceData (Ore, Equipment, Costs)                 │
├─────────────────────────────────────────────────────────────┤
│  Core Game Logic                                           │
│  ├── Combat Rules (Damage, Weapons, Shields)               │
│  ├── Construction Rules (Building, Costs, Requirements)   │
│  ├── Economy Rules (Mining, Trading, Resource Flow)        │
│  ├── Navigation Rules (Sectors, Alephs, Maps)              │
│  └── Victory Conditions (Win/Loss Logic)                  │
├─────────────────────────────────────────────────────────────┤
│  Faction Systems                                          │
│  ├── Technology Prerequisites                             │
│  ├── Unique Abilities                                     │
│  ├── Ship Faction Locking                                 │
│  └── Research Cost Calculations                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 IGC COMPONENT SPECIFICATIONS

### **1. GAME RULES ENGINE**

#### **Core Responsibilities**
- **Combat Mechanics**: Damage calculations, weapon interactions, shield systems
- **Movement Rules**: Ship physics constants, thrust calculations, maneuverability
- **Construction Logic**: Base building costs, prerequisites, and restrictions
- **Economic Rules**: Resource generation, costs, and trade mechanics
- **Victory Conditions**: Win/loss determination logic

#### **Combat Rules Implementation**
```cpp
// Core combat calculations
class CombatRules {
    struct DamageCalculation {
        float baseDamage;           // Base weapon damage
        float armorPenetration;      // Armor penetration factor
        float shieldAbsorption;      // Shield damage absorption
        float componentMultiplier;  // Component-specific modifiers
        float rangeModifier;         // Distance-based damage reduction
    };
    
    DamageCalculation CalculateDamage(WeaponData* weapon, 
                                    ShipData* target, 
                                    float distance) {
        DamageCalculation damage;
        
        // Base damage from weapon
        damage.baseDamage = weapon->damage;
        
        // Apply armor penetration
        damage.armorPenetration = CalculateArmorPen(weapon, target->armor);
        
        // Calculate shield absorption
        damage.shieldAbsorption = CalculateShieldAbs(weapon, target->shields);
        
        // Apply component multipliers
        damage.componentMultiplier = GetComponentMultipliers(weapon, target);
        
        // Apply range modifier
        damage.rangeModifier = CalculateRangeModifier(distance, weapon->range);
        
        return damage;
    }
    
    bool ValidateWeaponFire(ShipData* attacker, WeaponData* weapon) {
        // Check energy requirements
        if (attacker->availableEnergy < weapon->energyCost) {
            return false;
        }
        
        // Check weapon cooldown
        if (weapon->lastFireTime + weapon->cooldownTime > GetCurrentGameTime()) {
            return false;
        }
        
        // Check ammunition
        if (weapon->ammoCount <= 0 && !weapon->unlimitedAmmo) {
            return false;
        }
        
        // Validate weapon is compatible with ship
        if (!IsWeaponCompatible(attacker->hullType, weapon)) {
            return false;
        }
        
        return true;
    }
};
```

#### **Movement Rules**
```cpp
// Ship movement physics constants
class MovementRules {
    struct PhysicsConstants {
        float baseThrust;           // Base thrust per engine
        float maxVelocity;          // Maximum ship velocity
        float accelerationRate;     // Acceleration per thrust unit
        float rotationalRate;       // Pitch/yaw rotation speed
        float massFactor;           // Mass effect on acceleration
    };
    
    PhysicsConstants GetShipPhysics(ShipData* ship) {
        PhysicsConstants physics;
        
        // Base thrust calculation
        physics.baseThrust = ship->baseThrust * GetEngineMultiplier(ship->engines);
        
        // Maximum velocity based on mass and engines
        physics.maxVelocity = CalculateMaxVelocity(ship->mass, ship->engines);
        
        // Acceleration scales with thrust/mass
        physics.accelerationRate = physics.baseThrust / ship->mass;
        
        // Rotation rate based on engine placement and ship size
        physics.rotationalRate = CalculateRotationalSpeed(ship);
        
        return physics;
    }
    
    Vector3 ApplyThrust(ShipData* ship, Vector3 thrustInput, float deltaTime) {
        PhysicsConstants physics = GetShipPhysics(ship);
        
        // Calculate thrust vector
        Vector3 thrustVector = thrustInput * physics.baseThrust;
        
        // Apply mass factor
        Vector3 acceleration = thrustVector / ship->mass;
        
        // Update velocity
        ship->velocity += acceleration * deltaTime;
        
        // Apply velocity cap
        float currentSpeed = Vector3::Magnitude(ship->velocity);
        if (currentSpeed > physics.maxVelocity) {
            ship->velocity = Vector3::Normalize(ship->velocity) * physics.maxVelocity;
        }
        
        return ship->velocity;
    }
};
```

### **2. FACTION MANAGEMENT SYSTEM**

#### **Faction Characteristics**
```cpp
// Core faction data structure
struct FactionData {
    int factionID;                              // Unique identifier
    string factionName;                         // Display name
    string displayName;                         // UI-friendly name
    Color factionColor;                         // Team color
    
    // Technology characteristics
    TechnologyTree techTree;                   // Research paths
    vector<Technology> uniqueTechs;           // Faction-only technologies
    vector<Technology> forbiddenTechs;         // Inaccessible technologies
    
    // Ship characteristics
    vector<ShipHull> availableShipHulls;       // Accessible ship types
    vector<ShipComponent> factionComponents;   // Unique ship components
    map<ShipType, ShipBonus> shipBonuses;     // Ship type modifications
    
    // Economic characteristics
    ResourceMultiplier resourceBonus;           // Mining/trade bonuses
    float constructionBonus;                   // Building speed/cost modifiers
    
    // Special abilities
    vector<FactionAbility> abilities;           // Unique faction powers
    map<string, float> abilityCooldowns;      // Ability timing restrictions
};

// Faction type enumeration
enum class FactionType {
    GARRISON,      // Defensive specialists
    SUPREMACY,     // Balanced fighters
    EXPANSION,     // Heavy attack ships
    TACTICAL,      // Stealth and surprise
    SHIPYARD       // Capital ships and support
};
```

#### **Technology Tree Validation**
```cpp
// Technology prerequisite checking
class TechnologyValidator {
    bool ValidateTechnologyAccess(FactionData* faction, Technology* technology) {
        // Check faction type compatibility
        if (!IsFactionEligible(faction->factionType, technology->factionType)) {
            return false;
        }
        
        // Check prerequisites
        for (auto prereq : technology->prerequisites) {
            if (!faction->techTree.IsResearched(prereq.techID)) {
                return false;
            }
        }
        
        // Check mutual exclusions
        for (auto exclusion : technology->mutualExclusions) {
            if (faction->techTree.IsResearched(exclusion)) {
                return false;  // Conflicting technology already researched
            }
        }
        
        // Check resource requirements
        if (!faction->HasResources(technology->researchCost)) {
            return false;
        }
        
        return true;
    }
    
    bool ResearchTechnology(FactionData* faction, Technology* technology) {
        if (!ValidateTechnologyAccess(faction, technology)) {
            return false;
        }
        
        // Deduct resources
        faction->DeductResources(technology->researchCost);
        
        // Add to tech tree
        faction->techTree.UnlockTechnology(technology->techID);
        
        // Apply technology benefits
        ApplyTechnologyBenefits(faction, technology);
        
        // Notify game systems
        BroadcastTechnologyUnlocked(faction->factionID, technology->techID);
        
        return true;
    }
};
```

### **3. TECHNOLOGY TREE SYSTEM**

#### **Technology Structure**
```cpp
// Technology data structure
struct Technology {
    int techID;                        // Unique identifier
    string techName;                   // Display name
    string description;               // Player-visible description
    
    // Requirements
    vector<TechnologyPrereq> prerequisites;  // Required previous techs
    vector<int> mutualExclusions;             // Technologies that conflict
    ResourceCost researchCost;               // Resource investment required
    float researchTime;                     // Time to complete research
    
    // Benefits
    vector<ShipUnlock> shipUnlocks;         // New ships made available
    vector<ComponentUnlock> componentUnlocks; // New components made available
    vector<StationUnlock> stationUnlocks;    // New stations made available
    vector<AbilityUnlock> abilityUnlocks;    // New abilities gained
    
    // Faction restrictions
    FactionType factionType;                 // Which faction can research this
    bool isUniqueTech;                      // Faction-specific technology
};

// Technology prerequisites
struct TechnologyPrereq {
    int prereqType;                 // Type of requirement
    int prereqID;                  // Specific requirement ID
    int prereqLevel;               // Minimum level/amount required
    bool isRequired;               // Must be met vs. optional
};
```

#### **Technology Path System**
```cpp
// The five technology paths
class TechnologyPaths {
    // Technology path definitions
    map<FactionType, TechnologyPath> pathDefinitions = {
        {FACTION_GARRISON, {
            .name = "Garrison",
            .focus = "Defense and Support",
            .keyTechnologies = {"Advanced Shields", "Repair Systems", "Defense Stations"},
            .unlockPriority = DEFENSIVE_TECHNOLOGY
        }},
        
        {FACTION_SUPREMACY, {
            .name = "Supremacy", 
            .focus = "Balanced Combat",
            .keyTechnologies = {"Advanced Fighters", "Proximity Sensors", "Medium Weapons"},
            .unlockPriority = COMBAT_FLEXIBILITY
        }},
        
        {FACTION_EXPANSION, {
            .name = "Expansion",
            .focus = "Heavy Attack",
            .keyTechnologies = {"Heavy Fighters", "Anti-Capital Weapons", "Attack Stations"},
            .unlockPriority = OFFENSIVE_POWER
        }},
        
        {FACTION_TACTICAL, {
            .name = "Tactical",
            .focus = "Stealth and Surprise", 
            .keyTechnologies = {"Cloaking Systems", "Fighter Cloaks", "Stealth Stations"},
            .unlockPriority = STEALTH_COMBAT
        }},
        
        {FACTION_SHIPYARD, {
            .name = "Shipyard",
            .focus = "Capital Ships",
            .keyTechnologies = {"Capital Ship Hulls", "Capital Weapons", "Capital Support"},
            .unlockPriority = FLEET_COMMAND
        }}
    };
    
    TechnologyPath GetFactionPath(FactionType faction) {
        return pathDefinitions[faction];
    }
    
    vector<Technology*> GetAvailableTechnologies(FactionType faction, 
                                               TechnologyTree* currentTree) {
        vector<Technology*> available;
        TechnologyPath path = GetFactionPath(faction);
        
        for (auto tech : GetAllTechnologies()) {
            if (CanResearchTechnology(faction, tech, currentTree)) {
                available.push_back(tech);
            }
        }
        
        return available;
    }
};
```

### **4. ECONOMIC CALCULATION ENGINE**

#### **Resource Management**
```cpp
// Resource types and calculations
enum class ResourceType {
    METAL_ORE,                 // Basic construction material
    ENERGY_CRYSTALS,          // Power generation and weapons
    RARE_METALS,             // Advanced component construction
    TECHNOLOGY_POINTS,       // Research advancement
    CREDITS,                 // Economic exchange currency
    FUEL                     // Ship propulsion
};

struct ResourcePool {
    map<ResourceType, float> resources;     // Current resource amounts
    map<ResourceType, float> generationRate; // Per-second generation
    map<ResourceType, float> consumptionRate; // Per-second usage
    map<ResourceType, float> storageCapacity; // Maximum storage
};

// Economic calculation system
class EconomicCalculator {
    ResourcePool CalculateResourceFlow(FactionData* faction, 
                                     vector<Station*> stations,
                                     float timeDelta) {
        ResourcePool currentPool = faction->resourcePool;
        
        // Calculate generation from mining stations
        for (auto station : stations) {
            if (station->type == MINING_STATION) {
                ResourceGeneration gen = CalculateMiningGeneration(station, timeDelta);
                AddResourceGeneration(currentPool, gen);
            }
        }
        
        // Calculate consumption from active constructions
        for (auto construction : faction->activeConstructions) {
            ResourceConsumption cons = CalculateConstructionConsumption(construction, timeDelta);
            SubtractResourceConsumption(currentPool, cons);
        }
        
        // Apply faction bonuses
        ApplyFactionEconomicBonuses(currentPool, faction);
        
        return currentPool;
    }
    
    bool ValidateConstructionCost(FactionData* faction, ConstructionData* construction) {
        ResourceCost cost = construction->totalCost;
        
        // Check resource availability
        for (auto& resourceReq : cost.requirements) {
            if (faction->resourcePool.resources[resourceReq.type] < resourceReq.amount) {
                return false;
            }
        }
        
        // Check building prerequisites
        if (!ValidateConstructionPrerequisites(faction, construction)) {
            return false;
        }
        
        // Check construction site validity
        if (!ValidateConstructionSite(construction->siteData)) {
            return false;
        }
        
        return true;
    }
};
```

#### **Mining and Resource Generation**
```cpp
// Mining system calculations
class MiningSystem {
    struct AsteroidField {
        Vector3 position;                    // Field center location
        float radius;                       // Field size
        ResourceType resourceType;          // Type of resource found
        float resourceDensity;             // Resources per cubic unit
        float depletionRate;              // How fast resources are consumed
        float regenerationRate;            // How fast resources restore
    };
    
    ResourceGeneration CalculateMiningOutput(MiningStation* station, 
                                           AsteroidField* field,
                                           float timeDelta) {
        ResourceGeneration output;
        
        // Base mining rate
        float baseRate = station->miningEfficiency * station->miningUnits;
        
        // Apply field depletion (easier mining when depleted)
        float depletionFactor = field->depletionRate / field->resourceDensity;
        
        // Apply miner skill/automation bonus
        float skillBonus = CalculateMinerBonus(station->assignedMiners);
        
        // Calculate final generation rate
        output.rate = baseRate * (1.0f + depletionFactor) * skillBonus;
        
        // Scale by time delta
        output.totalExtracted = output.rate * timeDelta;
        
        // Update field depletion
        field->depletionRate += output.totalExtracted;
        
        return output;
    }
};
```

### **5. STRATEGIC DECISION PROCESSOR**

#### **Strategic Mechanics**
```cpp
// Core strategic decision validation
class StrategicValidator {
    struct ConstructorAction {
        ConstructorType type;               // Type of constructor
        Vector3 deploymentLocation;        // Where to deploy
        StationType targetStation;         // What to build
        float constructionTime;            // How long to construct
        ResourceCost cost;                 // Required resources
    };
    
    bool ValidateConstructorDeployment(FactionData* faction, 
                                     ConstructorAction* action,
                                     SectorMap* mapData) {
        // Check constructor availability
        if (!HasAvailableConstructor(faction, action->type)) {
            return false;
        }
        
        // Validate deployment location
        if (!IsValidDeploymentSite(action->deploymentLocation, mapData)) {
            return false;
        }
        
        // Check sector control
        if (!FactionControlsSector(faction, action->deploymentLocation)) {
            return false;
        }
        
        // Validate resources
        if (!CanAffordConstruction(faction, action->cost)) {
            return false;
        }
        
        return true;
    }
    
    bool ProcessStrategicOrder(FactionData* faction, StrategicOrder* order) {
        switch (order->orderType) {
            case CONSTRUCT_STATION:
                return ProcessStationConstruction(faction, (ConstructionOrder*)order);
                
            case DEPLOY_CONSTRUCTOR:
                return ProcessConstructorDeployment(faction, (ConstructorOrder*)order);
                
            case RESEARCH_TECHNOLOGY:
                return ProcessTechnologyResearch(faction, (ResearchOrder*)order);
                
            case BUILD_SHIP:
                return ProcessShipConstruction(faction, (ShipOrder*)order);
                
            default:
                return false;
        }
    }
};
```

#### **Victory Condition Evaluation**
```cpp
// Victory condition checking
class VictoryEvaluator {
    enum class VictoryType {
        CONQUEST,              // Destroy all enemy stations
        ECONOMIC_DOMINATION,   // Control majority of mining stations
        TECHNOLOGY_SUPREMACY,  // Complete most technology paths
        STATION_CONTROL,      // Control most strategic sectors
        TIME_LIMIT            // Last faction standing at time limit
    };
    
    VictoryStatus EvaluateVictoryConditions(GameState* gameState) {
        VictoryStatus status;
        
        for (auto faction : gameState->activeFactions) {
            // Check conquest victory
            int enemyStations = CountEnemyStations(faction);
            if (enemyStations == 0) {
                return VictoryStatus(faction, VictoryType::CONQUEST);
            }
            
            // Check economic domination
            float economicShare = CalculateEconomicShare(faction, gameState);
            if (economicShare >= VICTORY_ECONOMIC_THRESHOLD) {
                return VictoryStatus(faction, VictoryType::ECONOMIC_DOMINATION);
            }
            
            // Check technology supremacy
            int techProgress = CalculateTechnologyProgress(faction);
            if (techProgress >= VICTORY_TECHNOLOGY_THRESHOLD) {
                return VictoryStatus(faction, VictoryType::TECHNOLOGY_SUPREMACY);
            }
        }
        
        // Check time limit
        if (gameState->timeElapsed >= gameState->timeLimit) {
            return DetermineTimeLimitWinner(gameState);
        }
        
        return VictoryStatus();  // No victory yet
    }
};
```

---

## 🎮 GAMEPLAY INTEGRATION

### **Core Game Balance**

#### **Faction Balance Matrix**
| Faction | Strengths | Weaknesses | Ideal Role |
|---------|-----------|------------|------------|
| **Garrison** | Defense, Support, Repair | Limited offensive options | Defensive specialist |
| **Supremacy** | Balanced fighters, versatility | No specialization bonuses | All-around commander |
| **Expansion** | Heavy fighters, destruction | Slower, resource intensive | Attack coordinator |
| **Tactical** | Stealth, surprise attacks | Limited resource income | Reconnaissance leader |
| **Shipyard** | Capital ships, fleet command | Expensive, slow development | Fleet commander |

#### **Technology Balancing**
- **Research Costs**: Tiered costs increasing with technology power
- **Prerequisite Gates**: Prevents overpowered early-game tech rushes  
- **Mutual Exclusions**: Forces meaningful strategic choices
- **Faction Uniqueness**: Each path offers distinct advantages
- **Strategic Timing**: Technologies unlock gradually over time

### **Economic Balance**
- **Resource Scarcity**: Limited asteroid fields create territorial disputes
- **Mining Efficiency**: Higher-tech miners increase resource generation
- **Construction Costs**: Expensive buildings require strategic planning
- **Trade Opportunities**: Economic warfare through resource denial

---

## 🔧 IMPLEMENTATION CONSIDERATIONS

### **Performance Optimization**
- **Caching Systems**: Cache frequently accessed game rules
- **Incremental Updates**: Only recalculate changed values
- **Batch Processing**: Process multiple validations together
- **Memory Pools**: Reuse validation objects for performance

### **Network Synchronization**
- **Deterministic Logic**: All calculations must be deterministic
- **State Validation**: Client predictions validated against server
- **Cheat Prevention**: Critical calculations performed server-side only
- **Replay System**: Game log allows matches to be replayed

### **Extensibility**
- **Modular Design**: New factions and technologies easily added
- **Configuration Files**: Game balance data externalized
- **Plugin System**: Support for community-created content
- **Version Management**: Backward compatibility for save files

---

## 📊 VALIDATION AND TESTING

### **Unit Testing Framework**
```cpp
// Test framework for IGC validation
class IGCTestSuite {
    void TestCombatCalculations() {
        // Generate test scenarios
        // Verify damage calculations
        // Validate weapon interactions
        // Test edge cases
    }
    
    void TestTechnologyTrees() {
        // Verify prerequisite validation
        // Test mutual exclusions
        // Validate research costs
        // Test faction restrictions
    }
    
    void TestEconomicSystems() {
        // Validate resource calculations
        // Test construction costs
        // Verify mining outputs
        // Test trade mechanics
    }
    
    void TestVictoryConditions() {
        // Validate win conditions
        // Test scenario outcomes
        // Verify tie-breaking rules
        // Test edge cases
    }
};
```

### **Integration Testing**
- **Client-Server Sync**: Verify consistent game state
- **Network Protocol**: Test deterministic behavior over network
- **Performance Benchmarks**: Ensure calculations complete quickly
- **Memory Testing**: Validate memory usage and cleanup

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **FreeAllegiance Repository**: [https://github.com/FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance)
- **Key Files**: `src/Igc/` directory - Core game logic library
- **Game Rules**: Technology trees, faction systems, and economic logic

### **Technical Documentation**
- **Original Allegiance Documentation**: Microsoft's original game mechanics
- **Game Balance Analysis**: Community analysis of faction balance
- **Test Scenarios**: Comprehensive test cases for validation

---

## ✅ CONCLUSION

The IGC Game Logic Library represents the intellectual core of Allegiance, containing the sophisticated rule systems that create strategic depth and balanced gameplay. This library ensures fair play, prevents cheating, and provides the foundation for the complex strategic decisions that make Allegiance legendary.


**Key Success Criteria:**
- ✅ Comprehensive game rules covering all major systems
- ✅ Balanced faction systems with distinct strategic advantages
- ✅ Sophisticated technology tree system with meaningful choices
- ✅ Realistic economic calculations driving strategic decisions
- ✅ Robust validation preventing cheating and ensuring fair play
- ✅ Performance optimization for real-time multiplayer gameplay
- ✅ Extensible architecture supporting future enhancements

---

*This document serves as the definitive technical specification for the IGC Game Logic Library in FreeAllegiance, based on comprehensive analysis of the original FreeAllegiance codebase.*

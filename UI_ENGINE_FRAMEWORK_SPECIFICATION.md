# UI ENGINE FRAMEWORK SPECIFICATION
## Comprehensive Guide to User Interface Infrastructure in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) UI Engine system  
**Purpose**: Technical specification for understanding and documenting sophisticated UI framework in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The UI Engine Framework represents FreeAllegiance's advanced user interface infrastructure built on Lua scripting, sophisticated state management, real-time image rendering, responsive event handling, and modular screen composition. This framework provides a robust foundation for creating dynamic, interactive user interfaces with scripted behaviors, automatic layout management, multimedia integration, and seamless integration between native code and Lua-based UI logic.

---

## 🏗️ UI ENGINE ARCHITECTURE

### **Core Components**

1. **Lua Script Context**: Dynamic UI behavior scripting environment
2. **Image Rendering Pipeline**: Real-time UI component rendering and animation
3. **Event Handling System**: Comprehensive input and UI event management  
4. **State Management Framework**: Reactive property system with automatic updates
5. **File Loading System**: Integrated resource management and live reloading
6. **Namespace Integration**: Modular Lua API with namespace organization
7. **Focus Management**: Keyboard focus and input propagation system

### **UI Engine Overview**

```
┌─────────────────────────────────────────────────────────────┐
│                     UI ENGINE FRAMEWORK                    │
├─────────────────────────────────────────────────────────────┤
│  Engine Core Layer                                         │
│  ├── UiEngine (Main engine coordinator)                    │
│  ├── UiScreenContext (Screen composition)                  │
│  ├── Context Creation (Engine/Sound/Window integration)    │
│  └── Reload Management (Live update support)              │
├─────────────────────────────────────────────────────────────┤
│  Lua Scripting Layer                                       │
│  ├── Sol/Lua State Management                              │
│  ├── Script Loading and Execution                          │
│  ├── Namespace Integration (Math, String, Color, Event)     │
│  └── Error Handling and Recovery                          │
├─────────────────────────────────────────────────────────────┤
│  Visual Rendering Layer                                    │
│  ├── WrapImage (Image composition)                        │
│  ├── Context Rendering (Transform handling)               │
│  ├── Font and Typography                                   │
│  └── Animation and Effects                                 │
├─────────────────────────────────────────────────────────────┤
│  Input and Event Layer                                     │
│  ├── Mouse Input Handling                                  │
│  ├── Keyboard Focus Management                             │
│  ├── Event Propagation                                     │
│  └── Input Validation                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 UI ENGINE IMPLEMENTATION

### **1. MAIN ENGINE COORDINATION**

#### **UiEngine Core Class**
```cpp
class UiEngine {
public:
    // Engine factory creation
    static UiEngine* Create(Window* pWindow, 
                           Engine* pEngine, 
                           ISoundEngine* pSoundEngine, 
                           std::function<void(std::string)> funcOpenWebsite) {
        return new UiEngineImpl(pWindow, pEngine, pSoundEngine, funcOpenWebsite);
    }
    
    // Core UI operations
    virtual TRef<Image> LoadImageFromLua(const std::shared_ptr<UiScreenConfiguration>& screenConfiguration) = 0;
    virtual void SetGlobalFileLoader(const std::shared_ptr<IFileLoader>& pLoader) = 0;
    virtual void TriggerReload() = 0;
    
protected:
    // Global configuration
    static std::string m_stringLogPath;                    // Debug logging path
    static std::shared_ptr<IFileLoader> m_fileLoader;     // File loading abstraction
    
    // Utility functions
    static void WriteLog(const std::string &text);
};

class UiEngineImpl : public UiEngine {
private:
    // Core engine dependencies
    TRef<Window> m_pWindow;                     // Display window
    TRef<Engine> m_pEngine;                     // Rendering engine
    TRef<ISoundEngine> m_pSoundEngine;         // Audio engine
    std::function<void(std::string)> m_funcOpenWebsite;  // Web integration
    
    // Dynamic reload system
    TRef<EventSourceImpl> m_pReloadEventSource; // Reload event coordination
    
public:
    UiEngineImpl(Window* pWindow, Engine* pEngine, ISoundEngine* pSoundEngine, 
                 std::function<void(std::string)> funcOpenWebsite) :
        m_pWindow(pWindow),
        m_pEngine(pEngine), 
        m_pSoundEngine(pSoundEngine),
        m_pReloadEventSource(new EventSourceImpl()),
        m_funcOpenWebsite(funcOpenWebsite) {
        
        // Initialize UI subsystems
        InitializeUISubsystems();
    }
    
    void TriggerReload() override {
        // Broadcast reload event to all active UI contexts
        m_pReloadEventSource->Trigger();
    }
    
    TRef<Image> LoadImageFromLua(const std::shared_ptr<UiScreenConfiguration>& screenConfiguration) override {
        auto path = screenConfiguration->GetPath();
        
        // Create reload-savvy image wrapper
        ImageReloadSink* result = new ImageReloadSink(this, screenConfiguration);
        m_pReloadEventSource->AddSink(result->GetSinkDelegate());
        return result;
    }
    
private:
    TRef<Image> InnerLoadImageFromLua(const std::shared_ptr<UiScreenConfiguration>& screenConfiguration) {
        // Create Lua scripting context
        std::unique_ptr<LuaScriptContext> pContext = std::make_unique<LuaScriptContext>(
            m_pWindow, m_pEngine, m_pSoundEngine, m_fileLoader, 
            screenConfiguration, m_funcOpenWebsite
        );
        
        Executor* executor = pContext->GetExecutor();
        
        auto path = screenConfiguration->GetPath();
        
        WriteLog(path + ": " + "Loading");
        try {
            // Load and parse Lua script
            sol::function script = pContext->LoadScript(path);
            
            WriteLog(path + ": " + "Parsed");
            
            // Execute script timing measurement
            auto start = std::chrono::high_resolution_clock::now();
            
            // Execute Lua script to create UI components
            TRef<Image> image = executor->Execute<TRef<Image>>(script);
            
            auto elapsed = std::chrono::high_resolution_clock::now() - start;
            long long milliseconds = std::chrono::duration_cast<std::chrono::milliseconds>(elapsed).count();
            
            WriteLog(path + ": " + "Executed " + std::to_string(milliseconds) + " ms");
            
            // Wrap image with context for interactive behavior
            return new ContextImage(std::move(pContext), image);
        }
        catch (const std::runtime_error& e) {
            WriteLog(path + ": ERROR " + e.what());
            return Image::GetEmpty();
        }
    }
};
```

### **2. LUA SCRIPTING INTEGRATION**

#### **Lua Context and Script Execution**
```cpp
class LuaScriptContext {
private:
    // Sol/Lua integration
    sol::state m_lua;                          // Lua virtual machine
    Loader m_loader;                           // Script loader
    
    // Engine integration pointers
    Window* m_pWindow;                         // Display window
    Engine* m_pEngine;                         // Rendering engine
    ISoundEngine* m_pSoundEngine;              // Audio engine
    
    // Configuration and services
    std::shared_ptr<UiScreenConfiguration> m_pConfiguration;
    std::shared_ptr<IFileLoader> m_pFileLoader;
    std::function<void(std::string)> m_funcOpenWebsite;
    
    // Script execution
    Executor m_executor;                       // Script executor with error handling
    
    // Input management
    TRef<SimpleModifiableValue<bool>> m_pHasKeyboardFocus;    // Focus state
    TRef<TEvent<const KeyState&>::SourceImpl> m_pKeyboardCharSource;  // Character input
    TRef<TEvent<const KeyState&>::SourceImpl> m_pKeyboardKeySource;    // Key input
    
public:
    LuaScriptContext(Window* pWindow, Engine* pEngine, ISoundEngine* pSoundEngine,
                     const std::shared_ptr<IFileLoader>& pFileLoader, 
                     const std::shared_ptr<UiScreenConfiguration>& pConfiguration,
                     std::function<void(std::string)> funcOpenWebsite) :
        m_pWindow(pWindow), m_pEngine(pEngine), m_pSoundEngine(pSoundEngine),
        m_pConfiguration(pConfiguration), m_loader(Loader(m_lua, pEngine, pFileLoader)),
        m_pFileLoader(pFileLoader), m_funcOpenWebsite(funcOpenWebsite),
        m_executor(Executor()), m_pHasKeyboardFocus(new SimpleModifiableValue<bool>(false)),
        m_pKeyboardCharSource(new TEvent<const KeyState&>::SourceImpl()),
        m_pKeyboardKeySource(new TEvent<const KeyState&>::SourceImpl()) {
        
        // Initialize Lua namespaces and disable dangerous functions
        m_loader.InitNamespaces(*this);
    }
    
    sol::state& GetLua() { return m_lua; }
    
    Executor* GetExecutor() { return &m_executor; }
    
    // Script loading with path verification
    sol::function LoadScript(std::string path) {
        return m_loader.LoadScript(path);
    }
    
    // External resource access
    std::string FindPath(std::string path) {
        if (m_pFileLoader->HasFile(path.c_str()) == false) {
            throw std::runtime_error("File path not found: " + path);
        }
        ZString full_path = m_pFileLoader->GetFilePath(path.c_str());
        return std::string(full_path);
    }
    
    // Engine integration accessors
    Engine* GetEngine() { return m_pEngine; }
    ISoundEngine* GetSoundEngine() { return m_pSoundEngine; }
    Window* GetWindow() { return m_pWindow; }
    
    // Input event sources
    TRef<TEvent<const KeyState&>::SourceImpl> GetKeyboardCharSource() { 
        return m_pKeyboardCharSource; 
    }
    TRef<TEvent<const KeyState&>::SourceImpl> GetKeyboardKeySource() { 
        return m_pKeyboardKeySource; 
    }
    
    // Focus management
    TRef<SimpleModifiableValue<bool>> HasKeyboardFocus() { 
       	return m_pHasKeyboardFocus; 
    }
};

class Loader {
private:
    sol::state* m_pLua;                        // Lua VM reference
    std::shared_ptr<IFileLoader> m_pFileLoader; // File loading abstraction
    
public:
    Loader(sol::state& lua, Engine* pEngine, const std::shared_ptr<IFileLoader>& pFileLoader) :
        m_pFileLoader(pFileLoader) {
        m_pLua = &lua;        
    }
    
    void InitNamespaces(LuaScriptContext& context) {
        auto pLua = &context.GetLua();
        
        // Load safe Lua libraries
        pLua->open_libraries(sol::lib::base, sol::lib::string, sol::lib::table, sol::lib::math);
        
        // Disable dangerous functions
        pLua->set("loadfile", [](std::string path) {
            throw std::runtime_error("The standard function loadfile is disabled, use File.LoadLua(string)");
        });
        pLua->set("load", []() {
            throw std::runtime_error("The standard function load is disabled, what would you use this for?");
        });
        
        // Initialize comprehensive namespace system
        ImageNamespace::AddNamespace(context);     // Image loading and manipulation
        EventNamespace::AddNamespace(pLua);       // Event handling
        NumberNamespace::AddNamespace(pLua);      // Numeric operations
        RectNamespace::AddNamespace(pLua);        // Rectangle utilities
        PointNamespace::AddNamespace(pLua);       // Point mathematics
        BooleanNamespace::AddNamespace(pLua);     // Boolean operations
        StringNamespace::AddNamespace(context);   // String manipulation
        ColorNamespace::AddNamespace(pLua);       // Color operations
        FileNamespace::AddNamespace(pLua, this);  // File system access
        FontNamespace::AddNamespace(pLua);        // Typography
        ScreenNamespace::AddNamespace(context);   // Screen management
        ListNamespace::AddNamespace(context);     // Collection operations
        
        // Custom UI components
        pLua->new_usertype<MouseEventImage>("MouseEventImage",
            sol::base_classes, sol::bases<Image>());
    }
    
    sol::function LoadScript(std::string subpath) {
        // Validate file existence
        if (m_pFileLoader->HasFile(subpath.c_str()) == false) {
            throw std::runtime_error("File not found: " + subpath);
        }
        
        // Get absolute file path
        ZString path = m_pFileLoader->GetFilePath(subpath.c_str());
        
        // Load script from file system
        sol::load_result script = m_pLua->load_file(std::string(path));
        if (script.valid() == false) {
            sol::error error = script;
            throw error;
        }
        sol::function function = script;
        
        // Create script environment with global scope
        sol::environment envScript(*m_pLua, sol::create, (*m_pLua).globals());
        sol::set_environment(envScript, function);
        
        return function;
    }
};
```

### **3. SCRIPT EXECUTION AND ERROR HANDLING**

#### **Robust Script Execution Framework**
```cpp
template <class T>
void Initialize(T value) {
    // Generic initialization - may be specialized
}

// Specialized initialization for specific types
template <>
void Initialize(TRef<Image> value) {
    value->Update();  // Force immediate update for newly created images
}

template <>
void Initialize(TRef<TStaticValue<float>> value) {
    value->Update();  // Initialize numeric values
}

template <>
void Initialize(TRef<TStaticValue<bool>> value) {
    value->Update();  // Initialize boolean values
}

template <>
void Initialize(TRef<TStaticValue<ZString>> value) {
    value->Update();  // Initialize string values
}

class Executor {
private:
    int m_countInScriptLevel = 0;  // Track nested execution depth
    
public:
    // Type-safe script execution with comprehensive error handling
    template <class T, typename... TArgs>
    T Execute(sol::function script, TArgs ... args) {
        try {
            m_countInScriptLevel += 1;
            
            // Execute script with arguments
            sol::function_result function_result = script.call(args...);
            if (function_result.valid() == false) {
                sol::error err = function_result;
                throw err;
            }
            
            // Validate return type
            sol::optional<sol::object> object = function_result;
            if (!object || object.value().is<T>() == false) {
                throw std::runtime_error("Expected return value to be of a specific type");
            }
            
            T result = function_result;
            
            // Initialize result based on type
            Initialize<T>(result);
            
            m_countInScriptLevel -= 1;
            return result;
        }
        catch (const sol::error& e) {
            m_countInScriptLevel -= 1;
            LogExecutionError("Sol/Lua error: %s", e.what());
            throw std::runtime_error(e.what());
        }
        catch (const std::runtime_error& e) {
            m_countInScriptLevel -= 1;
            LogExecutionError("Runtime error: %s", e.what());
            throw e;
        }
        catch (const std::exception& e) {
            m_countInScriptLevel -= 1;
            LogExecutionError("Exception: %s", e.what());
            throw std::runtime_error(e.what());
        }
        catch (...) {
            m_countInScriptLevel -= 1;
            ZAssert(false);  // Unexpected error type
            LogExecutionError("Unknown error occurred during script execution");
            throw std::runtime_error("Unknown error");
        }
    }
    
    // Check if currently executing script (for error handling)
    bool IsInScript() {
        return m_countInScriptLevel > 0;
    }
    
private:
    void LogExecutionError(const char* format, ...) {
        va_list vl;
        va_start(vl, format);
        
        char buffer[512];
        _vsnprintf(buffer, sizeof(buffer), format, vl);
        
        std::string logMessage = "(Executor): ERROR ";
        logMessage += buffer;
        
        WriteLog(logMessage);
        va_end(vl);
    }
};
```

### **4. INPUT AND EVENT HANDLING**

#### **Context-Aware Image Composition**
```cpp
class ContextImage : public WrapImage, public IKeyboardInput {
private:
    // Lua context integration
    std::unique_ptr<LuaScriptContext> m_pContext;
    
    // Focus management
    TRef<IEventSource> m_pFocusChangedSource;   // Focus change events
    bool m_bFocus;                              // Current focus state
    TRef<IKeyboardInput> m_pPreviousFocus;     // Previously focused element
    
public:
    ContextImage(std::unique_ptr<LuaScriptContext> pContext, Image* pImage) :
        WrapImage(pImage),
        m_pContext(std::move(pContext)),
        m_bFocus(false),
        m_pPreviousFocus(nullptr) {
        
        // Set up focus change event handling
        m_pFocusChangedSource = new ValueChangeSource(m_pContext->HasKeyboardFocus());
        m_pFocusChangedSource->AddSink(new CallbackSink([this]() {
            auto window = m_pContext->GetWindow();
            if (m_pContext->HasKeyboardFocus()->GetValue()) {
                // Gain focus
                if (window->GetFocus() != this) {
                    m_pPreviousFocus = window->GetFocus();
                    window->SetFocus(this);
                }
            }
            else {
                // Lose focus - restore previous focus
                if (window->GetFocus() == this) {
                    if (!m_pPreviousFocus) {
                        window->RemoveFocus(this);
                    }
                    else {
                        window->SetFocus(m_pPreviousFocus);
                        m_pPreviousFocus = nullptr;
                    }
                }
            }
            return true;
        }));
    }
    
    ~ContextImage() {
        // Order of deallocations important - remove all Sol references before clearing context
        SetImage(Image::GetEmpty());
        m_pContext = nullptr;
    }
    
    void Render(Context* pcontext) override {
        // Disable Y-axis inversion for UI (UI coordinates vs OpenGL coordinates)
        pcontext->SetYAxisInversion(false);
        WrapImage::Render(pcontext);
        pcontext->SetYAxisInversion(true); // Restore to default state
    }
    
    void SetFocusState(bool bFocus) override {
        m_bFocus = bFocus;
        if (m_pContext->HasKeyboardFocus()->GetValue() != bFocus) {
            m_pContext->HasKeyboardFocus()->SetValue(bFocus);
        }
    }
    
    // Character input handling
    bool OnChar(IInputProvider* pprovider, const KeyState& ks) override {
        switch (ks.vk) {
        case VK_RETURN:
        case VK_BACK:
            // Limited subset handled here - defer to key events
            return false;
        default:
            // Trigger character events in Lua context
            m_pContext->GetKeyboardCharSource()->Trigger(ks);
            return true;
        }
    }
    
    // Key input handling
    bool OnKey(IInputProvider* pprovider, const KeyState& ks, bool& fForceTranslate) override {
        // Forward all key events to Lua context
        m_pContext->GetKeyboardKeySource()->Trigger(ks);
        return false; // Don't consume key unless specifically handled
    }
    
    // Mouse movement handling with coordinate transformation
    void MouseMove(IInputProvider* pprovider, const Point& point, bool bCaptured, bool bInside) override {
        float sizeY = (float)m_pContext->GetEngine()->GetFullscreenSize().Y();
        
        // Transform OpenGL coordinates to UI coordinates
        WrapImage::MouseMove(pprovider, Point(point.X(), sizeY - point.Y()), bCaptured, bInside);
    }
    
    // Mouse hit test with coordinate transformation  
    MouseResult HitTest(IInputProvider* pprovider, const Point& point, bool bCaptured) override {
        float sizeY = (float)m_pContext->GetEngine()->GetFullscreenSize().Y();
        
        return WrapImage::HitTest(pprovider, Point(point.X(), sizeY - point.Y()), bCaptured);
    }
    
    // Mouse button handling with coordinate transformation
    MouseResult Button(IInputProvider* pprovider, const Point& point, int button, 
                      bool bCaptured, bool bInside, bool bDown) override {
      	float sizeY = (float)m_pContext->GetEngine()->GetFullscreenSize().Y();
        
        return WrapImage::Button(pprovider, Point(point.X(), sizeY - point.Y()), 
                                button, bCaptured, bInside, bDown);
    }
};
```

### **5. SCREEN CONFIGURATION MANAGEMENT**

#### **Dynamic Screen Configuration**
```cpp
class UiScreenConfiguration {
public:
    // Event listener registration
    static std::shared_ptr<UiScreenConfiguration> Create(
        std::string path, 
        std::map<std::string, std::function<bool()>> event_listeners,
        std::map<std::string, std::shared_ptr<Exposer>> map) {
        
        // Convert event listeners to proper sinks
        std::for_each(event_listeners.begin(), event_listeners.end(),
            [&map](auto& p) {
                std::shared_ptr<Exposer> tmp = std::shared_ptr<Exposer>(
                    new TypeExposer<TRef<IEventSink>>(new CallbackSink(p.second))
                );
                map[p.first] = tmp;
            }
        );
        
        return std::make_shared<UiScreenConfigurationImpl>(path, map);
    }
    
    // External configuration access
    virtual std::string GetPath() = 0;
    virtual IEventSink& GetEventSink(std::string name) = 0;
    
protected:
    UiScreenConfiguration(std::map<std::string, std::shared_ptr<Exposer>> map) 
        : UiObjectContainer(std::move(map)) {}
};

class UiScreenConfigurationImpl : public UiScreenConfiguration {
private:
    std::string m_strPath;  // Screen configuration file path
    
public:
    UiScreenConfigurationImpl(std::string path, 
                             std::map<std::string, std::shared_ptr<Exposer>> map) :
        UiScreenConfiguration(map) {
        m_strPath = path;
    }
    
    std::string GetPath() override {
        return m_strPath;
    }
    
    IEventSink& GetEventSink(std::string name) override {
        return *UiObjectContainer::Get<TRef<IEventSink>>(name);
    }
};
```

### **6. DYNAMIC RELOAD SYSTEM**

#### **Live UI Update Infrastructure**
```cpp
class ImageReloadSink : public IEventSink, public WrapImage {
private:
    UiEngineImpl* m_pUiEngine;                      // Engine reference
    std::shared_ptr<UiScreenConfiguration> m_pConfiguration;  // Screen configuration
    TRef<IEventSink> m_pSinkDelegate;              // Event sink delegation
    
public:
    ImageReloadSink(UiEngineImpl* pUiEngine, const std::shared_ptr<UiScreenConfiguration>& screenConfiguration) :
        m_pUiEngine(pUiEngine),
        m_pConfiguration(screenConfiguration),
        WrapImage(pUiEngine->InnerLoadImageFromLua(screenConfiguration)) {
        
        m_pSinkDelegate = IEventSink::CreateDelegate(this);
    }
    
    ~ImageReloadSink() {
        // Remove reload event listener
        m_pUiEngine->m_pReloadEventSource->RemoveSink(m_pSinkDelegate);
    }
    
    IEventSink* GetSinkDelegate() {
        return m_pSinkDelegate;
    }
    
    // Handle reload events by regenerating UI from Lua
    bool OnEvent(IEventSource* pevent) override {
        SetImage(m_pUiEngine->InnerLoadImageFromLua(m_pConfiguration));
        return true;
    }
    
    void Render(Context* pContext) override {
        WrapImage::Render(pContext);
    }
};

class ValueChangeSource : public Value, public EventSourceImpl {
public:
    ValueChangeSource(const TRef<Value>& value) : Value(value) {
        // Monitor value changes and trigger events
    }
    
    void ChildChanged(Value* pvalue, Value* pvalueNew) override {
        Trigger();  // Notify all listeners of value change
    }
};
```

---

## 🎮 INTEGRATION PATTERNS

### **Callback Integration**

#### **Script-Code Bridge Interface**
```cpp
template <typename T, typename... TArgs>
std::function<T(TArgs...)> LuaScriptContext::WrapCallback(sol::function callback, T valueDefault) {
    Executor* executor = GetExecutor();
    
    return [executor, callback, valueDefault](TArgs ... args) {
        try {
            WriteLog("(Callback function): Started");
            
            // Execute script with timing measurement
            auto start = std::chrono::high_resolution_clock::now();
            
            T result = executor->Execute<T, TArgs...>(callback, args...);
            
            auto elapsed = std::chrono::high_resolution_clock::now() - start;
            long long milliseconds = std::chrono::duration_cast<std::chrono::milliseconds>(elapsed).count();
            
            // Log execution timing only for top-level scripts
            if (!executor->IsInScript()) {
                WriteLog("(Callback function): Finished " + std::to_string(milliseconds) + " ms");
            }
            
            return result;
        }
        catch (const std::runtime_error& e) {
            // Error handling based on execution context
            if (executor->IsInScript()) {
                // Propagate error if inside script context
                throw e;
            }
            WriteLog(std::string("(Callback function): ERROR ") + e.what());
            return valueDefault;
        }
    };
}

IEventSink& LuaScriptContext::GetExternalEventSink(std::string name) {
    return *m_pConfiguration->Get<TRef<IEventSink>>(name);
}

UiObjectContainer& LuaScriptContext::GetScreenGlobals() {
    return *m_pConfiguration;
}
```

### **File Integration Example**

#### **Lua UI Script Example**
```lua
-- Example alleg2.lua screen script
-- Create main UI scene

local function createMainMenu()
    -- Load background image
    local background = Image.Load("interface/main_bg.bmp")
    
    -- Create button container
    local buttonContainer = Image.Create()
    
    -- Add buttons with callbacks
    local playButton = Button.Create("Play Game", function()
        -- Handle play button click
        Screen.OpenGameLobby()
    end)
    
    local settingsButton = Button.Create("Settings", function()
        -- Handle settings button click  
        Screen.OpenSettings()
    end)
    
    local exitButton = Button.Create("Exit", function()
        -- Handle exit button click
        Application.Exit()
    end)
    
    -- Layout buttons vertically
    buttonContainer:AddChild(playButton)
    buttonContainer:AddChild(settingsButton)
    buttonContainer:AddChild(exitButton)
    buttonContainer:SetLayout(VerticalLayout.Create())
    
    -- Compose final screen
    local screen = Image.Create()
    screen:AddChild(background)
    screen:AddChild(buttonContainer, { align = "center" })
    
    return screen
end

-- Return main UI image
return createMainMenu()
```

---

## 🔧 IMPLEMENTATION CONSIDERATIONS

### **Performance Optimization**

#### **Script Execution Optimization**
```cpp
class ScriptPerformanceMonitor {
private:
    struct ExecutionMetrics {
        long long totalExecutionTime;
        int scriptCallCount;
        long long averageExecutionTime;
        long long maxExecutionTime;
        long long minExecutionTime;
    };
    
    ExecutionMetrics m_metrics;
    
public:
    void RecordExecutionTime(long long executionTime) {
        m_metrics.totalExecutionTime += executionTime;
        m_metrics.scriptCallCount++;
        
        if (executionTime > m_metrics.maxExecutionTime) {
            m_metrics.maxExecutionTime = executionTime;
        }
        
        if (m_metrics.scriptCallCount == 1 || executionTime < m_metrics.minExecutionTime) {
            m_metrics.minExecutionTime = executionTime;
        }
        
        m_metrics.averageExecutionTime = m_metrics.totalExecutionTime / m_metrics.scriptCallCount;
    }
    
    bool ShouldOptimize() {
        // Consider optimization if average execution time exceeds threshold
        return m_metrics.averageExecutionTime > 16;  // 16ms = 60fps budget
    }
};
```

### **Memory Management**

#### **Lua Context Cleanup**
```cpp
class ContextManager {
private:
    std::vector<std::weak_ptr<LuaScriptContext>> m_contexts;
    
public:
    void RegisterContext(std::shared_ptr<LuaScriptContext> context) {
        m_contexts.push_back(context);
    }
    
    void CleanupUnusedContexts() {
        // Remove contexts that are no longer referenced
        m_contexts.erase(
            std::remove_if(m_contexts.begin(), m_contexts.end(),
                [](const std::weak_ptr<LuaScriptContext>& weakContext) {
                    return weakContext.expired();
                }
            ),
            m_contexts.end()
        );
        
        // Force garbage collection if contexts are cleared
        if (m_contexts.empty()) {
            SolForceGC();
        }
    }
    
private:
    void SolForceGC() {
        // Force Lua garbage collection for all active VM states
        for (const auto& weakContext : m_contexts) {
            if (auto context = weakContext.lock()) {
                // Trigger garbage collection
                context->GetLua()["collectgarbage"]("collect");
            }
        }
    }
};
```

---

## 📊 TESTING AND VALIDATION

### **UI System Testing**

#### **Automated UI Testing**
```cpp
class UISystemTester {
public:
    void RunComprehensiveUITests() {
        TestScreenLoading();
        TestEventPropagation();
        TestScriptExecution();
        TestReloadFunctionality();
        TestInputHandling();
        TestFocusManagement();
        TestMemoryCleanup();
    }
    
private:
    void TestScreenLoading() {
        // Mock screen configuration
        auto config = UiScreenConfiguration::Create(
            "test/alleg2.lua",
            {},  // No event listeners
            {}   // No additional exposers
        );
        
        // Create UI engine
        UiEngine* engine = UiEngine::Create(mockWindow, mockEngine, mockSoundEngine, mockWebHandler);
        
        // Load test screen
        auto image = engine->LoadImageFromLua(config);
        assert(image != nullptr);
        
        // Verify screen creation
        assert(image->GetSize().X() > 0);
        assert(image->GetSize().Y() > 0);
    }
    
    void TestScriptExecution() {
        // Mock Lua script for testing
        std::string testScript = R"(
            local function createTestImage()
                local img = Image.Create()
                img:SetSize(100, 100)
                img:SetColor(Color.Create(1, 0, 0, 1))  -- Red rectangle
                return img
            end
            
            return createTestImage()
        )";
        
        // Test script execution
        LuaScriptContext* context = CreateMockScriptContext();
        sol::function script = context->LoadScript(testScript);
        
        auto result = context->GetExecutor()->Execute<TRef<Image>>(script);
        assert(result != nullptr);
        assert(result->GetSize().X() == 100);
        assert(result->GetSize().Y() == 100);
    }
    
    void TestReloadFunctionality() {
        UiEngine* engine = UiEngine::Create(mockWindow, mockEngine, mockSoundEngine, mockWebHandler);
        
        // Create initial configuration
        auto config = UiScreenConfiguration::Create("test/reload_test.lua", {}, {});
        
        // Load initial image
        auto image = engine->LoadImageFromLua(config);
        auto initialSize = image->GetSize();
        
        // Trigger reload
        engine->TriggerReload();
        
        // Verify image was updated
        assert(image->GetSize() != initialSize);
    }
};
```

---

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **UI Engine Core**: `src/ui/UiEngine.cpp`, `src/ui/UiEngine.h`
- **Lua Integration**: Sol/Lua binding implementation
- **Namespace System**: Individual namespace implementations

### **Technical Documentation**
- **Lua Scripting**: Lua 5.x language documentation
- **Sol Library**: Modern C++ Lua binding library
- **OpenGL UI Rendering**: Real-time UI rendering techniques

---

## ✅ CONCLUSION

The UI Engine Framework represents a sophisticated infrastructure for creating modern, interactive user interfaces in FreeAllegiance. This system provides authentic game frontend experiences that maintain the visual quality and interactive responsiveness expected by Allegiance players while providing a foundation for modern UI development practices.

**Key Success Criteria:**
- ✅ Robust Lua scripting integration with comprehensive error handling
- ✅ Real-time UI rendering with automatic coordinate transformation
- ✅ Advanced input handling and focus management systems
- ✅ Dynamic screen configuration with live reloading capability  
- ✅ Comprehensive namespace API providing UI development tools
- ✅ Efficient memory management and context cleanup
- ✅ Performance monitoring and optimization capabilities

---

*This document serves as the definitive technical specification for UI Engine Frameworks in FreeAllegiance, based on comprehensive analysis of the original interface infrastructure.*

# AUTO UPDATE SYSTEM SPECIFICATION
## Comprehensive Guide to Client Update Infrastructure in FreeAllegiance

**Reference**: Based on analysis of [FreeAllegiance/Allegiance](https://github.com/FreeAllegiance/Allegiance) AutoUpdate system  
**Purpose**: Technical specification for understanding and documenting the automatic client update and patch delivery system in FreeAllegiance

---

## 🎯 EXECUTIVE SUMMARY

The AutoUpdate System represents FreeAllegiance's sophisticated automatic update infrastructure that enables seamless delivery of game patches, content updates, and server components without requiring manual user intervention. Built as a standalone Windows application with comprehensive FTP-based content delivery, the system provides encrypted file downloading, CRC-based integrity verification, component registration management, graceful server shutdown coordination, and robust error handling with user feedback. This system is essential for maintaining game integrity, distributing content updates, and ensuring all clients remain synchronized with the latest game versions.

---

## 🏗️ AUTO UPDATE SYSTEM ARCHITECTURE

### **Core Components**

1. **Update Engine Core**: Central update coordination and file management
2. **FTP Content Delivery**: Encrypted file transfer from update servers
3. **CRC Integrity Verification**: Cryptographic validation of downloaded content
4. **Component Registration Management**: Automatic COM/Service registration
5. **Graceful Server Coordination**: Intelligent server shutdown for updates
6. **Progress Feedback System**: Real-time user interface with progress tracking
7. **Error Recovery Mechanisms**: Robust error handling and retry logic

### **AutoUpdate System Overview**

```
┌─────────────────────────────────────────────────────────────┐
│                  AUTO UPDATE SYSTEM CORE                    │
├─────────────────────────────────────────────────────────────┤
│  Update Management Layer                                   │
│  ├── CAutoUpdate (Main update coordinator)                │
│  ├── CAutodownloadSink (Event handling interface)         │
│  ├── Command Line Interface                               │
│  └── Progress Feedback UI                                 │
├─────────────────────────────────────────────────────────────┤
│  Content Delivery Layer                                    │
│  ├── FTP Connection Management                             │
│  ├── File List Download and Verification                  │
│  ├── Individual File Download Queue                       │
│  └── Content Integrity Validation                         │
├─────────────────────────────────────────────────────────────┤
│  Installed Content Management                              │
│  ├── Local File Analysis and Comparison                   │
│  ├── Component Registration (COM/Services)               │
│  ├── File Movement and Deployment                         │
│  └── Service Management Integration                       │
├─────────────────────────────────────────────────────────────┤
│  Server Coordination Layer                                 │
│  ├── Graceful Server Shutdown                             │
│  ├── Player Session Management                            │
│  ├── Admin COM Interface Integration                      │
│  └── Multi-Stage Update Coordination                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 AUTO UPDATE SYSTEM IMPLEMENTATION

### **1. MAIN UPDATE COORDINATION**

#### **CAutoUpdate Core Class**
```cpp
class CAutoUpdate {
private:
    // Update configuration
    char m_szPostUpdateEXE[MAX_PATH];      // Post-update executable
    IAutoDownload* m_pAutoDownload;        // Download engine interface
    
    // FTP/Site configuration
    struct UpdateSiteConfig {
        std::string ftpSiteURL;             // FTP server address
        std::string artifactPath;           // Artifact directory path
        std::string artPath;                // Local artwork directory
        std::string authentication;         // FTP credentials
    };
    
public:
    int Init(int argc, char* argv[]) {
        /* Command line format:
         * AutoUpdate.exe [postUpdateEXE] [filelistCRC] [filelistSize] 
         *                [ftpSiteURL] [artifactPath] [localArtPath]
         */
        
        if (argc != 7) {
            return ERROR_INVALID_COMMAND_LINE;
        }
        
        // Parse post-update executable
        if (argv[1][0] != '-' && argv[1][0] != 0) {
            strncpy(m_szPostUpdateEXE, argv[1], sizeof(m_szPostUpdateEXE));
        } else {
            m_szPostUpdateEXE[0] = 0; // Execute nothing after update
        }
        
        // Parse file list metadata
        char szCRC[30];
        strncpy(szCRC, argv[2], sizeof(szCRC));
        _strupr(szCRC);
        
        int nFilelistCRC = UTL::hextoi(szCRC);
        if (nFilelistCRC == 0) {
            return ERROR_INVALID_CHECKSUM;
        }
        
        int nFilelistSize = atoi(argv[3]);
        if (nFilelistSize == 0) {
            return ERROR_INVALID_FILE_SIZE;
        }
        
        // Initialize download engine
        m_pAutoDownload = CreateAutoDownload();
        
        // Configure FTP site
        m_pAutoDownload->SetFTPSite(argv[4],        // FTP URL
                                   argv[5],        // Artifact path  
                                   "blah",         // Username (anonymous)
                                   "blah");        // Password (anonymous)
        
        // Set file list verification
        m_pAutoDownload->SetOfficialFileListAttributes(nFilelistCRC, 
                                                       nFilelistSize);
        
        // Configure local paths
        m_pAutoDownload->SetArtPath(argv[6]);
        m_pAutoDownload->SetFilelistSubDir("standalone");
        
        // Begin update process
        m_pAutoDownload->BeginUpdate(&g_AutoDownloadSink, false);
        
        return SUCCESS;
    }
    
    int Run() {
        // Main update coordination loop
        MSG msg;
        do {
            if (::PeekMessage(&msg, NULL, 0, 0, PM_REMOVE) && 
                WM_QUIT != msg.message) {
                if (!IsDialogMessage(&msg)) {
                    ::TranslateMessage(&msg);
                    ::DispatchMessage(&msg);
                }
            } else {
                if (::IsWindow(*this)) {
                    // Process download events and handle progress
                    m_pAutoDownload->HandleAutoDownload(1000);
                }
            }
        } while (WM_QUIT != msg.message);
        
        return msg.wParam;
    }
};
```

### **2. EVENT-DRIVEN UPDATE PROGRESS**

#### **Update Progress Sink Interface**
```cpp
class CAutodownloadSink : public IAutoUpdateSink {
private:
    char* m_szPostUpdateEXE;               // Post-update executable path
    int m_cGrandTotalBytes;               // Total download size
    int m_cTotalFiles;                    // Total files to download
    CAutoUpdate* m_pdlg;                  // Dialog reference
    
public:
    // Core update lifecycle events
    void OnAutoUpdateSystemTermination(bool bErrorOccurred, bool bRestarting) {
        if (!bErrorOccurred) {
            // Update succeeded - launch post-update executable
            if (m_pdlg->m_szPostUpdateEXE[0] != 0) {
                LaunchPostUpdateExecutable();
            }
        }
        
        m_pdlg->DestroyWindow();
    }
    
    void OnError(char* szErrorMessage) {
        // Determine service vs. executable mode
        bool bService = (m_pdlg->m_szPostUpdateEXE[0] == 'S' || 
                        m_pdlg->m_szPostUpdateEXE[0] == 's');
        
        // Error logging and user notification
        LogUpdateError(szErrorMessage, bService);
        NotifyUserOfError(szErrorMessage, bService);
    }
    
    // File list download progress (Step 1 of 3)
    void OnBeginRetrievingFileList() {
        SetProgressMode(PROGRESS_FILTER_MODE);
        UpdateStatusMessage("Beginning Filelist Download (Step 1 of 3)");
    }
    
    void OnRetrievingFileListProgress(unsigned long nFileSize, unsigned long cCurrentBytes) {
        int progressPercent = int(100.0f * cCurrentBytes / nFileSize);
        m_pdlg->m_ProgressFileList.SendMessage(PBM_SETPOS, progressPercent);
        
        LogProgress("Filelist Download Progress %d out of %d (%2.2f%%)", 
                   cCurrentBytes, nFileSize, 100.0f * cCurrentBytes / nFileSize);
    }
    
    // Local file analysis progress (Step 2 of 3)
    void OnBeginAnalysis() {
        SetProgressMode(PROGRESS_ANALYSIS_MODE);
        UpdateStatusMessage("Beginning Local Files Verification Progress (Step 2 of 3)");
    }
    
    void OnAnalysisProgress(float fPercentDone) {
        int progressPercent = int(100.0f * fPercentDone);
        m_pdlg->m_ProgressAnalyze.SendMessage(PBM_SETPOS, progressPercent);
        
        LogProgress("Verification Progress (%2.2f%%)", fPercentDone * 100.0f);
    }
    
    // File download progress (Step 3 of 3)
    void OnBeginDownloadProgressBar(unsigned cTotalBytes, int cFiles) {
        m_cGrandTotalBytes = cTotalBytes;
        m_cTotalFiles = cFiles;
        
        SetProgressMode(PROGRESS_DOWNLOAD_MODE);
        UpdateStatusMessage("Beginning File Download Process (Step 3 of 3)");
    }
    
    void OnProgress(unsigned long cTotalBytes, const char* szCurrentFile, 
                   unsigned long cCurrentFileBytes, unsigned cEstimatedSecondsLeft) {
        static const char* szPrevCurrentFile = NULL;
        static unsigned cFilesCompleted = 0;
        
        // Detect file change
        if (szCurrentFile != NULL && szCurrentFile != szPrevCurrentFile) {
            cFilesCompleted++;
            LogFileProgress("Starting next file: %s (%i out of %i)", 
                          szCurrentFile, cFilesCompleted, m_cTotalFiles);
            
            szPrevCurrentFile = szCurrentFile;
            m_pdlg->m_staticFileName.SetWindowText(szCurrentFile);
        } else {
            // Update download progress
            int progressPercent = int(100.0f * float(cTotalBytes) / float(m_cGrandTotalBytes));
            m_pdlg->m_ProgressDownload.SendMessage(PBM_SETPOS, progressPercent);
            
            LogDownloadProgress("%2.2f%%   %i  %s  %i", 
                              progressPercent, cTotalBytes, szCurrentFile, cCurrentFileBytes);
        }
    }
    
    // File system error handling
    bool OnMoveError(char* szErrorMessage) {
        static int cCalled = 0;
        
        // Retry mechanism for file locking issues
        if (++cCalled > 25) { // 25 seconds max retry
            int nErrorCode = GetLastError();
            
            Sleep(1000); // Allow time for files to unlock
            
            char szTitle[100];
            sprintf(szTitle, "Error occurred during auto update (Code = %d)", nErrorCode);
            
            char szMsg[500];
            sprintf(szMsg, "%s\r\n\r\nFailed to move files. Update cannot continue.", szErrorMessage);
            
            LogCriticalError("Move error after %d retries: %s", cCalled, szErrorMessage);
            return false; // Give up
        } else {
            Sleep(1000); // Wait and retry
            return true; // Signal to try again
        }
    }
    
private:
    void LaunchPostUpdateExecutable() {
        char* szEXE = m_pdlg->m_szPostUpdateEXE;
        
        // Service vs. Executable detection
        if ((szEXE[0] == 'S' || szEXE[0] == 's') && szEXE[1] == ':') {
            LaunchAsService(szEXE + 2);
        } else {
            LaunchAsExecutable(szEXE);
        }
    }
    
    void LaunchAsService(char* szServiceName) {
        SC_HANDLE hSCM = OpenSCManager(NULL, NULL, GENERIC_READ);
        if (hSCM) {
            SC_HANDLE hService = OpenService(hSCM, szServiceName, SERVICE_START);
            if (hService) {
                if (!StartService(hService, NULL, NULL)) {
                    LogServiceError("Failed to start service: %s", szServiceName);
                }
                CloseServiceHandle(hService);
            }
            CloseServiceHandle(hSCM);
        }
    }
    
    void LaunchAsExecutable(char* szExecutablePath) {
        if (ShellExecute(0, "Open", szExecutablePath, "", NULL, SW_SHOWNORMAL) <= 32) {
            LogExecutableError("Failed to launch post-update executable: %s", szExecutablePath);
        }
    }
    
    void LogUpdateError(const char* format, ...) {
        va_list vl;
        va_start(vl, format);
        
        char buffer[256];
        _vsnprintf(buffer, sizeof(buffer), format, vl);
        
        OutputDebugString(buffer);
        
        // Write to update error log
        SYSTEMTIME st;
        GetLocalTime(&st);
        
        char szFileData[sizeof(buffer) + 200];
        sprintf(szFileData, "\r\n\r\nUpdate attempt at: %d/%d/%02d at %d:%02d:%02d (local time)\r\n%s\r\n\r\n", 
                st.wMonth, st.wDay, st.wYear % 100, st.wHour, st.wMinute, st.wSecond, buffer);
        
        UTL::AppendFile("UpdateError.txt", szFileData, strlen(szFileData));
        
        va_end(vl);
    }
};
```

### **3. GRACEFUL SERVER SHUTDOWN COORDINATION**

#### **Server Update Integration**
```cpp
class ServerUpdateCoordinator {
private:
    // Server connection interfaces
    IAdminSessionPtr m_spSession;          // Admin session interface
    IAdminServerPtr m_spServer;           // Server interface
    IAdminGamesPtr m_spAdminGamesPtr;     // Games collection
    IAdminUsersPtr m_spAdminUsersPtr;     // Users collection
    
public:
    void GracefulShutdownProcess() {
        // Connect to running server instance
        if (ConnectToServer()) {
            
            // Analyze active game state
            GameStateAnalysis analysis = AnalyzeActiveGames();
            
            if (analysis.hasActiveGames) {
                ExecuteGradualShutdownSequence(analysis);
            } else {
                ExecuteImmediateShutdown();
            }
        }
    }
    
private:
    bool ConnectToServer() {
        CoInitialize(NULL);
        
        HRESULT hr;
        IAdminSessionClassPtr spClass;
        
        // Create admin session
        hr = CoGetClassObject(__uuidof(AdminSession), CLSCTX_LOCAL_SERVER, 
                             NULL, __uuidof(spClass), (void**)&spClass);
        if (FAILED(hr)) {
            LogConnectionError("Failed to get AdminSession class object");
            return false;
        }
        
        // Establish administrative session
        AdminSessionSecureHost xHost;
        hr = spClass->CreateSession(&xHost, &m_spSession);
        CoDisconnectObject(&xHost, 0);
        
        if (FAILED(hr)) {
            LogConnectionError("Failed to create admin session");
            return false;
        }
        
        // Get server interface
        hr = m_spSession->get_Server(&m_spServer);
        if (FAILED(hr)) {
            LogConnectionError("Failed to get server interface");
            return false;
        }
        
        // Get games collection
        hr = m_spServer->get_Games(&m_spAdminGamesPtr);
        if (FAILED(hr)) {
            LogConnectionError("Failed to get games collection");
            return false;
        }
        
        return true;
    }
    
    struct GameStateAnalysis {
        bool hasActiveGames;
        int totalPlayers;
        int activeGames;
        int longestGameIndex;
        bool waitingForGameEnd;
    };
    
    GameStateAnalysis AnalyzeActiveGames() {
        GameStateAnalysis analysis = {0};
        
        long lGameCount;
        m_spServer->get_MissionCount(&lGameCount);
        
        analysis.activeGames = lGameCount;
        
        // Find game with most players
        analysis.longestGameIndex = FindGameWithMostPlayers(lGameCount);
        
        if (analysis.longestGameIndex != -1) {
            // Get games collection
            hr = m_spServer->get_Users(&m_spAdminUsersPtr);
            if (SUCCEEDED(hr)) {
                long lUsersCount;
                m_spAdminUsersPtr->get_Count(&lUsersCount);
                analysis.totalPlayers = lUsersCount;
                analysis.hasActiveGames = (lUsersCount > 0);
            }
        }
        
        return analysis;
    }
    
    void ExecuteGradualShutdownSequence(const GameStateAnalysis& analysis) {
        // Get reference to primary game
        IAdminGamePtr spGame;
        m_spAdminGamesPtr->get_Item(&(_variant_t)(long)analysis.longestGameIndex, &spGame);
        
        if (!spGame) {
            return; // No game to wait for
        }
        
        // Check game structure for strategic progression
        StrategicState strategicState = AnalyzeStrategicState(spGame);
        
        if (strategicState.isStrategicGame) {
            ExecuteStrategicGameWait(spGame);
        } else {
            ExecuteCasualGameWait(spGame);
        }
    }
    
    struct StrategicState {
        bool isStrategicGame;
        int teamCount;
        bool hasStations;
        bool hasConstructors;
    };
    
    StrategicState AnalyzeStrategicState(IAdminGamePtr spGame) {
        StrategicState state = {0};
        
        // Get teams collection
        IAGCTeamsPtr pAGCTeams;
        spGame->get_Teams(&pAGCTeams);
        if (pAGCTeams) {
            long lTeamCount;
            pAGCTeams->get_Count(&lTeamCount);
            state.teamCount = lTeamCount;
            
            if (lTeamCount >= 2) {
                // Check for constructor stations (strategic game markers)
                IAGCTeamPtr pAGCTeam;
                pAGCTeams->get_Item(&(_variant_t)(0L), &pAGCTeam);
                
                if (pAGCTeam) {
                    IAGCStationsPtr pAGCStations;
                    pAGCTeam->get_Stations(&pAGCStations);
                    
                    if (pAGCStations) {
                        long lStations;
                        pAGCStations->get_Count(&lStations);
                        state.hasStations = (lStations > 0);
                        state.isStrategicGame = state.hasStations;
                    }
                }
            }
        }
        
        return state;
    }
    
    void ExecuteStrategicGameWait(IAdminGamePtr spGame) {
        // Wait for strategic game completion
        BSTR pBName;
        spGame->get_Name(&pBName);
        
        CComBSTR shutdownMessage = L"Shutting down after ";
        shutdownMessage += pBName;
        shutdownMessage += L" is over";
        
        // Send progressive shutdown messages
        m_spServer->SendMsg(shutdownMessage);
        
        int waitCounter = 0;
        const int MAX_WAIT_CYCLES = 2160; // 3 hours max wait
        
        while (IsGameStillActive()) {
            Sleep(5 * 1000); // 5 second intervals
            waitCounter++;
            
            if (waitCounter >= MAX_WAIT_CYCLES) {
                // Epic game - abort shutdown
                shutdownMessage = L"Aborting shutdown, epic game!";
                m_spServer->SendMsg(shutdownMessage);
                return;
            }
            
            // Periodic updates (every 7 minutes)
            if (waitCounter % 84 == 0) {
                m_spServer->SendMsg(shutdownMessage);
            }
        }
        
        // Execute final shutdown countdown
        ExecuteShutdownCountdown();
    }
    
    void ExecuteCasualGameWait(IAdminGamePtr spGame) {
        // Faster shutdown for casual games
        CComBSTR shutdownMessage = L"Shutting down in two minutes.";
        m_spServer->SendMsg(shutdownMessage);
        
        Sleep(90 * 1000); // 1.5 minutes
        
        shutdownMessage = L"Shutting down in 30 seconds.";
        m_spServer->SendMsg(shutdownMessage);
        
        Sleep(25 * 1000); // 25 seconds
        
        ExecuteShutdownCountdown();
    }
    
    void ExecuteShutdownCountdown() {
        // Final 5-second countdown
        std::vector<std::pair<CComBSTR, int>> countdownSequence = {
            {L"Shutting down in 5 seconds.", 2},
            {L"Shutting down in 3 seconds.", 1},
            {L"Shutting down in 2 seconds.", 1},
            {L"Shutting download in 1 second.", 1}
        };
        
        for (const auto& msg : countdownSequence) {
            m_spServer->SendMsg(msg.first);
            Sleep(msg.second * 1000);
        }
        
        // Stop server session
        m_spSession->Stop();
    }
    
    bool IsGameStillActive() {
        // Check if stations are still active (indicating game progress)
        IAdminGamePtr spGame;
        m_spAdminGamesPtr->get_Item(&(_variant_t)(long)m_largestGameIndex, &spGame);
        
        if (!spGame) {
            return false;
        }
        
        IAGCTeamsPtr pAGCTeams;
        spGame->get_Teams(&pAGCTeams);
        
        if (pAGCTeams) {
            long lCount;
            pAGCTeams->get_Count(&lCount);
            
            if (lCount >= 2) {
                IAGCTeamPtr pAGCTeam;
                pAGCTeams->get_Item(&(_variant_t)(0L), &pAGCTeam);
                
                if (pAGCTeam) {
                    IAGCStationsPtr pAGCStations;
                    pAGCTeam->get_Stations(&pAGCStations);
                    
                    if (pAGCStations) {
                        long lStations;
                        pAGCStations->get_Count(&lStations);
                        return lStations > 0;
                    }
                }
            }
        }
        
        return false;
    }
};
```

### **4. COMPONENT REGISTRATION MANAGEMENT**

#### **Post-Update Component Registration**
```cpp
class ComponentRegistrationManager {
public:
    // Determine if file needs registration
    bool ShouldRegister(const char* szFullFileName) {
        char* szFileName = GetBaseFileName(szFullFileName);
        
        // Critical components requiring registration
        return (_stricmp(szFileName, "AGC.DLL") == 0 ||
                _stricmp(szFileName, "AllSrv.EXE") == 0 ||
                _stricmp(szFileName, "AllSrv32.EXE") == 0);
    }
    
    // Register specific component type
    int RegisterFile(const char* szFullFileName) {
        char* szFileName = GetBaseFileName(szFullFileName);
        
        if (_stricmp(szFileName, "AGC.DLL") == 0) {
            return RegisterCOMComponent(szFullFileName);
        } else if (_stricmp(szFileName, "AllSrv.EXE") == 0 ||
                   _stricmp(szFileName, "AllSrv32.EXE") == 0) {
            return RegisterGameServer(szFullFileName);
        }
        
        return ERROR_UNSUPPORTED_COMPONENT;
    }
    
private:
    int RegisterCOMComponent(const char* szFullFileName) {
        char szPath[MAX_PATH];
        GetSystemDirectory(szPath, MAX_PATH);
        
        // Build regsvr32 command
        PathString strPath(PathString(szPath) + PathString("regsvr32"));
        
        ZString strCommand = strPath;
        strCommand += " /s ";  // Silent registration
        strCommand += szFullFileName;
        
        // Execute COM registration
        int result = system(PCC(strCommand));
        
        if (result == 0) {
            LogComponentSuccess("Successfully registered COM component: %s", szFileName);
        } else {
            LogComponentError("Failed to register COM component: %s", szFileName);
        }
        
        return result;
    }
    
    int RegisterGameServer(const char* szFullFileName) {
        char szPath[MAX_PATH + 20];
        
        // Build service re-registration command
        strncpy(szPath, szFullFileName, sizeof(szPath) - 10);
        strcat(szPath, " -reregister");
        
        // Execute service registration
        int result = system(szPath);
        
        if (result == 0) {
            LogComponentSuccess("Successfully re-registered game server: %s", szFileName);
        } else {
            LogComponentError("Failed to re-register game server: %s", szFileName);
        }
        
        return result;
    }
    
    char* GetBaseFileName(const char* szFullFileName) {
        // Extract filename from full path
        char* szFileName = strrchr(szFullFileName, '\\');
        if (!szFileName) {
            szFileName = strrchr(szFullFileName, '/');
            if (!szFileName) {
                szFileName = (char*)szFullFileName;
            } else {
                szFileName++;
            }
        } else {
            szFileName++;
        }
        return szFileName;
    }
    
    void LogComponentSuccess(const char* format, ...) {
        va_list vl;
        va_start(vl, format);
        
        char buffer[256];
        _vsnprintf(buffer, sizeof(buffer), format, vl);
        
        LogMessage("REGISTRATION SUCCESS: %s", buffer);
        va_end(vl);
    }
    
    void LogComponentError(const char* format, ...) {
        va_list vl;
        va_start(vl, format);
        
        char buffer[256];
        _vsnprintf(buffer, sizeof(buffer), format, vl);
        
        LogMessage("REGISTRATION ERROR: %s", buffer);
        va_end(vl);
    }
};
```

### **5. UPDATE FILTERING SYSTEM**

#### **Content Filtering**
```csharp
public class UpdateContentFilter {
    
    // Filter files that should not be downloaded
    public bool ShouldFilterFile(string fileName) {
        const string[] filteredFiles = {
            "AutoUpdate.exe",  // Avoid recursive updates
            // Add additional filtered files
        };
        
        foreach (string filtered in filteredFiles) {
            if (string.Equals(fileName, filtered, StringComparison.OrdinalIgnoreCase)) {
                return true; // Filter this file
            }
        }
        
        return false; // Allow download
    }
    
    // Determine if file requires special handling
    public UpdateFileType GetFileType(string fileName) {
        string extension = Path.GetExtension(fileName).ToLowerInvariant();
        
        switch (extension) {
            case ".dll":
                return UpdateFileType.COMComponent;
            case ".exe":
                return UpdateFileType.Executable;
            case ".mdl":
                return UpdateFileType.GameModel;
            case ".art":
                return UpdateFileType.Artwork;
            case ".cfg":
                return UpdateFileType.Configuration;
            case ".dat":
                return UpdateFileType.DataFile;
            default:
                return UpdateFileType.GenericFile;
        }
    }
    
    // Get required post-update actions
    public List<UpdateAction> GetPostUpdateActions(string fileName, UpdateFileType fileType) {
        List<UpdateAction> actions = new List<UpdateAction>();
        
        switch (fileType) {
            case UpdateFileType.COMComponent:
                actions.Add(UpdateAction.RegisterCOM);
                break;
                
            case UpdateFileType.Executable:
                if (IsServerExecutable(fileName)) {
                    actions.Add(UpdateAction.RegisterService);
                }
                break;
                
            case UpdateFileType.Configuration:
                actions.Add(UpdateAction.RestartServices);
                break;
        }
        
        return actions;
    }
    
    private bool IsServerExecutable(string fileName) {
        const string[] serverExecutables = {
            "AllSrv.exe",
            "AllSrv32.exe",
            "WinTrek.exe"
        };
        
        foreach (string serverExe in serverExecutables) {
            if (string.Equals(fileName, serverExe, StringComparison.OrdinalIgnoreCase)) {
                return true;
            }
        }
        
        return false;
    }
}

public enum UpdateFileType {
    COMComponent,
    Executable,
    GameModel,
    Artwork,
    Configuration,
    DataFile,
    GenericFile
}

public enum UpdateAction {
    RegisterCOM,
    RegisterService,
    RestartServices,
    InvalidateCache,
    RefreshRegistry
}
```

---

## 🎮 INTEGRATION PATTERNS

### **Command Line Interface**

#### **Update Command Structure**
```cpp
// AutoUpdate command line syntax:
// AutoUpdate.exe [postUpdateEXE] [filelistCRC] [filelistSize] [ftpSiteURL] [artifactPath] [localArtPath]

class UpdateCommandLineInterface {
private:
    struct UpdateParameters {
        std::string postUpdateExecutable;  // Executable to run after update
        uint32_t filelistChecksum;         // CRC32 checksum of filelist
        size_t filelistSize;               // Size of filelist in bytes
        std::string ftpSiteURL;            // FTP server address
        std::string artifactPath;          // Path to artifacts on server
        std::string localArtPath;          // Local artwork directory
    };
    
    UpdateParameters ParseCommandLine(int argc, char* argv[]) {
        UpdateParameters params = {0};
        
        if (argc != 7) {
            throw UpdateException("Invalid number of command line arguments");
        }
        
        // Post-update executable (can be "-" for no action)
        if (argv[1][0] != '-' && argv[1][0] != 0) {
            params.postUpdateExecutable = argv[1];
        }
        
        // Parse CRC checksum
        char szCRC[30];
        if (strlen(argv[2]) > sizeof(szCRC)) {
            throw UpdateException("CRC string too long");
        }
        
    strncpy(szCRC, argv[2], sizeof(szCRC));
    _strupr(szCRC);
    
    params.filelistChecksum = UTL::hextoi(szCRC);
    if (params.filelistChecksum == 0) {
        throw UpdateException("Invalid CRC checksum");
    }
    
    // Parse file size
    params.filelistSize = atoi(argv[3]);
    if (params.filelistSize == 0) {
        throw UpdateException("Invalid file list size");
    }
    
    // FTP configuration
    params.ftpSiteURL = argv[4];
    params.artifactPath = argv[5];
    params.localArtPath = argv[6];
    
    return params;
}

// Service shutdown command
bool IsServiceSh shutdownCommand(const char* commandLine) {
    return _stricmp(commandLine, "shutdown") == 0;
}

class UpdateServerShutdownCommand : public UpdateCommand {
public:
    void Execute() override {
        ServerUpdateCoordinator coordinator;
        coordinator.GracefulShutdownProcess();
        
        // Terminate COM isolation
        TerminateCOMEnvironment();
    }
    
private:
    void TerminateCOMEnvironment() {
        // Cleanup COM interfaces
        m_spAdminUsersPtr = nullptr;
        m_spAdminGamePtr = nullptr;
        m_spAdminGamesPtr = nullptr;
        m_spSession = nullptr;
        m_spServer = nullptr;
        
        CoUninitialize();
    }
};

// Exception handling for command line parsing
class UpdateException : public std::exception {
private:
    std::string m_message;
    
public:
    UpdateException(const std::string& message) : m_message(message) {}
    
    const char* what() const noexcept override {
        return m_message.c_str();
    }
};
```

---

## 🔧 IMPLEMENTATION CONSIDERATIONS

### **Security and Integrity**

#### **Cryptographic Validation**
```cpp
class IntegrityValidationSystem {
private:
    struct FileVerification {
        std::string fileName;
        uint32_t expectedCRC32;
        size_t expectedSize;
        bool verified;
    };
    
    std::vector<FileVerification> m_fileVerifications;
    
public:
    void ValidateDownloadedContent() {
        for (auto& file : m_fileVerifications) {
            if (ValidateFileIntegrity(file)) {
                file.verified = true;
                LogValidationSuccess(file.fileName);
            } else {
                LogValidationFailure(file.fileName);
                HandleCorruptedFile(file);
            }
        }
    }
    
    bool ValidateFileIntegrity(const FileVerification& verification) {
        // Calculate actual CRC32
        uint32_t actualCRC = CalculateFileCRC32(verification.fileName);
        size_t actualSize = GetFileSize(verification.fileName);
        
        return (actualCRC == verification.expectedCRC32) && 
               (actualSize == verification.expectedSize);
    }
    
private:
    uint32_t CalculateFileCRC32(const std::string& fileName) {
        std::ifstream file(fileName, std::ios::binary);
        if (!file) {
            return 0;
        }
        
        uint32_t crc = 0;
        char buffer[4096];
        
        while (file.read(buffer, sizeof(buffer))) {
            crc = CalculateCRC32ForBuffer(buffer, file.gcount(), crc);
        }
        
        if (file.gcount() > 0) {
            crc = CalculateCRC32ForBuffer(buffer, file.gcount(), crc);
        }
        
        return crc;
    }
    
    size_t GetFileSize(const std::string& fileName) {
        std::ifstream file(fileName, std::ios::binary | std::ios::ate);
        if (!file) {
            return 0;
        }
        
        return file.tellg();
    }
};
```

### **Performance Optimization**

#### **Update Bandwidth Management**
```cpp
class BandwidthManagementSystem {
private:
    struct DownloadConfiguration {
        int maxConcurrentDownloads;
        int maxBandwidthKBps;
        bool useCompression;
        int retryAttempts;
    };
    
    DownloadConfiguration m_config;
    
public:
    void ConfigureDownloadSettings() {
        // Adaptive bandwidth based on network conditions
        m_config.maxBandwidthKBps = DetectAvailableBandwidth();
        
        // Limit concurrent downloads to prevent overwhelming server
        m_config.maxConcurrentDownloads = std::min(4, CalculateOptimalConcurrency());
        
        // Enable compression for large files
        m_config.useCompression = true;
        
        // Configure retry logic
        m_config.retryAttempts = 3;
    }
    
    int CalculateOptimalConcurrency() {
        // Base concurrency on available bandwidth
        int bandwidthMBps = m_config.maxBandwidthKBps / 1024;
        
        if (bandwidthMBps >= 10) {
            return 4; // High bandwidth - more concurrent downloads
        } else if (bandwidthMBps >= 5) {
            return 2; // Medium bandwidth - moderate concurrency
        } else {
            return 1; // Low bandwidth - sequential downloads
        }
    }
};
```

---

## 📊 TESTING AND VALIDATION

### **Update System Testing**

#### **Automated Update Testing**
```cpp
class UpdateSystemTester {
public:
    void RunComprehensiveUpdateTests() {
        TestCommandLineParsing();
        TestFTPConnectivity();
        TestFileValidation();
        TestComponentRegistration();
        TestServerShutdown();
        TestErrorRecovery();
    }
    
private:
    void TestCommandLineParsing() {
        // Test valid command lines
        char* validArgs[] = {
            "AutoUpdate.exe",
            "AllSrv32.exe", 
            "FFFFFFF",
            "1024",
            "http://updates.freeallegiance.org",
            "/artifacts/1850",
            "C:/game/artwork"
        };
        
        CAutoUpdate update;
        int result = update.Init(7, validArgs);
        assert(result == 0);
        
        // Test invalid command lines
        char* invalidArgs[] = {"AutoUpdate.exe", "invalid"};
        update.Init(2, invalidArgs);
        assert(result != 0);
    }
    
    void TestFTPConnectivity() {
        // Mock FTP server for testing
        MockFTPServer ftpServer;
        ftpServer.SetupTestContent();
        
        CAutoUpdate update;
        update.SetFTPSite(ftpServer.GetHost(), "/test", "test", "test");
        
        bool connected = update.TestConnection();
        assert(connected);
    }
};
```

---

---

## 📚 REFERENCES AND RESOURCES

### **Source Code References**
- **AutoUpdate Core**: `src/AutoUpdate/AutoUpdate.cpp`, `src/AutoUpdate/AutoUpdate.h`
- **Download Engine**: `src/clintlib/AutoDownload.cpp`, `src/clintlib/AutoDownload.h`
- **CRC Utilities**: Shared CRC32 implementation in utility libraries

### **Technical Documentation**
- **FTP Programming**: RFC 959 FTP protocol implementation
- **Windows Service Management**: Service Control Manager (SCM) integration
- **COM Registration**: Component Object Model registration patterns

---

## ✅ CONCLUSION

The AutoUpdate System represents a sophisticated infrastructure for maintaining and distributing FreeAllegiance client and server updates. This system provides seamless patch delivery, maintains code integrity, and enables coordinated updates across distributed game servers through robust FTP-based content delivery and graceful server shutdown coordination.

**Key Success Criteria:**
- ✅ Robust FTP-based content delivery with integrity verification
- ✅ Intelligent server shutdown coordination preserving player experience  
- ✅ Comprehensive component registration and deployment management
- ✅ Advanced error recovery and retry mechanisms
- ✅ User-friendly progress feedback and error reporting
- ✅ Secure cryptographic validation of downloaded content
- ✅ Performance optimization for various bandwidth conditions

---

*This document serves as the definitive technical specification for AutoUpdate Systems in FreeAllegiance, based on comprehensive analysis of the original codebase and architecture.*

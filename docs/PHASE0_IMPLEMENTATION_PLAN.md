# Phase 0 Implementation Plan: DCS C-130 CNI-MU to WinWing MCDU

## Objective
Create "throw-away" probing code to discover and export CNI-MU display data from the DCS C-130J module, establishing the foundational knowledge needed for the MVP.

---

## Research Summary

### DCS Export Mechanism
- DCS provides four hook functions: `LuaExportStart`, `LuaExportStop`, `LuaExportBeforeNextFrame`, `LuaExportAfterNextFrame`
- Key discovery functions:
  - `list_cockpit_params()` - Returns all cockpit parameters
  - `list_indication(device_id)` - Returns display text for cockpit displays
  - `GetDevice(0):get_argument_value(arg_num)` - Reads specific cockpit argument values
- Export.lua location: `$HOME/Saved Games/DCS/Scripts/Export.lua`
- Cockpit argument definitions found in: `mods/aircraft/<aircraft>/Cockpit/Scripts/mainpanel_init.lua`

### WinWing MCDU Capabilities (mcdu-dotnet)
- Display: **14 rows x 24 columns** (336 cells)
- Color palette: 10 colors
- API Pattern:
  ```csharp
  using var cdu = CduFactory.ConnectLocal();
  cdu.Screen.Goto(row, col);
  cdu.Screen.Write("text");
  cdu.RefreshDisplay();
  ```
- Compositor class provides fluent interface for screen composition

### C-130 CNI-MU
- Part of the FMS (Flight Management System)
- Display format details must be discovered empirically from the DCS module
- Real aircraft specs are restricted; we'll reverse-engineer from the simulation

---

## Implementation Steps

### Step 1: Project Setup
**Goal**: Create C# solution structure for probing code

**Tasks**:
1. Create .NET 8 console application solution
2. Add `mcdu-dotnet` NuGet package dependency
3. Create basic project structure:
   ```
   src/
     DcsC130McduProbe/           # Main console app
       Program.cs
       DcsExportListener.cs      # UDP listener for DCS data
       McduWriter.cs             # Wrapper for mcdu-dotnet
   ```
4. Verify WinWing MCDU connectivity with "Hello World" test

**Acceptance Criteria**:
- Solution builds successfully
- Can write test text to physical MCDU device

---

### Step 2: DCS Export Probe Script
**Goal**: Create Lua script to discover C-130 CNI-MU data

**Tasks**:
1. Create `Export.lua` probe script that:
   - Hooks into `LuaExportAfterNextFrame`
   - Calls `list_cockpit_params()` and logs all parameters to file
   - Iterates through device IDs (0-100) calling `list_indication(n)`
   - Logs all discovered text displays
2. Create `Export.lua` installer script (copies to correct DCS location)
3. Document discovered device IDs and indication formats

**File**: `scripts/dcs/ExportProbe.lua`

```lua
-- Probe script to discover C-130 CNI-MU data
local lfs = require("lfs")
local logFile = nil
local probeInterval = 1 -- seconds
local lastProbe = 0

function LuaExportStart()
    logFile = io.open(lfs.writedir() .. "Logs/C130_Probe.log", "w")
    logFile:write("=== C-130 Probe Started ===\n")
end

function LuaExportStop()
    if logFile then logFile:close() end
end

function LuaExportAfterNextFrame()
    local now = LoGetModelTime() or 0
    if now - lastProbe < probeInterval then return end
    lastProbe = now

    -- Log cockpit params
    local params = list_cockpit_params()
    if params then
        logFile:write("\n=== Cockpit Params ===\n")
        logFile:write(params .. "\n")
    end

    -- Probe all possible indication devices
    for i = 0, 100 do
        local indication = list_indication(i)
        if indication and indication ~= "" then
            logFile:write(string.format("\n=== Indication Device %d ===\n", i))
            logFile:write(indication .. "\n")
        end
    end

    logFile:flush()
end
```

**Acceptance Criteria**:
- Script runs without errors in DCS
- Log file captures cockpit parameter data
- CNI-MU display device ID is identified

---

### Step 3: UDP Export Bridge
**Goal**: Stream discovered CNI-MU data over UDP for C# consumption

**Tasks**:
1. Modify probe script to send data via UDP (use DCS LuaSocket)
2. Define simple text protocol:
   ```
   CNI:<line_num>:<text_content>\n
   ```
3. Implement C# UDP listener to receive data
4. Log received data for validation

**Acceptance Criteria**:
- C# application receives UDP data from DCS
- Data updates at reasonable frame rate (10-30 Hz)

---

### Step 4: MCDU Display Mapping
**Goal**: Map CNI-MU data to WinWing MCDU display

**Tasks**:
1. Analyze CNI-MU display format from captured data
2. Create mapping layer between CNI-MU format and MCDU screen
3. Handle differences:
   - CNI-MU rows vs MCDU 14 rows
   - Character set translation
   - Color mapping (if applicable)
4. Implement screen update logic with debouncing

**Acceptance Criteria**:
- CNI-MU text displays correctly on physical MCDU
- Updates are smooth without flickering

---

### Step 5: Documentation and Cleanup
**Goal**: Document findings for MVP development

**Tasks**:
1. Document discovered device IDs and data formats
2. Document CNI-MU to MCDU mapping decisions
3. Note any limitations or issues discovered
4. Update CLAUDE.md with findings

**Deliverables**:
- `docs/CNI_MU_DATA_FORMAT.md` - Discovered data structure
- `docs/MCDU_MAPPING.md` - Mapping decisions and rationale

---

## Technical Architecture (Phase 0)

```
┌─────────────────┐     UDP      ┌─────────────────┐     USB      ┌─────────────────┐
│   DCS World     │  ─────────►  │  C# Console     │  ─────────►  │  WinWing MCDU   │
│   C-130J        │  Port 7778   │  Application    │  mcdu-dotnet │  Hardware       │
│                 │              │                 │              │                 │
│  Export.lua     │              │  - UDP Listener │              │  14x24 Display  │
│  (probe script) │              │  - Data Parser  │              │                 │
│                 │              │  - MCDU Writer  │              │                 │
└─────────────────┘              └─────────────────┘              └─────────────────┘
```

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| CNI-MU data not accessible via `list_indication()` | Try `list_cockpit_params()`, device-specific methods, or argument values |
| C-130J is encrypted/protected module | Test with community mod first (Anubis Hercules) |
| Display format incompatible with MCDU | Create transformation layer; may need simplified display |
| Performance issues with high-frequency updates | Implement change detection and throttling |

---

## Configuration Decisions

| Setting | Value | Rationale |
|---------|-------|-----------|
| Target Module | DCS: C-130J by Airplane Simulation Company | Official paid module in early access |
| UDP Port | 7778 | Common DCS export port, avoids conflicts |
| Connection Handling | Retry with graceful degradation | Handle both MCDU and DCS disconnections |

---

## Success Criteria for Phase 0

1. Successfully identify the device ID(s) containing CNI-MU display data
2. Extract text content from CNI-MU display in DCS
3. Display extracted text on physical WinWing MCDU
4. Document the data format and any transformations needed
5. Provide clear path forward for MVP development

---

## Next Steps After Phase 0

- Refactor probe code into production-quality implementation
- Add proper error handling and logging
- Implement configuration system
- Consider async patterns for better performance
- Prepare for eventual DCS-BIOS integration

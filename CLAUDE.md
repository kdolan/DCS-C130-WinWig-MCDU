# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This project integrates the WinWing MCDU hardware device with the DCS World C-130 module's CNI-MU (Communication Navigation Identification - Management Unit). The goal is to extract cockpit display data from the C-130 module and render it on the physical WinWing MCDU panel.

**Current Phase**: Phase 0 - Probing the C-130 module with experimental code to locate and export CNI-MU data.

**MVP Scope**: Read-only data extraction from DCS → WinWing MCDU display. No write-back to the simulator.

**Future Direction**: Once the C-130 DCS-BIOS implementation is complete, this project will migrate to use that library instead of custom export logic.

## Architecture

### Data Flow
```
DCS World C-130 Module → Export.lua → This Application → mcdu-dotnet → WinWing MCDU Hardware
```

### Key Components

1. **DCS Export Layer**: Lua scripts that hook into DCS's export mechanism to extract CNI-MU display data. Reference: `dofile(lfs.writedir() .. [[Scripts\DCS-BIOS\BIOS.lua]])` pattern from DCS-BIOS.

2. **Data Bridge**: C# application that receives exported data and translates it for the MCDU.

3. **MCDU Driver**: Uses the `mcdu-dotnet` NuGet package to write to WinWing hardware.

### mcdu-dotnet Library Usage

```csharp
using var cdu = CduFactory.ConnectLocal();

// Write to display via Screen property, then call RefreshDisplay()
// Use Compositor class for fluent interface
// LED control via Led property + RefreshLeds()
// Brightness via percentage properties (0-100) + RefreshBrightnesses()
```

NuGet: https://www.nuget.org/packages/mcdu-dotnet

## Build Commands

```bash
# Restore dependencies
dotnet restore

# Build solution
dotnet build

# Run tests
dotnet test

# Run specific test
dotnet test --filter "FullyQualifiedName~TestClassName.TestMethodName"

# Build release
dotnet build -c Release
```

## Development Principles

- **Single Responsibility**: Each class should have one reason to change
- **Clean and Maintainable**: Favor clarity over cleverness
- **Testable**: Design for testability from the start
- **Ask When Uncertain**: Pause and request direction rather than guessing

## External References

- DCS-BIOS patterns: https://github.com/DCS-Skunkworks/dcs-bios
- WinWing MCDU library: https://github.com/vradarserver/cduhub
- Aircraft modules defined in: `DCS-BIOS/lib/AircraftList.lua`

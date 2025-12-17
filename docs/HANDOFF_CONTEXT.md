# Handoff Context for Next Claude Code Instance

**Date**: 2024-12-17
**Status**: Phase 0 research complete, ready to begin implementation

## What Was Done

1. **Created CLAUDE.md** - Project guidance document with architecture overview
2. **Completed Phase 0 Research** covering:
   - DCS Export.lua mechanism (`list_indication()`, `list_cockpit_params()`, `GetDevice()`)
   - DCS-BIOS module discovery patterns
   - WinWing MCDU capabilities via mcdu-dotnet library
   - C-130 CNI-MU display characteristics
3. **Created Implementation Plan** - `docs/PHASE0_IMPLEMENTATION_PLAN.md`

## Key Technical Decisions

| Decision | Value |
|----------|-------|
| Target Module | DCS: C-130J by Airplane Simulation Company (paid, early access) |
| UDP Port | 7778 |
| MCDU Library | mcdu-dotnet (NuGet) |
| .NET Version | .NET 8 |
| Display Size | 14 rows x 24 columns |

## Next Steps (Start Here)

**Begin Phase 0 Step 1: Project Setup**

1. Create .NET 8 console application solution
2. Add `mcdu-dotnet` NuGet package
3. Create project structure:
   ```
   src/
     DcsC130McduProbe/
       Program.cs
       DcsExportListener.cs
       McduWriter.cs
   ```
4. Verify WinWing MCDU connectivity with "Hello World" test

## Important Resources

- **mcdu-dotnet API**: `CduFactory.ConnectLocal()` returns `ICdu` interface
  - `cdu.Screen.Goto(row, col)` / `cdu.Screen.Write("text")` / `cdu.RefreshDisplay()`
  - `cdu.Output` provides Compositor for fluent interface
- **DCS Export Functions**:
  - `list_indication(device_id)` - Get display text (key for CNI-MU discovery)
  - `list_cockpit_params()` - All cockpit parameters
  - Export.lua location: `%USERPROFILE%\Saved Games\DCS\Scripts\Export.lua`
- **NuGet Package**: https://www.nuget.org/packages/mcdu-dotnet

## Files to Review

- `CLAUDE.md` - Project overview and principles
- `docs/PHASE0_IMPLEMENTATION_PLAN.md` - Detailed implementation steps

## Notes

- This project is "throw-away" probe code for Phase 0 - focus on discovery, not production quality
- The CNI-MU device ID must be discovered empirically by probing DCS
- Eventually this project will migrate to use DCS-BIOS once C-130 support is added there

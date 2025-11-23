# Changelog

## 1.24366.845 - 2024-12-31
### Added
* Add undocumented *fast title hack*
* Add undocumented *test crash hack*
### Changed
* Use new pattern matching system
* Replace PolyHook library with SafetyHook library
* Improve error reporting
* Move top pointers from padding-pattern-overwrites to the beginning of their old buffer
* Update various formatting
* Update build configuration
* Update project to c++23

## 1.24181.2123 - 2024-06-29
### Added
* Add undocumented *no death hack*

## 1.24167.1748 - 2024-06-15
### Added
* Add partial exports for "dbghelp.dll", "dinput8.dll", "imagehlp.dll"
### Changed
* **Breaking:** Normalize configuration names
* **Breaking:** Normalize configuration sizes to KiB
* Expand padding patterns to require preceding `ret`
* Replace proxy exports with snap exports

## 0.24161.458 - 2024-06-09
### Changed
* Change *data buffer replacement* default to no change
* Optimize cache flushing to once after initialization

## 0.24158.128 - 2024-06-06
### Added
* Add *data buffer replacement*; \
  defaults to 3 MiB (4 × original); disables if 0
### Changed
* Change patterns to include upper 8-bits of addresses to reducing collisions
* Convert project to [CMake](<https://cmake.org/>)

## 0.24152.1933 - 2024-05-31
### Added
* Add *cache buffer block adjust*; \
  defaults to no change;  disables if all are 0
### Changed
* Replace hardcoded offsets with pattern matching; \
  tested with EGS 1.0.0.0, EGS 1.0.0.8, and (later) Steam 1.0.0.9
* Replace rudimentary assembler with Zydis library

## 0.24146.1708 - 2024-05-25
Targeting EGS 1.0.0.8.
### Changed
* Change *SCD priority fix* default to voice only

## 0.24145.2154 - 2024-05-24
Targeting EGS 1.0.0.8.
### Added
* Add *SCD priority fix* for voices and sound effects; \
  defaults to all enabled; disables if 0

## 0.24002.214 - 2024-01-02
Targeting EGS 1.0.0.8.
### Removed
* Remove option to null-initialize allocate (`calloc()`)

## 0.24001.2122 - 2024-01-01
Targeting EGS 1.0.0.8.
### Added
* Add (proper) *cache buffer replacement*; \
  defaults to 120 MiB (4 × original); disables if 0
### Changed
* Refactor everything

## 0.23365.845 - 2023-12-31
Targeting EGS 1.0.0.8.
### Added
* Add exports for "version.dll"
* Add hardcoded *cache buffer replacement*, allocating 256 MiB in the 32-bit address range

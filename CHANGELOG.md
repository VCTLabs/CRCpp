# ChangeLog

## _(unreleased)_

### New

- Support git versioning for cmake project version. [Stephen L Arnold]

  * add FindGitInfo cmake module and update CMakeLists.txt to display
    any git info and use the resulting version if it exists
  * note for any kind of src deployment without any git info
    the module will look for a `.version` file
  * update reuse license info for new module
- Support changelog generation from git. [Stephen L Arnold]

  * add changelof workflow with base config and markdown template
  * generate baseline CHANGELOG.md from git history
- Add tox files for shared environments and license/reuse cfg. [Stephen L Arnold]

  * add venv support and basic workflow comands
  * document existing license bits in REUSE.toml

### Fixes

- Add tag glob and enable version file fallback. [Stephen L Arnold]

  * fix version file dependency and add fallback glob default if
    not explicitly set in consumer project
  * add DEV_VERSION_FORMAT and global VERBOSE flags to cmake, where
    the "dev version" format is the raw git describe output when
    not directly on a tagged commit
- Restore cmake CMAKE_INSTALL_INCLUDEDIR variable. [Stephen L Arnold]

  * this fixes the cmake configure and ctest --build-and-test cmds
  * closes issue #28

### Other

- Fix CalculateBits continuation overloads discarding previous CRC state. [94xhn]

  Both continuation overloads of CalculateBits() (the Parameters-based
  overload and the Table-based overload) restore the previous CRC state
  into `remainder` via UndoFinalize() at function entry, but then the
  whole-number-of-bytes branch discards it by passing
  parameters.initialValue into CalculateRemainder() instead of the
  already-restored remainder. This makes multi-part CalculateBits(...,
  crc) calls produce a different (wrong) result than an equivalent
  single-shot call whenever the split falls on a whole-byte boundary,
  since the previous partial CRC is silently replaced by the initial
  value.

  The sibling byte-level functions CRC::Calculate(data, size,
  parameters, crc) and CRC::Calculate(data, size, lookupTable, crc)
  already do this correctly (they pass remainder), confirming this is a
  copy/paste defect isolated to the Bits family.

  Reproduced with CRC-16/XMODEM and CRC-32 split across whole-byte
  boundaries (e.g. 8+8 bytes, 3+13 bytes, 1+15 bytes): both overloads
  disagree with the single-shot reference before this fix, and match it
  exactly after.


## release-1.2.2.0

### Other

- Fix Issue #23: Reflect initial value when reflectInput is true. [Daniel Bahr]
- Enable pkgconfig and cmake to find the installed library. [Benson Muite]
- Introduce CRC-8/NRSC-5 parameters. [Matwey V. Kornilov]

  These can be found in the Sensirion SHT45 humidity sensor in the wild.


## release-1.2.1.0

### Other

- Set CRCPP_USE_CPP11 automatically with conforming C++11 compilers. Update version to 1.2.1.0 and update copyright. [Daniel Bahr]
- Make constants compile-time available with pre-modern C++ [Blake-Madden]
- Add version and copyright compile time constants. [Blake-Madden]
- Fix #19. [Daniel Bahr]

  Disable certain warnings for MSVC compiler specifically, instead of guessing based on WIN32 and related defines.
- Fix issue #17. [Daniel Bahr]

  Added conditional compilation blocks to disable C4127 when compiling with MSVC.
- Added CRC-8-HDLC. [Daniel Bahr]

  Added CRC-8-HDLC (from ISO/IEC 13239:2002, section 4.2.5).


## release-1.2.0.0

### Other

- Bumping version for 1.2.0.0 release. [Daniel Bahr]
- Updated README to show how to use CMake and build unit tests. [Daniel Bahr]
- Updated copyright and bumped version. [Daniel Bahr]
- Added .gitattributes file. [Daniel Bahr]
- Added CMake compatibility. [Daniel Bahr]
- Added VS2017 and VS2022 unit test projects. [Daniel Bahr]
- Add CRC-16-MCRF4XX support. [Clément Péron]


## release-1.1.0.0

### Other

- Bumping version number for 1.1.0.0 release. [Daniel Bahr]
- Adding documentation page to README. [Daniel Bahr]
- Finally fixing documentation action. [Daniel Bahr]
- Fix doxygen path for GitHub action. [Daniel Bahr]
- Fix mistake in doxygen filename. [Daniel Bahr]
- Add workflow for running unit-tests. [Daniel Bahr]
- Add GitHub Action for publishing doxygen documentation. [Daniel Bahr]
- Update date on license. [Daniel Bahr]
- Update README with examples for non-8-bit multiple inputs. [Daniel Bahr]
- Fix #10 - Add CalculateBits() function for non-8-bit multiple input sizes. [Daniel Bahr]
- Remove deprecated Doxygen tags. [Daniel Bahr]
- Adding VSCode project files and nano swap files to gitignore. [Daniel Bahr]
- Parameter: Add definitions for LTE-A and LTE-B. [Johannes Demel]

  This commit adds definitions for LTE-A and LTE-B, defined in 3GPP TS
  36.212 Sec. 5.1. These are the same as NR-A and NR-B in 3GPP TS 38.212
  Sec. 5.1.
- NR: Add tests and CRC8 LTE. [Johannes Demel]

  This commit adds tests for the previously added CRC definitions and a
  CRC8 LTE definition.
- NR: Add 5G NR CRC definitions. [Johannes Demel]

  There are some CRC definitions in 3GPP TS 38.212 Sec. 5.1 (or ETSI TS
  138.212) that are not covered yet.

  CRC24A, same as CRC24A LTE
  CRC24B, same as CRC24B LTE
  CRC24C, part of this commit
  CRC16, same as CRC16_XMODEM (and CRC16 LTE)
  CRC11, part of this commit
  CRC6, part of this commit

  CRC8 LTE would complete this list of LTE/NR CRCs.
  `0x9B, 0x00, 0x00, false, false`.


## release-1.0.1.0

### Other

- Fix doxygen warnings. [Daniel Bahr]

  Fix doxygen warnings caused by #7.
- Fix #6. [Daniel Bahr]

  Updated version to 1.0.1.0, added bin directory to .gitignore.
- Changed parameter name to avoid shadowing member variable. [Ralf Waldukat]


## release-1.0.0.0

### Other

- Fix issue #4. [Daniel Bahr]

  Fix issue #4. Apparently GCC 6 handles constexpr differently than GCC7, so BoundedConstexprValue was removed and inlined.
- Fix issue #3. [Daniel Bahr]

  Fix issue #3. All configurations compile without warnings with -Wall -Werror -Wextra -pedantic -Wconversion. Bump to version 1.0.0.0.


## release-0.2.0.6

### Other

- Added: CRC-16 CMS (#2) [Mikhail]

  * Added: CRC-16 CMS

  * Added: test for CRC-16 CMS
- Fix for VS2015 unit test compilation. [Daniel Bahr]

  Removed include of file from unit test which is not present in the
  repository.
- Branchless implementation fix. [Daniel Bahr]

  Added missing constexpr definitions when compiling with
  CRCPP_BRANCHLESS.
- Updated README.md. [Daniel Bahr]

  Updated README.md
- Updated README.md. [Daniel Bahr]
- Added support for g++ and C++03. [Daniel Bahr]

  Added support for g++ (including a Makefile for the unit tests) and
  support for C++03, which is enabled by default. Also added conditional
  compilation for the uncommon CRC definitions. Bumped version to 0.2.0.6.
- Added lookup tables. [Daniel Bahr]

  Added lookup tables, made the bit-by-bit algorithm faster, and bolstered
  the unit tests. Also added unit test build artifacts and Doxygen
  artifacts to .gitignore.
- Updated README. [Daniel Bahr]

  Updated README
- Updated README. [Daniel Bahr]

  Updated README
- Initial commit of CRC class and unit test. [Daniel Bahr]

  CRC static class currently supports bit-by-bit CRC calculation.
- Initial commit. [Daniel Bahr]



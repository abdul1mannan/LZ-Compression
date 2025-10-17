# Changelog

## [Unreleased] - 2025-10-17

### Fixed
- **Critical Bug**: Fixed LZ77 decompression off-by-one error that produced 1 extra byte
  - Added 32-bit header to store original data size in compressed stream
  - Modified decompression to stop when original size is reached
  - All decompression tests now pass successfully

- **Critical Bug**: Fixed LZSS decompression off-by-one error (same issue as LZ77)
  - Added 32-bit header to store original data size
  - Modified decompression loop to respect original size
  - All decompression tests now pass successfully

- **Compiler Warnings**: Fixed all compiler warnings
  - Fixed signed/unsigned comparison warnings in lz77.cpp, lzss.cpp, and lz78.cpp
  - Fixed unused parameter warning in compression_utils.cpp
  - Fixed ignored return value warning for system() call in main.cpp

### Changed
- Updated LZ77 and LZSS compression format to include 32-bit size header
  - Compressed files are now 4 bytes larger but guarantee correct decompression
  - Improves reliability without significant overhead

### Improved
- Enhanced .gitignore to properly exclude build artifacts and test files
  - Removed Node.js specific entries (not applicable to C++ project)
  - Added C++ specific patterns (*.o, *.d, etc.)
  - Added test file patterns

### Technical Details

#### Compression Format Changes

**LZ77 Format (before):**
```
[tokens...][padding bits]
```

**LZ77 Format (after):**
```
[32-bit original size][tokens...][padding bits]
```

**LZSS Format (before):**
```
[tokens...][padding bits]
```

**LZSS Format (after):**
```
[32-bit original size][tokens...][padding bits]
```

The 32-bit header adds 4 bytes to compressed output but solves the padding bit interpretation issue during decompression.

#### Root Cause Analysis

The original bug was caused by padding bits in the last byte of compressed data being interpreted as valid tokens during decompression:
1. BitWriter::flush() writes partial bytes with zero-padding
2. BitReader reads all bits including padding
3. Padding bits (value 0) were interpreted as literal flag + null byte
4. Result: one extra null byte in decompressed output

The fix ensures decompression stops exactly when the original size is reached, ignoring any padding bits.

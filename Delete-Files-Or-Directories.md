## Overview

The **file-worker** library provides utilities for safely and efficiently deleting files and directories in Java.

## Package Structure

- **`io.github.astrapi69.file.delete.api`**
  - `Erasable` - Interface defining methods for file and directory deletion.
  
- **`io.github.astrapi69.file.delete`**
  - `DeleteFileExtensions` - Utility class for deleting files and directories.

---

## Interfaces and Classes

### `Erasable` (Interface)
Defines methods for deleting files and directories.

#### Methods:
- `checkFile(File file)` - Checks if a file exists and is accessible.
- `delete(Collection<File> files)` - Deletes multiple files.
- `delete(File file)` - Deletes a file or directory recursively.
- `deleteAllFiles(Path dirPath)` - Deletes all files in a directory.
- `deleteAllFiles(File file)` - Deletes all files and subdirectories recursively.
- `deleteAllFilesWithSuffix(File directory, String suffix)` - Deletes all files with a given suffix.
- `deleteFile(File fileToDelete)` - Deletes a specific file.
- `deleteFiles(File file)` - Deletes all files in a directory.
- `deleteFilesWithFileFilter(File sourceDir, FileFilter includeFileFilter)` - Deletes files that match a given filter.
- `deleteAllFilesWithPrefix(File sourceDir, String prefix)` - Deletes all files with a given prefix.
- `deleteFilesWithFilenameFilter(File source, FilenameFilter includeFilenameFilter)` - Deletes files that match a filename filter.

---

### `DeleteFileExtensions`
Provides static utility methods for file deletion.

#### Methods:
- `checkFile(File file)` - Checks if a file exists and is accessible.
- `delete(Collection<File> files)` - Deletes multiple files.
- `delete(File file)` - Deletes a file or directory recursively.
- `deleteAllFiles(Path dirPath)` - Deletes all files and directories recursively.
- `deleteAllFilesWithSuffix(File directory, String suffix)` - Deletes files with a specific suffix.
- `deleteFile(File fileToDelete)` - Deletes a specific file.
- `deleteFiles(File file)` - Deletes all files in a directory.
- `deleteFilesWithFileFilter(File sourceDir, FileFilter includeFileFilter)` - Deletes files that match a given filter.
- `deleteAllFilesWithPrefix(File sourceDir, String prefix)` - Deletes all files with a given prefix.
- `deleteFilesWithFilenameFilter(File source, FilenameFilter includeFilenameFilter)` - Deletes files that match a filename filter.

---

## License

The **file-worker** library is licensed under the MIT License.

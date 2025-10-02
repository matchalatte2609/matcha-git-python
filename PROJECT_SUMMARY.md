# Git Implementation from Scratch (Python)

## Project Overview
A fully functional Git version control system implementation built from scratch in Python, demonstrating deep understanding of Git's internal architecture and data structures. This project implements core Git functionality including repository management, object storage, staging, commits, branching, and tagging.

## Technical Implementation

### Core Architecture
- **Object Storage System**: Implemented Git's content-addressable storage using SHA-1 hashing and zlib compression
- **Repository Structure**: Created .git directory initialization with proper configuration, refs, objects, and index management
- **Data Structures**: Built custom classes for Git objects (blob, tree, commit, tag) with serialization/deserialization

### Key Components

#### 1. Repository Management (`GitRepository` class)
- Repository initialization and validation
- Configuration file parsing (INI format)
- Directory structure creation and management

#### 2. Object Model (1,600+ lines)
- **Blob Objects**: File content storage with binary data handling
- **Tree Objects**: Directory structure representation with mode-path-SHA mapping
- **Commit Objects**: Key-value list format with message parsing (kvlm)
- **Tag Objects**: Annotated and lightweight tag support

#### 3. Index/Staging Area
- Binary index file parsing (DIRC format)
- Entry management with metadata (ctime, mtime, permissions, inode)
- 8-byte alignment for optimal memory access
- Support for files up to 4095 bytes in name length

#### 4. References & Resolution
- HEAD, branch, and tag resolution
- Short hash support (minimum 4 characters)
- Recursive reference following
- Remote branch tracking

### Implemented Commands

| Command | Functionality |
|---------|--------------|
| `init` | Initialize new repository |
| `add` | Stage files to index |
| `commit` | Create commit objects from staged files |
| `status` | Show working tree status (3-way diff) |
| `log` | Display commit history (Graphviz output) |
| `checkout` | Restore working tree from commit |
| `cat-file` | Display object contents |
| `hash-object` | Compute object hash and store |
| `ls-tree` | List tree object contents (with recursive flag) |
| `ls-files` | Display staged files with metadata |
| `show-ref` | List all references |
| `tag` | Create and list tags |
| `rev-parse` | Parse revision identifiers |
| `rm` | Remove files from index and working tree |
| `check-ignore` | Verify .gitignore rules |

### Advanced Features

#### Object Resolution System
- Full and partial SHA-1 hash resolution
- Named reference resolution (branches, tags, remotes)
- HEAD literal support
- Type-aware object following (tags → commits → trees)

#### Tree Construction Algorithm
- Bottom-up tree building from index entries
- Directory hierarchy reconstruction
- Automatic parent tree generation
- Efficient path sorting with directory-aware comparison

#### Commit Creation
- Automatic tree generation from index
- Parent commit linking
- User configuration integration
- Timezone-aware timestamp formatting

#### Status Implementation (3-Way Diff)
- **HEAD vs Index**: Shows staged changes (added/modified/deleted)
- **Index vs Working Tree**: Shows unstaged modifications
- **Untracked Files**: Respects .gitignore rules

#### Gitignore Support
- Pattern matching with fnmatch
- Scoped rules (per-directory .gitignore)
- Global configuration (~/.config/git/ignore)
- Repository-level rules (.git/info/exclude)
- Negation patterns (!) and escape sequences

## Technical Highlights

### Low-Level Operations
- **Binary Protocol**: Implemented Git's object storage format with proper headers
- **Compression**: zlib compression/decompression for all objects
- **SHA-1 Hashing**: Content-addressable storage with cryptographic hashing
- **File Modes**: Unix permission and file type handling (regular, symlink, gitlink)

### Data Parsing
- Custom INI parser for Git config
- Binary index file parsing with bit-level flag extraction
- Key-value list message (kvlm) parser for commits/tags
- Tree entry parsing with variable-length encoding

### Algorithms
- Recursive tree traversal and serialization
- Path-based sorting with custom comparators
- Multi-source gitignore rule evaluation
- Reference resolution with ambiguity detection

## Code Quality
- **Modular Design**: Separate concerns for objects, index, refs, and ignore
- **Error Handling**: Comprehensive validation and exception handling
- **Documentation**: Inline comments explaining Git internals
- **Extensibility**: Object-oriented design allowing easy feature additions

## Performance Optimizations
- Lazy object loading
- Efficient binary data handling
- 8-byte aligned index entries
- Short-circuit evaluation in ignore checking

## Skills Demonstrated
- Deep understanding of distributed version control systems
- Binary file format design and parsing
- Content-addressable storage implementation
- Cryptographic hashing and data compression
- File system operations and metadata handling
- Recursive algorithms and tree structures
- Command-line interface design with argparse
- Configuration file parsing
- Cross-platform path handling

## Project Statistics
- **Lines of Code**: ~1,600 lines of Python
- **Commands Implemented**: 15 core Git commands
- **Object Types**: 4 (blob, tree, commit, tag)
- **Complexity**: Handles nested directories, binary files, and complex ref resolution

## Use Cases
This implementation successfully:
- Creates and manages Git repositories
- Tracks file changes across commits
- Handles branching and tagging
- Resolves references and short hashes
- Respects .gitignore patterns
- Generates commit history graphs
- Performs three-way status diffs

## Learning Outcomes
- Mastered Git's internal object model and storage format
- Implemented content-addressable storage from scratch
- Built understanding of index structure and staging area
- Developed expertise in binary file parsing
- Gained deep knowledge of reference resolution algorithms

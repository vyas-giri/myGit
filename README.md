# MyGit - A Git Implementation in Python

A simplified implementation of Git's core functionality, built to understand how version control systems work under the hood.

## Features

- **Repository Management**: Initialize and manage Git repositories
- **File Staging**: Add and remove files from the staging area
- **Commits**: Create commits with full history tracking
- **Branches & Tags**: Manage branches and create tags
- **Object Storage**: Content-addressable storage with SHA-1 hashing
- **History**: View commit history and relationships
- **Status**: Check repository state and file changes
- **Checkout**: Restore files from commits
- **Ignore Files**: Support for .gitignore patterns

## Initial Commit Created with MyGit

![Initial commit created using mygit](https://github.com/user-attachments/assets/c65651d1-bf62-427d-8578-cd6b7488638f)

## Installation

### Linux/macOS

```bash
# Make the executable runnable
chmod +x mygit

# Optionally, add to PATH
sudo ln -s $(pwd)/mygit /usr/local/bin/mygit
```

### Windows

```cmd
# Option 1: Run using the batch file
mygit.bat init myproject

# Option 2: Run Python directly
python mygit init myproject

# Option 3: Add to PATH
# Add the myOwnGit folder to your system PATH environment variable
# Then you can run: mygit init myproject
```

## Quick Start

```bash
# Initialize a new repository
mygit init myproject
cd myproject

# Add files to staging area
mygit add file.txt

# Create a commit
mygit commit -m "Initial commit"

# Check status
mygit status

# View commit history
mygit log
```

## Commands

### Repository Initialization
```bash
mygit init [directory]    # Initialize a new repository
```

### Working with Files
```bash
mygit add <file>...       # Stage files for commit
mygit rm <file>...        # Remove files from index and working tree
mygit status              # Show working tree status
```

### Committing Changes
```bash
mygit commit -m "message" # Record changes to the repository
mygit log [commit]        # Display commit history (GraphViz format)
```

### Inspecting Objects
```bash
mygit cat-file <type> <object>     # Display object contents
mygit hash-object [-w] [-t TYPE] <file>  # Compute object hash
mygit ls-files [--verbose]         # List staged files
mygit ls-tree [-r] <tree>          # List tree contents
```

### Branches and Tags
```bash
mygit show-ref            # List references
mygit tag [-a] <name> [object]  # Create or list tags
mygit rev-parse <name>    # Parse revision identifier
```

### Other
```bash
mygit checkout <commit> <path>    # Checkout files from a commit
mygit check-ignore <path>...      # Check if paths are ignored
```

## Project Structure

```
myOwnGit/
├── mygit                 # Executable entry point
├── mygit_lib/            # Core library package
│   ├── __init__.py       # Package initialization
│   ├── cli.py            # Command-line interface and all commands
│   ├── repository.py     # Repository management (init, find, create)
│   ├── objects.py        # Git objects (blob, commit, tree, tag)
│   ├── trees.py          # Tree operations and parsing
│   ├── index.py          # Staging area (index) management
│   ├── refs.py           # References (branches, tags, HEAD)
│   ├── ignore.py         # .gitignore pattern matching
│   └── utils.py          # Utility functions (kvlm, config, etc.)
└── README.md             # This file
```

## How It Works

### Storage Model
MyGit uses Git's content-addressable storage model:

1. **Objects**: All data is stored as objects in `.git/objects/`
   - **Blob**: File contents
   - **Tree**: Directory structure
   - **Commit**: Snapshot with metadata
   - **Tag**: Named reference to a commit

2. **References**: Pointers to commits in `.git/refs/`
   - **Heads**: Branch pointers (`refs/heads/master`)
   - **Tags**: Tag pointers (`refs/tags/v1.0`)
   - **HEAD**: Current branch/commit pointer

3. **Index**: Staging area in `.git/index`
   - Binary file tracking staged changes
   - Updated by `add` and `rm` commands

### Data Flow
```
Working Directory → (add) → Index → (commit) → Repository
     ↑                                             ↓
     └──────────────── (checkout) ────────────────┘
```

## Architecture

### Key Components

**repository.py**: Repository lifecycle
- `GitRepository`: Repository object with worktree, gitdir, and config
- `repo_create()`: Initialize new repositories
- `repo_find()`: Locate repository from any subdirectory

**objects.py**: Object storage and serialization
- `GitObject`: Base class for all objects
- `GitBlob`, `GitCommit`, `GitTree`, `GitTag`: Specific object types
- `object_read()`, `object_write()`: I/O operations with compression

**index.py**: Staging area
- `GitIndex`, `GitIndexEntry`: Index structure
- `index_read()`, `index_write()`: Binary format parsing

**refs.py**: Reference management
- `ref_resolve()`: Follow symbolic references
- `object_find()`: Resolve names to SHA hashes
- `branch_get_active()`: Get current branch

## Examples

### Creating a Simple Workflow
```bash
# Start a new project
mygit init my-app
cd my-app

# Create some files
echo "Hello World" > hello.txt
echo "*.log" > .gitignore

# Stage and commit
mygit add hello.txt .gitignore
mygit commit -m "Initial commit"

# Check status
mygit status

# View history (outputs GraphViz DOT format)
mygit log | dot -Tpng > history.png
```

### Inspecting Internals
```bash
# Hash a file without storing
mygit hash-object README.md

# Hash and store in object database
mygit hash-object -w README.md

# View the stored object
mygit cat-file blob <sha>

# List all staged files
mygit ls-files --verbose
```

## Differences from Git

MyGit is simplified for educational purposes:

- No network operations (push/pull/clone)
- No merge or rebase functionality
- No working directory diff (only index vs HEAD)
- Simpler index format (version 2 only)
- No packed objects or delta compression
- Limited tree parsing (no submodules)
- Basic .gitignore support

## Technical Details

### Object Format
```
<type> <size>\0<content>
```
Compressed with zlib and stored at `.git/objects/<first-2-chars>/<remaining-38-chars>`

### Commit Format (KVLM)
```
tree <tree-sha>
parent <parent-sha>
author Name <email> <timestamp> <timezone>
committer Name <email> <timestamp> <timezone>

Commit message
```

### Index Format
Binary format with:
- Header: "DIRC" signature + version + entry count
- Entries: metadata (ctime, mtime, permissions, SHA) + path
- 8-byte alignment padding

## Learning Resources

This implementation follows Git's internals closely. To learn more:

- [Write Yourself a Git (main reference)](https://wyag.thb.lt/)
- [Git Internals - Plumbing and Porcelain](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)
- [Git Index Format](https://github.com/git/git/blob/master/Documentation/technical/index-format.txt)

## Author
vyas-giri

Built to understand Git internals from scratch.

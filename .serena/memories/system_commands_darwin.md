# System Commands for macOS (Darwin)

## File Operations
```bash
ls -la          # List files with details
find . -name    # Find files by name
grep -r         # Recursive search in files
cat             # Display file contents  
head/tail       # Display file beginning/end
cp -r           # Copy recursively
mv              # Move/rename
rm -rf          # Remove recursively
```

## Directory Navigation
```bash
pwd             # Print working directory
cd              # Change directory
mkdir -p        # Create directory with parents
tree            # Display directory tree (if installed)
```

## Git Commands
```bash
git status      # Check repository status
git add         # Stage changes
git commit      # Commit changes
git push        # Push to remote
git pull        # Pull from remote
git branch      # List/create branches
git checkout    # Switch branches
git log         # View commit history
```

## Process Management
```bash
ps aux          # List running processes
kill -9         # Force kill process
lsof -i :8080   # Check what's using port 8080
netstat -an     # Network connections
```

## macOS Specific
```bash
open .          # Open current directory in Finder
open -a         # Open application
pbcopy/pbpaste  # Copy/paste to clipboard
```

## Java/Maven Specific
```bash
java -version   # Check Java version
mvn -version    # Check Maven version
jps             # List Java processes
```

## Development Utilities
```bash
curl            # HTTP client for testing APIs
wget            # Download files
which           # Find command location
file            # Determine file type
```
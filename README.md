# Campus Course & Records Manager (CCRM)

Personalized by Raj Tiwari — https://github.com/raj11rt

A simple Java CLI application for managing campus courses and records.

## Prerequisites
- Java 11+ (JDK)
- Bash (Git Bash or WSL on Windows) to run the included build script

## Build & Run
From the project root (using Git Bash or WSL on Windows):

1. Make the build script executable (if needed):
   chmod +x build.sh

2. Build:
   ./build.sh

3. Run:
   java -ea -cp build edu.ccrm.cli.CommandLineInterface

## Notes
- The build script compiles sources from `src/main/java` into the `build` directory.
- For Windows Command Prompt or PowerShell, use an appropriate bash environment (Git Bash or WSL) or compile with `javac` directly.

License: See project files for license information.

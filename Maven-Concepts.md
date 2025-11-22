# Maven-Concepts.md

# Maven Concepts, History, and Alternatives

## What is Maven?
- Free, open-source build automation tool.
- Used primarily for Java projects.
- Uses pom.xml for all project config.

## History
- Created by Jason Van Zyl in 2002 to simplify Java builds and standardize projects.

## Alternative Build Tools
| Build Tool | Used For                  | Description                           |
|------------|---------------------------|---------------------------------------|
| Gradle     | Java, Kotlin, Android     | Modern, fast; Android’s default tool. |
| Ant        | Java                      | Older manual tool (pre-Maven).        |
| Make       | C/C++                     | For large codebases/compiling.        |
| NPM        | JavaScript/Node.js        | Manages JavaScript projects.          |
| PyBuilder  | Python                    | For Python builds/dependencies.       |

## Why Maven?
- Automates build/test/deploy/package
- Manages dependencies automatically
- Ensures consistent project structures
- Integrates with Jenkins, IDEs (Eclipse, IntelliJ...)

## Maven Key Concepts Table

| Concept         | Explanation                                        |
|-----------------|---------------------------------------------------|
| Tool Type       | Build, project, and dependency manager             |
| Language        | Primarily Java (can extend)                        |
| Config File     | pom.xml                                            |
| Compiles        | Yes, auto-builds                                   |
| Testing         | Yes, built-in                                      |
| Deployment      | Yes, to server/repo                                |
| Dependency Mgmt | Yes, auto-downloads from repo(s)                   |

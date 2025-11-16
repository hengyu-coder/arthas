# CLAUDE.md - Arthas Codebase Guide for AI Assistants

## Project Overview

**Arthas** is a Java diagnostic tool open-sourced by Alibaba that enables developers to troubleshoot production issues without modifying code or restarting servers.

- **Version**: 3.5.2
- **Language**: Java
- **Build Tool**: Maven (multi-module project)
- **License**: Apache License 2.0
- **Repository**: https://github.com/alibaba/arthas
- **Runtime Support**: JDK 6+
- **Build Requirement**: JDK 7+ (uses `java.lang.management.BufferPoolMXBean`)

### Key Capabilities

- Decompile classes, check classloaders, view method invocations
- Trace method execution, monitor statistics, profile performance
- Dynamic bytecode instrumentation without restart
- Supports telnet, WebSocket, and web console interfaces
- Flame graph profiling with async-profiler integration

## Repository Structure

```
arthas/
├── .github/               # GitHub Actions workflows and CI configuration
├── .mvn/                  # Maven wrapper configuration
├── agent/                 # Java agent entry point (premain/agentmain)
├── arthas-agent-attach/   # Programmatic attach API
├── arthas-spring-boot-starter/  # Spring Boot integration
├── arthas-vmtool/         # VM tooling utilities
├── async-profiler/        # Async profiler binaries
├── bin/                   # Shell scripts (as.sh, install.sh)
├── boot/                  # Bootstrap launcher
├── client/                # Telnet console client
├── common/                # Common utilities (NO external dependencies)
├── core/                  # Main diagnostic engine and commands
├── lib/                   # Native libraries
├── math-game/             # Demo application for tutorials
├── memorycompiler/        # In-memory Java compiler
├── packaging/             # Assembly configuration for distribution
├── site/                  # Sphinx documentation (en/zh)
├── spy/                   # SpyAPI for bytecode interception
├── static/                # Static assets (logos)
├── testcase/              # Test cases
├── tunnel-client/         # WebSocket client for remote connections
├── tunnel-common/         # Shared tunnel protocol code
├── tunnel-server/         # Spring Boot WebSocket server (JDK 8+)
├── tutorials/             # Katacoda interactive tutorials
├── as-package.sh          # Local development packaging script
├── pom.xml                # Root POM with module definitions
├── CONTRIBUTING.md        # Development guide
└── README.md              # Project documentation
```

## Module Architecture

### 15 Maven Modules

#### Core Modules

1. **common** (`/common`)
   - Base utilities with ZERO external dependencies
   - Classes: `AnsiLog`, `FileUtils`, `IOUtils`, `ReflectUtils`, `SocketUtils`
   - Strictly enforced: no dependencies allowed

2. **spy** (`/spy`)
   - Contains `SpyAPI` for bytecode instrumentation
   - Loaded in bootstrap classloader
   - Minimal dependencies for isolation

3. **arthas-vmtool** (`/arthas-vmtool`)
   - VM tooling utilities
   - Implements `vmtool` command functionality

4. **agent** (`/agent`)
   - Entry point: `com.taobao.arthas.agent334.AgentBootstrap`
   - Implements `Premain-Class` and `Agent-Class`
   - Custom `ArthasClassloader` for dependency isolation

5. **core** (`/core`)
   - Main diagnostic engine
   - Command implementations organized by category:
     - `command/basic1000/`: Basic commands (help, cat, echo, grep, pwd, session)
     - `command/klass100/`: Class commands (jad, sc, sm, classloader, dump, redefine)
     - `command/monitor200/`: Monitoring (trace, watch, monitor, stack, tt, thread, dashboard, profiler)
     - `command/logger/`: Logger manipulation
   - Key packages:
     - `advisor/`: Bytecode weaving (`AdviceWeaver`, `AdviceListener`)
     - `server/`: Arthas server implementation
     - `shell/`: Terminal/CLI framework
     - `util/`: Utilities and matchers
     - `view/`: Output rendering

6. **client** (`/client`)
   - Telnet console client
   - Main class: `TelnetConsole`
   - Uses JLine for terminal input

7. **boot** (`/boot`)
   - Bootstrap launcher
   - Main class: `Bootstrap`
   - Downloads and attaches Arthas to target JVM
   - Classes: `DownloadUtils`, `ProcessUtils`

8. **memorycompiler** (`/memorycompiler`)
   - In-memory Java compiler
   - Used by `mc` command for hot-swapping

#### Tunnel/Remote Modules

9. **tunnel-common** (`/tunnel-common`)
   - Shared tunnel protocol code

10. **tunnel-client** (`/tunnel-client`)
    - WebSocket client for remote connections

11. **tunnel-server** (`/tunnel-server`)
    - Spring Boot 2.3.1 application
    - WebSocket server for remote diagnostics
    - Requires JDK 8+

#### Integration Modules

12. **arthas-agent-attach** (`/arthas-agent-attach`)
    - Programmatic attach API

13. **arthas-spring-boot-starter** (`/arthas-spring-boot-starter`)
    - Spring Boot integration

#### Build & Documentation

14. **packaging** (`/packaging`)
    - Assembly configuration
    - Creates final distribution (deb, rpm, zip formats)
    - Output: `arthas-bin.zip`

15. **site** (`/site`)
    - Documentation using Sphinx
    - Supports English (en) and Chinese (zh)

16. **testcase** (`/testcase`)
    - Test cases for validation

17. **math-game** (`/math-game`)
    - Demo application for tutorials

## Development Setup

### Prerequisites

- **JDK 7+** for building (JDK 8+ recommended)
- **Maven 3.x** (or use included Maven wrapper `./mvnw`)
- **Git** for version control

### Local Development Workflow

1. **Quick Build** (skip tests):
   ```bash
   ./mvnw clean package -DskipTests
   ```

2. **Local Install** (recommended for development):
   ```bash
   ./as-package.sh
   ```
   - Packages and installs to `~/.arthas/lib/{version}.{timestamp}`
   - Version format: `3.5.2.20231116161808`
   - `as.sh` automatically uses latest version from `~/.arthas/lib`

3. **Start Arthas with Specific Version**:
   ```bash
   ./bin/as.sh --use-version 3.5.2.20231116161808
   ./bin/as.sh --versions  # List all installed versions
   ```

4. **Full Build** (with documentation):
   ```bash
   ./mvnw clean package -DskipTests -P full
   ```

5. **Debugging**: See [Issue #222](https://github.com/alibaba/arthas/issues/222) for IDEA debugging setup

### Build Outputs

After building, key artifacts are in:
- `packaging/target/arthas-bin.zip` - Full distribution
- `packaging/target/arthas-{version}-bin.zip` - Versioned distribution
- Individual module JARs in `{module}/target/`

Distribution structure:
```
arthas-bin/
├── arthas-spy.jar
├── arthas-core.jar
├── arthas-agent.jar
├── arthas-client.jar
├── arthas-boot.jar
├── math-game.jar
├── as.sh / as.bat
├── logback.xml
├── arthas.properties
├── async-profiler/
└── lib/
```

## Build System

### Maven Profiles

- **`jdk8`** (auto-activated for JDK 8+)
  - Includes `tunnel-server` module
  - Embeds git commit info via `git-commit-id-plugin`

- **`jdk12`** (for CI testing on JDK 12+)
  - Uses `JAVA8_HOME` environment variable for tools.jar

- **`full`**
  - Generates Javadoc
  - Builds documentation with Sphinx
  - Required for release builds

- **`release`**
  - GPG signing for Maven Central
  - Activated with `-DperformRelease=true`

- **`deb`** / **`rpm`**
  - Package generation for Linux distributions

### Key Build Plugins

1. **maven-shade-plugin**: Creates uber-jars with dependency relocation
   - Relocates to `com.alibaba.arthas.deps` to avoid conflicts:
     - `org.slf4j` → `com.alibaba.arthas.deps.org.slf4j`
     - `ch.qos.logback` → `com.alibaba.arthas.deps.ch.qos.logback`
     - `io.netty` → `com.alibaba.arthas.deps.io.netty`

2. **maven-assembly-plugin**: Creates distribution packages

3. **maven-compiler-plugin**: Targets Java 1.6 for runtime compatibility

4. **flatten-maven-plugin**: Version management with `${revision}` property

5. **jacoco-maven-plugin**: Code coverage reporting

6. **git-commit-id-plugin**: Embeds git info in `arthas-git.properties`

### Key Dependencies

**Bytecode Manipulation**:
- `bytekit-core` (0.0.6) - Alibaba's bytecode toolkit
- `byte-buddy` (1.11.6) - Bytecode generation and instrumentation
- `cfr` (0.151) - Java decompiler

**Terminal/CLI**:
- `termd-core` (1.1.7.11) - Terminal daemon
- `cli` (1.0.4) - Command-line interface framework
- `jline` (2.14.6) - Console input handling
- `text-ui` (0.0.2) - Text UI rendering
- `rsyntaxtextarea` (2.5.8) - Syntax highlighting

**Networking**:
- `netty` (4.1.59.Final) - Async I/O for WebSocket/HTTP
- Spring Boot (2.3.1) - For tunnel-server module

**Utilities**:
- `fastjson` (1.2.75) - JSON serialization
- `ognl` (3.1.19) - Expression language for watch/tt commands
- `slf4j-api` (1.7.31) + `logback` (1.2.3) - Logging (shaded)
- `arthas-repackage-logger` (0.0.9) - Custom logger wrapper

**Testing**:
- `junit` (4.13.1) - Test framework
- `assertj-core` (2.9.1) - Fluent assertions
- `mockito-core` (2.28.2) - Mocking framework

## Testing

### Test Structure

- **Framework**: JUnit 4 + AssertJ + Mockito
- **Location**: `src/test/java` in each module
- **Coverage**: JaCoCo plugin (reports in `target/site/jacoco/`)

### Core Module Tests

The `core` module has 132+ test methods covering:
- Utilities (matchers, string utils, type rendering)
- Commands (basic commands like grep)
- Shell/CLI components
- Configuration and security
- Bytecode enhancement

### Running Tests

```bash
# Run all tests
./mvnw clean test

# Skip tests during build
./mvnw clean package -DskipTests

# Run tests for specific module
cd core && ../mvnw test
```

### CI/CD

GitHub Actions workflows (`.github/workflows/`):
- Tests on JDK 7-14
- Full build with `-P full` profile
- Separate vmtool build workflow
- CodeQL security analysis

## Code Conventions

### Architecture Patterns

1. **Command Pattern**
   - All diagnostic commands extend base command classes
   - Organized by complexity:
     - `basic1000`: Basic commands (help, cat, echo, grep, pwd, session, history, keymap, cls, reset, version, quit, stop, shutdown)
     - `klass100`: Class-related commands (jad, sc, sm, classloader, dump, redefine, retransform, mc)
     - `monitor200`: Monitoring/tracing (trace, watch, monitor, stack, tt, thread, dashboard, profiler, jfr, logger, mbean, ognl, heapdump, vmoption, perfcounter, sysenv, sysprop, getstatic, vmtool)
   - Annotation-based CLI configuration

2. **Advice/Interceptor Pattern**
   - `advisor/` package implements bytecode weaving
   - `AdviceListener` interface for method interception
   - Specialized listeners:
     - `TraceAdviceListener` - For trace command
     - `WatchAdviceListener` - For watch command
     - `MonitorAdviceListener` - For monitor command
     - `StackAdviceListener` - For stack command
     - `TimeTunnelAdviceListener` - For tt command

3. **Shell/Terminal Abstraction**
   - Terminal I/O abstraction via termd library
   - Session management for multiple concurrent clients
   - Protocol support: WebSocket and Telnet

4. **Dependency Isolation**
   - Spy classes loaded in bootstrap classloader
   - Core uses custom `ArthasClassloader`
   - Shade plugin relocates conflicting dependencies
   - Common module has ZERO external dependencies

### Naming Conventions

- **Test classes**: `*Test.java`
- **Commands**: `*Command.java`
- **Listeners**: `*Listener.java` or `*AdviceListener.java`
- **Utils**: `*Utils.java` or `*Util.java`
- **Matchers**: `*Matcher.java`
- **Handlers**: `*Handler.java`

### Package Organization

- **Base package**: `com.taobao.arthas`
- **Module packages**:
  - `com.taobao.arthas.common.*` - Common utilities
  - `com.taobao.arthas.core.*` - Core functionality
  - `com.taobao.arthas.agent.*` - Agent implementation
  - `com.taobao.arthas.boot.*` - Bootstrap launcher
  - `com.taobao.arthas.client.*` - Client implementation

### Code Quality

- JaCoCo code coverage enabled
- GitHub Actions CI on multiple JDK versions
- CodeQL security scanning
- No external dependencies in `common` module (strictly enforced)

## Common Development Tasks

### Adding a New Command

1. **Create command class** in appropriate package:
   - `core/src/main/java/com/taobao/arthas/core/command/basic1000/` (basic)
   - `core/src/main/java/com/taobao/arthas/core/command/klass100/` (class-related)
   - `core/src/main/java/com/taobao/arthas/core/command/monitor200/` (monitoring)

2. **Extend base command class**:
   ```java
   @Name("mycommand")
   @Summary("My command summary")
   @Description("Detailed description")
   public class MyCommand extends AnnotatedCommand {
       @Override
       public void process(CommandProcess process) {
           // Implementation
       }
   }
   ```

3. **Add command to command resolver** (if needed)

4. **Write tests** in `core/src/test/java/`

5. **Update documentation** in `site/src/site/sphinx/en/commands.md` and `site/src/site/sphinx/en/mycommand.md`

### Modifying Bytecode Instrumentation

1. **Advice listeners** are in `core/src/main/java/com/taobao/arthas/core/advisor/`

2. **Weaving logic** is in `AdviceWeaver.java`

3. **Test carefully** - bytecode changes affect production JVMs

### Adding Dependencies

1. **Update `pom.xml`** in root for version management (in `<dependencyManagement>`)

2. **Add to module `pom.xml`** as needed

3. **Consider shading** if dependency might conflict with target application

4. **NEVER add dependencies to `common` module**

### Debugging Arthas

See [Issue #222](https://github.com/alibaba/arthas/issues/222) for detailed IDEA setup.

Quick steps:
1. Build with `./as-package.sh`
2. Attach debugger to Arthas agent process
3. Set breakpoints in command classes or advisors

## Release Process

**Note**: This is for maintainers only. Based on CONTRIBUTING.md.

### Pre-release Checklist

1. Update version in:
   - `bin/as.sh` (version and date)
   - `boot/src/main/java/com/taobao/arthas/boot/Bootstrap.java`
   - `Dockerfile` (both variants)

2. Update local Maven `settings.xml` with credentials

### Release Steps

1. **Build and deploy to Maven Central**:
   ```bash
   mvn clean deploy -DskipTests -P full -P release
   ```

2. **Sonatype Nexus**:
   - Login to https://oss.sonatype.org/
   - Navigate to "Staging Repositories"
   - Close your staging repository
   - Release it

3. **Verify Maven Central sync**:
   - Check: https://repo1.maven.org/maven2/com/taobao/arthas/arthas-packaging/
   - Check Aliyun mirror (may have delay):
     https://maven.aliyun.com/repository/public/com/taobao/arthas/arthas-packaging/

4. **Git tagging**:
   ```bash
   git tag -a v3.x.x -m "Release version 3.x.x"
   git push origin v3.x.x
   ```

5. **Update gh-pages branch**:
   - Update `arthas-boot.jar`, `math-game.jar`, `as.sh`
   - Download `doc.zip` and extract to update documentation

6. **Update Docker images**:
   ```bash
   docker build . --build-arg ARTHAS_VERSION=3.x.x -t hengyunabc/arthas:3.x.x
   docker tag hengyunabc/arthas:3.x.x hengyunabc/arthas:latest
   docker push hengyunabc/arthas:3.x.x
   docker push hengyunabc/arthas:latest

   docker build . --build-arg ARTHAS_VERSION=3.x.x -f Dockerfile-No-Jdk \
     -t hengyunabc/arthas:3.x.x-no-jdk
   docker push hengyunabc/arthas:3.x.x-no-jdk
   ```

7. **Update documentation**:
   - Update README.md with new features
   - Update release page with issue list and changes
   - Update internal version tracking

### Sphinx Documentation Build Issues

If `sphinx-maven-plugin` download fails:

```bash
# Download sphinx binary manually
wget https://github.com/hengyunabc/sphinx-binary/releases/download/v0.4.0.1/sphinx.osx-x86_64 \
  -O /tmp/sphinx.osx-x86_64
chmod +x /tmp/sphinx.osx-x86_64

# Build with local sphinx
./mvnw clean package -DskipTests -P full -Dsphinx.binUrl=file:/tmp/sphinx.osx-x86_64
```

## Important Files and Directories

### Configuration Files

- `pom.xml` - Root POM with module definitions and dependency versions
- `{module}/pom.xml` - Module-specific POMs
- `logback.xml` - Logging configuration (in packaging)
- `arthas.properties` - Arthas configuration (in packaging)
- `.travis.yml` - Travis CI configuration (legacy, now using GitHub Actions)
- `.github/workflows/*.yml` - GitHub Actions workflows

### Build Scripts

- `as-package.sh` - Local development packaging script
- `bin/as.sh` - Arthas launcher script (Unix)
- `bin/as.bat` - Arthas launcher script (Windows)
- `bin/install.sh` - Installation script
- `bin/install-local.sh` - Local installation
- `mvnw` / `mvnw.cmd` - Maven wrapper

### Documentation

- `README.md` - Main project documentation (English)
- `README_CN.md` - Chinese documentation
- `CONTRIBUTING.md` - Contribution guide (bilingual)
- `site/src/site/sphinx/` - Sphinx documentation source
- `site/src/site/sphinx/en/` - English documentation
- `site/src/site/sphinx/zh/` - Chinese documentation
- `TODO.md` - Project TODO list
- `USERS.md` - Known users list

### Key Source Files

**Core Entry Points**:
- `agent/src/main/java/com/taobao/arthas/agent334/AgentBootstrap.java` - Agent entry
- `boot/src/main/java/com/taobao/arthas/boot/Bootstrap.java` - Bootstrap launcher
- `core/src/main/java/com/taobao/arthas/core/Arthas.java` - Core main class
- `client/src/main/java/com/taobao/arthas/client/TelnetConsole.java` - Client entry

**Key Implementation Files**:
- `core/src/main/java/com/taobao/arthas/core/advisor/AdviceWeaver.java` - Bytecode weaving
- `core/src/main/java/com/taobao/arthas/core/shell/` - Shell framework
- `core/src/main/java/com/taobao/arthas/core/server/` - Server implementation
- `spy/src/main/java/java/arthas/SpyAPI.java` - Spy API (note: in `java` package)

## Working with AI Assistants

### When Exploring Code

1. **Use file path references** with line numbers: `core/src/main/java/com/taobao/arthas/core/Arthas.java:45`

2. **Understand module boundaries**:
   - Changes to `spy` affect bootstrap classloader
   - Changes to `core` affect main diagnostic engine
   - Changes to `common` must not introduce dependencies

3. **Test impact**:
   - Bytecode changes require extensive testing
   - Command changes should include test cases
   - Build changes should be tested across JDK versions

### When Making Changes

1. **Always run tests** after modifications:
   ```bash
   ./mvnw clean test
   ```

2. **Test locally** before committing:
   ```bash
   ./as-package.sh
   ./bin/as.sh --use-version {your-version}
   ```

3. **Check for dependency conflicts**:
   - Arthas runs inside target applications
   - Dependencies must be shaded/relocated
   - Common module must remain dependency-free

4. **Follow existing patterns**:
   - Command pattern for new commands
   - Advice/Listener pattern for bytecode instrumentation
   - Consistent naming conventions

### When Debugging Issues

1. **Check module first**:
   - Agent issues → `agent/` module
   - Command issues → `core/src/main/java/com/taobao/arthas/core/command/`
   - Bytecode issues → `core/src/main/java/com/taobao/arthas/core/advisor/`

2. **Look for related tests**:
   - Tests often demonstrate intended usage
   - Located in `{module}/src/test/java/`

3. **Check issue tracker**:
   - https://github.com/alibaba/arthas/issues
   - Many issues have detailed troubleshooting steps

## Git Workflow

### Branch Strategy

- **Main branch**: `master`
- **Feature branches**: `feature/{name}` or `fix/{name}`
- **Release branches**: `release/{version}`

### Commit Guidelines

- Clear, descriptive commit messages
- Reference issue numbers: `Fix #123: Description`
- One logical change per commit

### Pull Request Process

1. Fork repository
2. Create feature branch
3. Make changes with tests
4. Update documentation if needed
5. Submit PR with description
6. Address review comments
7. Maintainers will merge

## Resources

- **Official Docs**: https://arthas.aliyun.com/doc/en
- **GitHub**: https://github.com/alibaba/arthas
- **Issues**: https://github.com/alibaba/arthas/issues
- **Online Tutorials**: https://arthas.aliyun.com/doc/arthas-tutorials.html
- **User Cases**: https://github.com/alibaba/arthas/issues?q=label%3Auser-case
- **FAQ**: https://arthas.aliyun.com/doc/en/faq

## Notes for AI Assistants

1. **JDK Compatibility**: Remember that runtime supports JDK 6+, but build requires JDK 7+. Code must be compatible with Java 6 language features (except where JDK 7 is required, like BufferPoolMXBean).

2. **Dependency Shading**: Always consider dependency shading when adding new dependencies. Conflicts with target applications can cause issues.

3. **Bytecode Instrumentation**: Changes to bytecode weaving are sensitive. Test thoroughly before deployment.

4. **Module Dependencies**:
   - `common` → no dependencies
   - `spy` → minimal dependencies (bootstrap classloader)
   - `core` → depends on common, spy, and external libraries (shaded)

5. **Documentation**: Bilingual (English/Chinese) documentation is maintained. Update both when adding features.

6. **Testing**: JaCoCo coverage is tracked. Maintain or improve coverage with new code.

7. **Version Format**: Local development versions use timestamp suffix: `3.5.2.20231116161808`

---

**Last Updated**: November 16, 2025
**Arthas Version**: 3.5.2
**Maintainers**: See CONTRIBUTING.md for release process

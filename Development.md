# Renegade BBS Development Guide

This guide covers contributing to Renegade BBS development, extending functionality, and understanding the codebase.

## Table of Contents

- [Getting Started with Development](#getting-started-with-development)
- [Development Environment Setup](#development-environment-setup)
- [Codebase Overview](#codebase-overview)
- [Contributing Code](#contributing-code)
- [Creating Door Programs](#creating-door-programs)
- [Modifying Core BBS](#modifying-core-bbs)
- [Testing and Debugging](#testing-and-debugging)
- [Documentation Standards](#documentation-standards)
- [Release Process](#release-process)

## Getting Started with Development

### Prerequisites

**Knowledge Requirements:**
- Pascal programming language (Turbo Pascal/Free Pascal)
- DOS programming concepts
- BBS architecture and terminology
- File I/O and database concepts
- Network programming basics

**Recommended Experience:**
- Familiarity with bulletin board systems
- Understanding of serial communications
- Experience with DOS/command-line environments
- Version control (Git) knowledge

### Project Resources

**GitHub Repository:**
- **Main Repository**: https://github.com/fluhartyml/RenegadeBBS
- **Original Repository**: https://github.com/leewoodridge/RenegadeBBS
- **Issue Tracker**: Report bugs and request features
- **Pull Requests**: Submit code contributions

**Official Resources:**
- **Website**: http://www.rgbbs.info
- **Changelog**: Track development history
- **Community Forums**: Connect with developers

**Development Team:**
The Renegade Development Team includes:
- Cott Lang (original author)
- Patrick Spence
- Gary Hall
- Jeff Herrings
- T.J. McMillen
- Chris Hoppman
- Lee Palmer
- Lee Woodridge
- Active community contributors (join us!)

## Development Environment Setup

### Installing Compilers

#### Turbo Pascal 7.0 (Historical Accuracy)

Turbo Pascal 7.0 is the original development environment:

1. **Obtain Turbo Pascal 7.0**
   - Abandonware, freely available online
   - Legal status: No longer commercially sold

2. **Install in DOSBox**
   ```
   dosbox
   mount c: /path/to/turbo-pascal
   c:
   install.exe
   ```

3. **Configure Environment**
   - Set memory limits for compilation
   - Configure paths for libraries
   - Set up editor preferences

4. **Verify Installation**
   ```
   tpc
   ```
   Should display Turbo Pascal compiler version

#### Free Pascal (Modern Alternative)

Free Pascal is a modern, compatible alternative:

**Linux Installation:**
```bash
sudo apt-get update
sudo apt-get install fpc fp-ide fp-docs
```

**Windows Installation:**
1. Download from https://www.freepascal.org/
2. Run installer
3. Add to PATH environment variable

**macOS Installation:**
```bash
brew install fpc
```

**Verify Installation:**
```bash
fpc -version
```

### Setting Up Repository

**Clone Repository:**
```bash
git clone https://github.com/fluhartyml/RenegadeBBS.git
cd RenegadeBBS
```

**Explore Structure:**
```bash
ls -R
```

**Read Documentation:**
```bash
cat README.MD
```

### Development Tools

**Text Editors:**
- **Turbo Pascal IDE**: Integrated development environment
- **VS Code**: Modern editor with Pascal extensions
- **Vim/Emacs**: Advanced text editors
- **Notepad++**: Windows text editor

**VS Code Pascal Extensions:**
```bash
code --install-extension alefragnani.pascal
code --install-extension alefragnani.pascal-formatter
```

**Debugging Tools:**
- Turbo Debugger (TD.EXE)
- Free Pascal debugger (GDB)
- Log file analysis
- Print/WriteLn debugging

**Version Control:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Codebase Overview

### Directory Structure

```
RenegadeBBS/
├── SOURCE/              # Pascal source code
│   ├── *.PAS           # Main program files
│   ├── *.INC           # Include files
│   └── *.TPU           # Compiled units
├── DOCS/               # Documentation
├── DATA/               # Runtime data files
├── MENUS/              # Menu definition files
├── ANSI/               # ANSI graphics
└── README.MD           # Project readme
```

### Source Code Organization

**Main Program Files:**
- `RENEGADE.PAS` - Main BBS program
- `RGCONFIG.PAS` - Configuration utility
- `RGUTIL.PAS` - Utility programs

**Core Units:**
- `COMMON.PAS` - Common data structures and types
- `CUSER.PAS` - User account management
- `MSGS.PAS` - Message base handling
- `FILES.PAS` - File area management
- `DOORS.PAS` - Door game interface
- `NETWORK.PAS` - Network communications
- `TERMINAL.PAS` - Terminal I/O

**Support Units:**
- `SYSOP.PAS` - Sysop functions
- `EVENTS.PAS` - Event scheduler
- `STATS.PAS` - Statistics tracking
- `LOGS.PAS` - Logging system
- `ARCHIVE.PAS` - Archive handling
- `PROTOCOL.PAS` - File transfer protocols

### Key Data Structures

**User Record:**
```pascal
type
  UserRecord = record
    Name: String[30];
    RealName: String[30];
    Password: String[15];
    SecurityLevel: Byte;
    AccessFlags: set of 'A'..'Z';
    TimeBankBalance: Integer;
    Uploads, Downloads: LongInt;
    UploadK, DownloadK: LongInt;
    MessagePosted, MessageRead: LongInt;
    LastCall: LongInt;
    TotalCalls: Integer;
    { ... additional fields ... }
  end;
```

**Message Record:**
```pascal
type
  MessageRecord = record
    Number: Integer;
    FromUser: String[30];
    ToUser: String[30];
    Subject: String[60];
    DateTime: LongInt;
    Flags: Byte;
    TextOffset: LongInt;
    TextLength: Integer;
    { ... additional fields ... }
  end;
```

**File Record:**
```pascal
type
  FileRecord = record
    FileName: String[12];
    Description: String[60];
    ExtendedDesc: Integer;
    FileSize: LongInt;
    UploadDate: LongInt;
    Downloads: Integer;
    Uploader: String[30];
    Rating: Byte;
    { ... additional fields ... }
  end;
```

### Coding Conventions

**Naming Conventions:**
- **Procedures/Functions**: PascalCase (e.g., `ReadMessage`, `ValidateUser`)
- **Variables**: camelCase (e.g., `userName`, `messageCount`)
- **Constants**: UPPER_CASE (e.g., `MAX_USERS`, `DEFAULT_LEVEL`)
- **Types**: PascalCase with suffix (e.g., `UserRecord`, `MessageArray`)

**Code Style:**
```pascal
{ Function description }
function CalculateRatio(uploads, downloads: LongInt): Real;
var
  ratio: Real;
begin
  if downloads = 0 then
    ratio := 0.0
  else
    ratio := uploads / downloads;

  CalculateRatio := ratio;
end;
```

**Comments:**
```pascal
{ Single-line comment }

{
  Multi-line comment
  explaining complex logic
}

{ TODO: Feature to implement }
{ FIXME: Bug to fix }
{ NOTE: Important information }
```

## Contributing Code

### Contribution Workflow

**1. Fork Repository:**
```bash
# On GitHub, click "Fork" button
git clone https://github.com/YOUR-USERNAME/RenegadeBBS.git
cd RenegadeBBS
```

**2. Create Branch:**
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

**3. Make Changes:**
- Write code following conventions
- Add comments and documentation
- Test thoroughly

**4. Commit Changes:**
```bash
git add .
git commit -m "Add feature: description of change"
```

**5. Push to GitHub:**
```bash
git push origin feature/your-feature-name
```

**6. Create Pull Request:**
- Go to GitHub repository
- Click "New Pull Request"
- Describe changes
- Reference related issues
- Wait for review

### Contribution Guidelines

**Code Quality:**
- Follow existing code style
- Add meaningful comments
- Write clear commit messages
- Test all changes
- Document new features

**Commit Messages:**
```
Format: <type>: <description>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code formatting
- refactor: Code restructuring
- test: Test additions
- chore: Maintenance tasks

Example:
feat: Add support for SSH connections
fix: Correct message thread linking bug
docs: Update installation instructions
```

**Pull Request Template:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
- Describe testing performed
- List test cases
- Note any platform-specific issues

## Checklist
- [ ] Code follows style guidelines
- [ ] Comments added/updated
- [ ] Documentation updated
- [ ] Tested on multiple platforms
- [ ] No new warnings/errors
```

### Code Review Process

**Review Criteria:**
1. **Functionality**: Does it work as intended?
2. **Code Quality**: Is it well-written and maintainable?
3. **Testing**: Has it been adequately tested?
4. **Documentation**: Is it properly documented?
5. **Compatibility**: Does it maintain backward compatibility?

**Addressing Feedback:**
```bash
# Make requested changes
git add .
git commit -m "Address review feedback"
git push origin feature/your-feature-name
```

**Merging:**
- Approved by maintainers
- All tests passing
- No merge conflicts
- Squash commits if requested

## Creating Door Programs

### Door Program Basics

Door programs are external applications that run from the BBS.

**Dropfile Formats:**

**DOOR.SYS** (Most common):
```
COM1:                    { Communication port }
9600                     { Baud rate }
8                        { Parity }
1                        { Node number }
N                        { DCD checking }
Y                        { Printer toggle }
Y                        { Page bell }
Y                        { Caller alarm }
User Name                { User's name }
City, State              { Location }
555-1234                 { Phone }
555-5678                 { Data phone }
PASSWORD                 { Password }
50                       { Security level }
99                       { Time remaining }
-1                       { Emulation }
1                        { Current conference }
01/01/2024               { Expiration date }
0                        { User record number }
A                        { Default protocol }
0                        { Uploads }
0                        { Downloads }
0                        { Daily download K }
999999                   { Daily download limit }
01/01/2024               { Birthdate }
C:\RENEGADE\DATA         { Path to files }
C:\RENEGADE\GEN          { Path to messages }
SYSOP                    { Sysop name }
SYSOP                    { Sysop handle }
00:00                    { Event time }
Y                        { Error correction }
Y                        { ANSI }
Y                        { Record lock }
7                        { BBS color }
99                       { Time credit }
23:59                    { Last call }
9999                     { Max daily files }
0                        { Files today }
0                        { Uploads today K }
0                        { Downloads today K }
User's comment           { User comment }
0                        { Doors opened }
0                        { Messages left }
```

**DORINFO1.DEF** (Alternative):
```
Renegade BBS             { BBS name }
Sysop Name               { Sysop name }
User Name                { User's name }
COM1                     { Comm port }
9600 BAUD,N,8,1         { Connection }
0                        { Network type }
User Name                { User name again }
City, State              { Location }
50                       { Security level }
99                       { Time remaining }
-1                       { Emulation }
```

### Sample Door Program

**Pascal Door Template:**
```pascal
program SampleDoor;

uses
  Crt, Dos;

type
  DoorSysRecord = record
    CommPort: String[4];
    BaudRate: String[6];
    Parity: String[1];
    NodeNumber: String[3];
    UserName: String[30];
    SecurityLevel: Integer;
    TimeRemaining: Integer;
    ANSI: Boolean;
  end;

var
  DoorData: DoorSysRecord;

{ Read DOOR.SYS dropfile }
procedure ReadDropfile;
var
  f: Text;
  line: String;
begin
  Assign(f, 'DOOR.SYS');
  Reset(f);

  ReadLn(f, DoorData.CommPort);
  ReadLn(f, DoorData.BaudRate);
  { ... read remaining fields ... }

  Close(f);
end;

{ Write to communication port }
procedure WriteCom(s: String);
begin
  { Implement serial I/O or use fossil driver }
  Write(s);  { Simplified for example }
end;

{ Main door program }
procedure RunDoor;
var
  ch: Char;
  running: Boolean;
begin
  ClrScr;
  WriteCom('Welcome to Sample Door!' + #13#10);
  WriteCom('Press Q to quit' + #13#10);

  running := True;
  while running do
  begin
    if KeyPressed then
    begin
      ch := ReadKey;
      case UpCase(ch) of
        'Q': running := False;
        { ... handle other keys ... }
      end;
    end;
  end;
end;

{ Entry point }
begin
  ReadDropfile;
  RunDoor;
end.
```

**C Door Template:**
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char commPort[5];
    int baudRate;
    char userName[31];
    int securityLevel;
    int timeRemaining;
    int ansi;
} DoorSysData;

void readDropfile(DoorSysData *data) {
    FILE *f = fopen("DOOR.SYS", "r");
    char line[256];

    fgets(data->commPort, sizeof(data->commPort), f);
    fscanf(f, "%d", &data->baudRate);
    /* ... read remaining fields ... */

    fclose(f);
}

void runDoor(DoorSysData *data) {
    printf("Welcome to Sample Door!\n");
    printf("User: %s\n", data->userName);
    printf("Security: %d\n", data->securityLevel);
    printf("Time: %d minutes\n", data->timeRemaining);

    /* Main door logic */
}

int main(void) {
    DoorSysData data;
    readDropfile(&data);
    runDoor(&data);
    return 0;
}
```

### Door Development Best Practices

**Time Management:**
```pascal
procedure CheckTimeRemaining;
var
  elapsed: Integer;
begin
  elapsed := (GetTickCount - StartTime) div 60000;
  TimeRemaining := InitialTime - elapsed;

  if TimeRemaining <= 0 then
  begin
    WriteLn('Time expired!');
    ExitDoor;
  end;

  if TimeRemaining <= 5 then
    WriteLn('Warning: ', TimeRemaining, ' minutes remaining');
end;
```

**ANSI Graphics:**
```pascal
procedure WriteANSI(s: String);
begin
  if UserData.ANSI then
    Write(s)
  else
    Write(StripANSI(s));
end;

function ColorCode(fg, bg: Byte): String;
begin
  ColorCode := #27 + '[' + IntToStr(fg) + ';' +
               IntToStr(bg + 40) + 'm';
end;
```

**Data Persistence:**
```pascal
procedure SaveDoorData;
var
  f: File of DoorDataRecord;
begin
  Assign(f, 'DOORDATA.DAT');
  {$I-}
  Reset(f);
  if IOResult <> 0 then
    Rewrite(f);
  {$I+}

  Seek(f, UserRecord);
  Write(f, DoorData);
  Close(f);
end;
```

**Error Handling:**
```pascal
procedure SafeFileOperation;
begin
  {$I-}  { Turn off I/O checking }
  Assign(f, FileName);
  Reset(f);
  {$I+}  { Turn on I/O checking }

  if IOResult <> 0 then
  begin
    WriteLn('Error: Cannot open file');
    Exit;
  end;

  { Proceed with file operations }
  Close(f);
end;
```

## Modifying Core BBS

### Understanding Module Structure

**Adding New Feature:**

1. **Plan the Feature**
   - Define requirements
   - Design data structures
   - Plan user interface
   - Consider compatibility

2. **Modify Data Structures** (COMMON.PAS)
```pascal
type
  { Add new fields to existing records }
  UserRecordExtended = record
    { ... existing fields ... }
    NewFeatureData: Integer;
    NewFeatureFlag: Boolean;
  end;
```

3. **Implement Core Logic**
```pascal
{ In appropriate unit (e.g., NEWFEATURE.PAS) }
unit NewFeature;

interface

procedure InitializeFeature;
procedure ProcessFeature;

implementation

uses Common, CUser, Terminal;

procedure InitializeFeature;
begin
  { Initialization code }
end;

procedure ProcessFeature;
begin
  { Feature implementation }
end;

end.
```

4. **Add Menu Integration** (MENUS/)
```
# Add to menu definition file
F:New Feature:NewFeature:50:A
```

5. **Update Configuration** (RGCONFIG.PAS)
```pascal
{ Add configuration options }
procedure ConfigureNewFeature;
begin
  { Configuration interface }
end;
```

### Database Modifications

**Adding Fields to User Database:**
```pascal
{ 1. Update UserRecord type }
type
  UserRecord = record
    { ... existing fields ... }
    NewField: Integer;
  end;

{ 2. Update database version }
const
  DATABASE_VERSION = 2;  { Increment version }

{ 3. Create migration procedure }
procedure MigrateUserDatabase;
var
  oldFile, newFile: File;
  oldRec: OldUserRecord;
  newRec: UserRecord;
begin
  { Read old format }
  { Convert to new format }
  { Write new format }
end;
```

**Message Base Modifications:**
```pascal
{ Add new message types }
const
  MSG_TYPE_LOCAL = 0;
  MSG_TYPE_ECHO = 1;
  MSG_TYPE_NET = 2;
  MSG_TYPE_GROUP = 3;
  MSG_TYPE_NEW = 4;  { New type }

{ Update message handling }
procedure ProcessMessage(msgType: Byte);
begin
  case msgType of
    MSG_TYPE_LOCAL: HandleLocal;
    MSG_TYPE_ECHO: HandleEcho;
    MSG_TYPE_NET: HandleNet;
    MSG_TYPE_GROUP: HandleGroup;
    MSG_TYPE_NEW: HandleNewType;  { New handler }
  end;
end;
```

### Protocol Additions

**Adding New File Transfer Protocol:**

1. **Create Protocol Handler**
```pascal
unit NewProtocol;

interface

function UploadFile(var fileName: String): Boolean;
function DownloadFile(fileName: String): Boolean;

implementation

function UploadFile(var fileName: String): Boolean;
begin
  { Protocol implementation }
end;

function DownloadFile(fileName: String): Boolean;
begin
  { Protocol implementation }
end;

end.
```

2. **Register Protocol**
```pascal
{ In PROTOCOL.PAS }
procedure RegisterProtocol;
begin
  Protocol.Name := 'NewProtocol';
  Protocol.UploadProc := @UploadFile;
  Protocol.DownloadProc := @DownloadFile;
  Protocol.HotKey := 'N';
  Protocol.Batch := True;

  AddProtocol(Protocol);
end;
```

3. **Add Configuration**
```pascal
{ In RGCONFIG.PAS }
procedure ConfigureProtocols;
begin
  { Add new protocol to configuration }
end;
```

## Testing and Debugging

### Unit Testing

**Test Framework:**
```pascal
unit Tests;

interface

procedure RunAllTests;

implementation

procedure TestUserValidation;
var
  user: UserRecord;
begin
  { Setup }
  user.Name := 'TestUser';
  user.Password := 'password';

  { Test }
  if ValidateUser(user) then
    WriteLn('PASS: User validation')
  else
    WriteLn('FAIL: User validation');
end;

procedure RunAllTests;
begin
  WriteLn('Running tests...');
  TestUserValidation;
  { ... more tests ... }
  WriteLn('Tests complete.');
end;

end.
```

### Integration Testing

**Test Multi-Node Operation:**
```bash
# Start multiple instances
start dosbox renegade.exe /N1
start dosbox renegade.exe /N2
start dosbox renegade.exe /N3

# Test:
# - Inter-node chat
# - Resource locking
# - Concurrent file access
# - Message posting
```

**Test File Transfers:**
```
# Test each protocol
# - Upload file
# - Download file
# - Batch transfers
# - Resume capability
# - Error handling
```

**Test Door Games:**
```
# For each door:
# - Launch door
# - Play/use door
# - Return to BBS
# - Check data persistence
# - Verify time tracking
```

### Debugging Techniques

**Log File Debugging:**
```pascal
procedure DebugLog(msg: String);
var
  f: Text;
begin
  Assign(f, 'DEBUG.LOG');
  {$I-} Append(f); {$I+}
  if IOResult <> 0 then
    Rewrite(f);

  WriteLn(f, DateTimeToStr(Now), ': ', msg);
  Close(f);
end;
```

**Trace Execution:**
```pascal
procedure TraceEnter(funcName: String);
begin
  DebugLog('ENTER: ' + funcName);
end;

procedure TraceExit(funcName: String);
begin
  DebugLog('EXIT: ' + funcName);
end;

function MyFunction: Integer;
begin
  TraceEnter('MyFunction');
  { ... function code ... }
  TraceExit('MyFunction');
end;
```

**Memory Debugging:**
```pascal
{$R+}  { Range checking }
{$Q+}  { Overflow checking }
{$S+}  { Stack checking }

{ Monitor heap }
procedure CheckHeap;
begin
  WriteLn('Free memory: ', MemAvail);
  WriteLn('Heap size: ', HeapSize);
end;
```

## Documentation Standards

### Code Documentation

**Function/Procedure Headers:**
```pascal
{
  Function: CalculateUserRatio

  Purpose: Calculate upload/download ratio for user

  Parameters:
    user - User record containing statistics

  Returns:
    Ratio as real number (uploads / downloads)
    Returns 0.0 if no downloads

  Example:
    ratio := CalculateUserRatio(currentUser);

  Notes:
    Division by zero is handled

  Author: Your Name
  Date: 2024-01-01
  Modified: 2024-01-15 - Added zero check
}
function CalculateUserRatio(user: UserRecord): Real;
```

**Inline Comments:**
```pascal
{ Check if user has sufficient security }
if user.SecurityLevel >= REQUIRED_LEVEL then
begin
  { Grant access to feature }
  AllowAccess := True;

  { Log access for auditing }
  LogAccess(user.Name, 'FeatureName');
end;
```

### User Documentation

**Feature Documentation Template:**
```markdown
# Feature Name

## Overview
Brief description of feature

## Usage
How to use the feature

## Configuration
How to configure

## Examples
Usage examples

## Troubleshooting
Common issues and solutions

## See Also
Related features/docs
```

**Update README:**
- Add new features to feature list
- Update version number
- Note breaking changes
- Add configuration examples

## Release Process

### Version Numbering

**Semantic Versioning:**
```
MAJOR.MINOR.PATCH

MAJOR: Breaking changes
MINOR: New features (backward compatible)
PATCH: Bug fixes

Example: 1.2.3
```

### Pre-Release Checklist

- [ ] All tests passing
- [ ] Code reviewed
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Version number incremented
- [ ] Backward compatibility verified
- [ ] Migration tools created (if needed)

### Creating Release

**1. Update Version:**
```pascal
const
  VERSION_MAJOR = 1;
  VERSION_MINOR = 2;
  VERSION_PATCH = 3;
  VERSION_STRING = '1.2.3';
```

**2. Update Changelog:**
```markdown
## [1.2.3] - 2024-01-15

### Added
- New feature descriptions

### Changed
- Modified feature descriptions

### Fixed
- Bug fix descriptions

### Deprecated
- Features being phased out

### Removed
- Removed features

### Security
- Security fixes
```

**3. Tag Release:**
```bash
git tag -a v1.2.3 -m "Release version 1.2.3"
git push origin v1.2.3
```

**4. Create GitHub Release:**
- Go to repository releases
- Create new release
- Select tag
- Add release notes
- Attach compiled binaries
- Publish release

### Post-Release

- Monitor for bug reports
- Respond to user feedback
- Plan next release
- Update documentation site

## Community

**Join Development:**
The Renegade BBS project welcomes new contributors. We're actively looking for:

- **Pascal Developers**: Core BBS development
- **Documentation Writers**: Improve docs and guides
- **Testers**: Test features and report bugs
- **Door Developers**: Create new door programs
- **BBS Historians**: Preserve BBS knowledge

**Communication:**
- GitHub Issues: Bug reports and feature requests
- Pull Requests: Code contributions
- Community Forums: Discussion and support

**Recognition:**
All contributors are recognized in:
- CONTRIBUTORS file
- Release notes
- Project credits

## Additional Resources

- [User Guide](User-Guide.md) - Operating the BBS
- [Technical Details](Technical-Details.md) - Architecture deep dive
- [Troubleshooting](Troubleshooting.md) - Problem solving
- [Features](Features.md) - Complete feature list

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

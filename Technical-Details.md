# Renegade BBS Technical Details

This document provides in-depth technical information about Renegade BBS architecture, implementation, and internals.

## Table of Contents

- [System Architecture](#system-architecture)
- [Programming Language and Tools](#programming-language-and-tools)
- [Data Structures](#data-structures)
- [File Formats](#file-formats)
- [Communication Protocols](#communication-protocols)
- [Multi-Node Architecture](#multi-node-architecture)
- [Message Base Implementation](#message-base-implementation)
- [File Management System](#file-management-system)
- [Security Architecture](#security-architecture)
- [Network Integration](#network-integration)
- [Performance Optimization](#performance-optimization)
- [Historical Context](#historical-context)

## System Architecture

### Overall Design

Renegade BBS follows a modular, event-driven architecture:

```
┌─────────────────────────────────────────┐
│         User Interface Layer            │
│  (Terminal I/O, ANSI, Menu System)      │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│        Application Layer                │
│  (Messages, Files, Doors, Chat)         │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Business Logic Layer            │
│  (User Management, Security, Events)    │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│          Data Layer                     │
│  (File I/O, Database, Indexing)         │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│      Communication Layer                │
│  (Serial, Fossil, Telnet)               │
└─────────────────────────────────────────┘
```

### Core Components

**Main Executable (RENEGADE.EXE):**
- Entry point and main event loop
- User session management
- Command dispatcher
- Resource coordination

**Configuration Utility (RGCONFIG.EXE):**
- System configuration interface
- Database management tools
- Maintenance utilities
- Sysop administration

**External Programs:**
- Door game interface
- Network mail processors
- Archive utilities
- Protocol drivers

### Module Organization

**Core Modules:**
- `COMMON.PAS` - Shared data structures and constants
- `TERMINAL.PAS` - Terminal I/O and ANSI handling
- `CUSER.PAS` - User account management
- `MENUS.PAS` - Menu system and command routing

**Feature Modules:**
- `MSGS.PAS` - Message base operations
- `FILES.PAS` - File area management
- `DOORS.PAS` - Door program interface
- `CHAT.PAS` - Chat and communication
- `SYSOP.PAS` - Sysop functions

**Support Modules:**
- `DATABASE.PAS` - Database operations
- `PROTOCOL.PAS` - File transfer protocols
- `ARCHIVE.PAS` - Archive handling
- `NETWORK.PAS` - Network communications
- `EVENTS.PAS` - Event scheduler
- `LOGS.PAS` - Logging system

## Programming Language and Tools

### Pascal Language

**Turbo Pascal 7.0:**
- Original development platform
- Released by Borland in 1992
- DOS-based compiler
- Maximum executable size: 640KB
- Overlays for larger programs

**Language Features Used:**
- Strong typing
- Procedural programming
- Units (modules)
- Records (structures)
- Pointers
- File I/O
- Inline assembly (critical sections)

**Free Pascal Compatibility:**
- Modern open-source compiler
- Extended Pascal dialect
- Cross-platform support
- Larger memory models
- Active development

### Compiler Directives

**Common Directives:**
```pascal
{$A+}  { Word alignment }
{$B-}  { Short-circuit boolean evaluation }
{$D+}  { Debug information }
{$F+}  { Far calls }
{$I+}  { I/O checking }
{$L-}  { Local symbols }
{$N-}  { Numeric coprocessor }
{$O+}  { Optimization }
{$R-}  { Range checking (off for production) }
{$S+}  { Stack checking }
{$V+}  { Var-string checking }
```

**Conditional Compilation:**
```pascal
{$IFDEF DEBUG}
  WriteLn('Debug: Variable value = ', value);
{$ENDIF}

{$IFDEF WINDOWS}
  UseWinCrt;
{$ELSE}
  UseCrt;
{$ENDIF}
```

### Memory Management

**Memory Models:**
- **Tiny**: Code and data in one 64KB segment
- **Small**: Separate 64KB segments for code/data
- **Medium**: Multiple code segments, one data segment
- **Compact**: One code segment, multiple data segments
- **Large**: Multiple code and data segments
- **Huge**: Similar to large with enhanced pointer arithmetic

**Renegade Uses:**
- Large memory model for main program
- Dynamic memory allocation for buffers
- Heap management for temporary data
- Stack for local variables

**Memory Optimization:**
```pascal
{ Overlay system for large programs }
{$O OVERLAY1}
unit LargeFeature;

{ Dynamic allocation }
var
  buffer: ^array[1..32768] of Byte;
begin
  New(buffer);
  { ... use buffer ... }
  Dispose(buffer);
end;
```

## Data Structures

### User Record

**Structure Definition:**
```pascal
type
  UserFlagsType = (
    Flag_Deleted,      { User is deleted }
    Flag_NoRatio,      { Exempt from ratios }
    Flag_NoTime,       { Unlimited time }
    Flag_NoCaller,     { Hide from caller log }
    Flag_Ansi,         { ANSI terminal }
    Flag_Color,        { Color enabled }
    Flag_TempSysop,    { Temporary sysop access }
    Flag_Locked        { Account locked }
  );

  UserRecord = packed record
    Name: String[30];              { Username }
    RealName: String[30];          { Real name }
    Password: String[15];          { Encrypted password }
    Address: String[40];           { Street address }
    City: String[25];              { City }
    State: String[2];              { State/Province }
    Zip: String[10];               { ZIP/Postal code }
    Country: String[15];           { Country }
    Phone: String[12];             { Voice phone }
    DataPhone: String[12];         { Data phone }
    Email: String[60];             { Email address }
    BirthDate: LongInt;            { Birthday (timestamp) }
    Sex: Char;                     { Gender (M/F/O) }

    SecurityLevel: Byte;           { Security level 0-255 }
    AccessFlags: set of 'A'..'Z';  { Access flags }
    Flags: set of UserFlagsType;   { User flags }

    TimeBank: Integer;             { Banked time (minutes) }
    TimeToday: Integer;            { Time used today }
    TimeOn: LongInt;               { Login time (timestamp) }

    Uploads: Integer;              { Files uploaded }
    Downloads: Integer;            { Files downloaded }
    UploadK: LongInt;              { KB uploaded }
    DownloadK: LongInt;            { KB downloaded }

    MessagesPosted: Integer;       { Messages posted }
    MessagesRead: Integer;         { Messages read }

    LastCall: LongInt;             { Last call (timestamp) }
    FirstCall: LongInt;            { First call (timestamp) }
    TotalCalls: Integer;           { Total number of calls }

    LastMsgArea: Integer;          { Last message area }
    LastFileArea: Integer;         { Last file area }

    ScreenLength: Byte;            { Lines per screen }
    ScreenWidth: Byte;             { Columns per screen }

    DefaultProtocol: Char;         { Default protocol hotkey }

    Note: String[60];              { Sysop note about user }

    { Extended fields }
    Reserved: array[1..50] of Byte;  { Future expansion }
  end;
```

**User Database File:**
- Filename: `DATA\USERS.DAT`
- Record-based file
- Fixed-length records
- Direct access by record number
- Index file for name lookups

### Message Record

**Structure:**
```pascal
type
  MessageFlags = (
    Msg_Deleted,       { Message is deleted }
    Msg_Private,       { Private message }
    Msg_Received,      { Private message read }
    Msg_Permanent,     { Don't delete }
    Msg_Local,         { Local message }
    Msg_Echo,          { EchoMail message }
    Msg_Net,           { NetMail message }
    Msg_Validated      { Validated by sysop }
  );

  MessageHeader = packed record
    Number: Integer;               { Message number }
    FromUser: String[30];          { Sender }
    ToUser: String[30];            { Recipient }
    Subject: String[60];           { Subject line }
    DateTime: LongInt;             { Posted (timestamp) }
    ReadDate: LongInt;             { Read (timestamp) }
    ReplyTo: Integer;              { Message replying to }
    NextReply: Integer;            { Next in thread }
    TimesRead: Integer;            { Read count }
    Flags: set of MessageFlags;    { Message flags }
    TextStart: LongInt;            { Text offset in file }
    TextLength: Integer;           { Text length in bytes }
    NetAddress: String[40];        { Network address }
    Reserved: array[1..20] of Byte;
  end;

  MessageText = array[1..32000] of Char;
```

**Message Base Files:**
- `MSGS\AREA###.HDR` - Message headers
- `MSGS\AREA###.TXT` - Message text
- `MSGS\AREA###.IDX` - Index file

### File Record

**Structure:**
```pascal
type
  FileFlags = (
    File_Offline,      { File is offline }
    File_Free,         { Free download }
    File_NoRatio,      { Doesn't count toward ratio }
    File_Locked,       { Can't be deleted }
    File_Missing,      { File not found }
    File_Validated     { Validated by sysop }
  );

  FileRecord = packed record
    FileName: String[12];          { Filename (8.3 format) }
    Description: String[60];       { Short description }
    ExtDescription: Integer;       { Extended desc offset }
    FilePath: String[80];          { Full path to file }
    FileSize: LongInt;             { Size in bytes }
    FileDate: LongInt;             { Upload date }
    Uploader: String[30];          { Who uploaded }
    UploadNode: Byte;              { Upload node }
    Downloads: Integer;            { Download count }
    LastDownload: LongInt;         { Last download date }
    Rating: Byte;                  { User rating 0-10 }
    RatingCount: Integer;          { Number of ratings }
    PasswordHash: LongInt;         { Password hash (if any) }
    CreditCost: Integer;           { Download cost in credits }
    Flags: set of FileFlags;       { File flags }
    Reserved: array[1..30] of Byte;
  end;
```

**File Area Files:**
- `FILES\AREA###.DAT` - File records
- `FILES\AREA###.EXT` - Extended descriptions
- `FILES\AREA###.IDX` - Search index

## File Formats

### Configuration File (CONFIG.DAT)

**Binary Structure:**
```pascal
type
  ConfigRecord = packed record
    BBSName: String[50];           { BBS name }
    SysopName: String[30];         { Sysop name }
    Location: String[40];          { BBS location }
    Phone: String[15];             { BBS phone }

    DataPath: String[80];          { Data directory }
    MsgPath: String[80];           { Message directory }
    FilePath: String[80];          { File directory }
    MenuPath: String[80];          { Menu directory }
    AnsiPath: String[80];          { ANSI directory }
    DoorPath: String[80];          { Door directory }

    NumNodes: Byte;                { Number of nodes }
    DefaultSecLevel: Byte;         { New user security }
    DefaultTimeLimit: Integer;     { Daily time limit }

    FidoAddress: String[40];       { FidoNet address }
    NetworkName: String[30];       { Network name }

    { ... many more fields ... }

    Version: Integer;              { Config version }
    Reserved: array[1..256] of Byte;
  end;
```

### Menu Definition Format

**Text-based Format:**
```
# MAIN.MNU - Main Menu Definition

[MENU]
Title=Main Menu
Prompt=Main Command:
ANSI=MAINMENU.ANS
Security=10

[COMMAND:M]
Description=Read Messages
Function=MSG_READ
Security=10
Flags=

[COMMAND:F]
Description=File Areas
Function=FILE_AREA
Security=20
Flags=

[COMMAND:D]
Description=Door Games
Function=DOORS
Security=30
Flags=A

[COMMAND:G]
Description=Goodbye
Function=LOGOFF
Security=10
Flags=
```

### ANSI File Format

**Standard ANSI Escape Sequences:**
```
ESC[#m        - Set graphics mode
ESC[#;#H      - Cursor position
ESC[#A        - Cursor up
ESC[#B        - Cursor down
ESC[#C        - Cursor forward
ESC[#D        - Cursor back
ESC[2J        - Clear screen
ESC[K         - Clear to end of line

Color Codes:
30-37: Foreground colors
40-47: Background colors
0: Reset
1: Bright
5: Blink
```

**Renegade Pipe Codes:**
```
|00-|15  - Foreground colors
|16-|23  - Background colors
|RR     - Random color
|CL     - Clear screen
|PA     - Pause
```

## Communication Protocols

### Serial Communication

**Port Configuration:**
```pascal
const
  COM1_BASE = $3F8;
  COM2_BASE = $2F8;
  COM3_BASE = $3E8;
  COM4_BASE = $2E8;

procedure InitPort(port: Word; baud: LongInt);
var
  divisor: Word;
begin
  divisor := 115200 div baud;

  { Set divisor latch }
  Port[port + 3] := $80;
  Port[port] := Lo(divisor);
  Port[port + 1] := Hi(divisor);

  { 8N1, no parity }
  Port[port + 3] := $03;

  { Enable FIFO }
  Port[port + 2] := $C7;

  { Enable DTR/RTS }
  Port[port + 4] := $03;
end;
```

### Fossil Driver Interface

**Fossil Functions:**
```pascal
{ Fossil interrupt }
const
  FOSSIL_INT = $14;

{ Function codes }
const
  FOSSIL_INIT = $04;
  FOSSIL_DEINIT = $05;
  FOSSIL_WRITE_CHAR = $0B;
  FOSSIL_READ_CHAR = $0C;
  FOSSIL_STATUS = $03;

function FossilWriteChar(c: Char; port: Byte): Boolean;
var
  regs: Registers;
begin
  regs.AH := FOSSIL_WRITE_CHAR;
  regs.AL := Ord(c);
  regs.DX := port;
  Intr(FOSSIL_INT, regs);
  FossilWriteChar := (regs.AX and $FF00) = 0;
end;
```

### Telnet Protocol

**Telnet Negotiation:**
```pascal
const
  TELNET_IAC = 255;   { Interpret as command }
  TELNET_WILL = 251;  { Will option }
  TELNET_WONT = 252;  { Won't option }
  TELNET_DO = 253;    { Do option }
  TELNET_DONT = 254;  { Don't option }

  { Options }
  TELNET_ECHO = 1;
  TELNET_SUPPRESS_GA = 3;
  TELNET_TERMINAL_TYPE = 24;
  TELNET_NAWS = 31;   { Negotiate About Window Size }

procedure NegotiateTelnet;
begin
  { We will echo }
  SendTelnet([TELNET_IAC, TELNET_WILL, TELNET_ECHO]);

  { We will suppress go-ahead }
  SendTelnet([TELNET_IAC, TELNET_WILL, TELNET_SUPPRESS_GA]);

  { Request terminal type }
  SendTelnet([TELNET_IAC, TELNET_DO, TELNET_TERMINAL_TYPE]);
end;
```

## Multi-Node Architecture

### Node Coordination

**Node Lock Files:**
```pascal
type
  NodeLock = record
    NodeNumber: Byte;
    ProcessID: Word;
    UserName: String[30];
    StartTime: LongInt;
    Status: Byte;
  end;

function AcquireNodeLock(nodeNum: Byte): Boolean;
var
  lockFile: File of NodeLock;
  lock: NodeLock;
begin
  Assign(lockFile, Format('DATA\NODE%d.LOK', [nodeNum]));

  {$I-}
  Reset(lockFile);
  {$I+}

  if IOResult = 0 then
  begin
    { Lock exists, check if stale }
    Read(lockFile, lock);
    Close(lockFile);
    AcquireNodeLock := False;
  end
  else
  begin
    { Create lock }
    Rewrite(lockFile);
    lock.NodeNumber := nodeNum;
    lock.ProcessID := GetPID;
    lock.StartTime := GetTime;
    Write(lockFile, lock);
    Close(lockFile);
    AcquireNodeLock := True;
  end;
end;
```

### Inter-Node Communication

**Shared Memory:**
```pascal
type
  NodeMessage = record
    FromNode: Byte;
    ToNode: Byte;
    MessageType: Byte;
    MessageText: String[255];
    Timestamp: LongInt;
    Read: Boolean;
  end;

var
  NodeMessages: array[1..255] of NodeMessage;

procedure SendNodeMessage(toNode: Byte; msg: String);
var
  f: File of NodeMessage;
  nm: NodeMessage;
begin
  nm.FromNode := CurrentNode;
  nm.ToNode := toNode;
  nm.MessageText := msg;
  nm.Timestamp := GetTime;
  nm.Read := False;

  Assign(f, 'DATA\NODEMSG.DAT');
  {$I-} Reset(f); {$I+}
  if IOResult <> 0 then
    Rewrite(f);

  Seek(f, FileSize(f));
  Write(f, nm);
  Close(f);
end;
```

### Resource Locking

**Database Locking:**
```pascal
procedure LockRecord(var f: File; recNum: LongInt);
var
  lockStart: LongInt;
begin
  lockStart := GetTicks;

  repeat
    {$I-}
    Seek(f, recNum);
    { Try to lock record }
    {$I+}

    if IOResult = 0 then
      Exit;

    { Wait a bit }
    Delay(10);

  until (GetTicks - lockStart) > LOCK_TIMEOUT;

  raise Exception.Create('Record lock timeout');
end;
```

## Message Base Implementation

### Message Storage

**Two-File System:**

**Header File (*.HDR):**
```pascal
{ Fixed-size records for quick access }
type
  HeaderFile = File of MessageHeader;

procedure ReadHeader(area, msgNum: Integer; var hdr: MessageHeader);
var
  f: HeaderFile;
begin
  Assign(f, Format('MSGS\AREA%03d.HDR', [area]));
  Reset(f);
  Seek(f, msgNum - 1);
  Read(f, hdr);
  Close(f);
end;
```

**Text File (*.TXT):**
```pascal
{ Variable-length text storage }
type
  TextFile = File;

procedure ReadMessageText(area: Integer; offset, length: LongInt;
                         var text: String);
var
  f: TextFile;
  buffer: array[1..32768] of Char;
begin
  Assign(f, Format('MSGS\AREA%03d.TXT', [area]));
  Reset(f, 1);
  Seek(f, offset);
  BlockRead(f, buffer, length);
  SetString(text, buffer, length);
  Close(f);
end;
```

### Message Threading

**Thread Linking:**
```pascal
function BuildThread(area, startMsg: Integer): TMessageList;
var
  hdr: MessageHeader;
  current: Integer;
  list: TMessageList;
begin
  list := TMessageList.Create;
  current := startMsg;

  while current <> 0 do
  begin
    ReadHeader(area, current, hdr);
    list.Add(current);
    current := hdr.NextReply;
  end;

  Result := list;
end;
```

### Message Indexing

**Index Structure:**
```pascal
type
  MessageIndex = record
    MessageNum: Integer;
    FromUser: String[30];
    ToUser: String[30];
    Subject: String[60];
    DateTime: LongInt;
    TextOffset: LongInt;
  end;

procedure BuildIndex(area: Integer);
var
  hdrFile: File of MessageHeader;
  idxFile: File of MessageIndex;
  hdr: MessageHeader;
  idx: MessageIndex;
begin
  { Open files }
  Assign(hdrFile, Format('MSGS\AREA%03d.HDR', [area]));
  Assign(idxFile, Format('MSGS\AREA%03d.IDX', [area]));
  Reset(hdrFile);
  Rewrite(idxFile);

  { Build index }
  while not Eof(hdrFile) do
  begin
    Read(hdrFile, hdr);

    idx.MessageNum := hdr.Number;
    idx.FromUser := hdr.FromUser;
    idx.ToUser := hdr.ToUser;
    idx.Subject := hdr.Subject;
    idx.DateTime := hdr.DateTime;
    idx.TextOffset := hdr.TextStart;

    Write(idxFile, idx);
  end;

  Close(hdrFile);
  Close(idxFile);
end;
```

## File Management System

### File Database

**File Record Storage:**
```pascal
procedure AddFileToDatabase(area: Integer; const filename: String;
                           const desc: String);
var
  f: File of FileRecord;
  rec: FileRecord;
  fileInfo: SearchRec;
begin
  { Get file info }
  FindFirst(filename, AnyFile, fileInfo);

  { Populate record }
  rec.FileName := ExtractFileName(filename);
  rec.Description := desc;
  rec.FileSize := fileInfo.Size;
  rec.FileDate := GetTime;
  rec.Uploader := CurrentUser.Name;
  rec.Downloads := 0;

  { Add to database }
  Assign(f, Format('FILES\AREA%03d.DAT', [area]));
  {$I-} Reset(f); {$I+}
  if IOResult <> 0 then
    Rewrite(f);

  Seek(f, FileSize(f));
  Write(f, rec);
  Close(f);

  FindClose(fileInfo);
end;
```

### File Description Extraction

**FILE_ID.DIZ:**
```pascal
procedure ExtractFileId(zipFile: String; var description: TStringList);
var
  tempDir: String;
  fidFile: String;
  f: TextFile;
  line: String;
begin
  tempDir := GetTempDir;

  { Extract FILE_ID.DIZ from archive }
  Exec('UNZIP.EXE', Format('-o %s FILE_ID.DIZ -d %s',
                           [zipFile, tempDir]));

  fidFile := tempDir + 'FILE_ID.DIZ';

  if FileExists(fidFile) then
  begin
    Assign(f, fidFile);
    Reset(f);

    description := TStringList.Create;
    while not Eof(f) do
    begin
      ReadLn(f, line);
      description.Add(line);
    end;

    Close(f);
    DeleteFile(fidFile);
  end;
end;
```

## Security Architecture

### Password Encryption

**Password Hashing:**
```pascal
function HashPassword(password: String): LongInt;
var
  i: Integer;
  hash: LongInt;
begin
  hash := 0;

  for i := 1 to Length(password) do
  begin
    hash := ((hash shl 5) or (hash shr 27)) xor Ord(password[i]);
  end;

  Result := hash;
end;

function VerifyPassword(input, stored: String): Boolean;
begin
  Result := HashPassword(input) = HashPassword(stored);
end;
```

### Access Control

**Security Level Checks:**
```pascal
function CheckAccess(required: Byte; flags: String): Boolean;
var
  i: Integer;
  hasFlag: Boolean;
begin
  { Check security level }
  if CurrentUser.SecurityLevel < required then
  begin
    Result := False;
    Exit;
  end;

  { Check required flags }
  for i := 1 to Length(flags) do
  begin
    if not (flags[i] in CurrentUser.AccessFlags) then
    begin
      Result := False;
      Exit;
    end;
  end;

  Result := True;
end;
```

## Network Integration

### FidoNet Packet Format

**Packet Header:**
```pascal
type
  FidoPacketHeader = packed record
    OrigNode: Word;
    DestNode: Word;
    Year: Word;
    Month: Word;
    Day: Word;
    Hour: Word;
    Minute: Word;
    Second: Word;
    Baud: Word;
    PacketType: Word;
    OrigNet: Word;
    DestNet: Word;
    ProductCode: Byte;
    SerialNo: Byte;
    Password: array[1..8] of Char;
    OrigZone: Word;
    DestZone: Word;
    Reserved: array[1..20] of Byte;
  end;
```

**Message Packet:**
```pascal
type
  FidoMessage = packed record
    MsgType: Word;
    OrigNode: Word;
    DestNode: Word;
    OrigNet: Word;
    DestNet: Word;
    Attribute: Word;
    Cost: Word;
    DateTime: array[1..20] of Char;
    ToUser: array[1..36] of Char;
    FromUser: array[1..36] of Char;
    Subject: array[1..72] of Char;
    { Followed by null-terminated message text }
  end;
```

## Performance Optimization

### Caching

**User Record Caching:**
```pascal
var
  UserCache: array[1..100] of record
    RecNum: Integer;
    User: UserRecord;
    LastAccess: LongInt;
  end;

function GetCachedUser(recNum: Integer): UserRecord;
var
  i, oldest: Integer;
begin
  { Search cache }
  for i := 1 to 100 do
  begin
    if UserCache[i].RecNum = recNum then
    begin
      UserCache[i].LastAccess := GetTicks;
      Result := UserCache[i].User;
      Exit;
    end;
  end;

  { Not cached, load and cache }
  Result := LoadUserRecord(recNum);

  { Find oldest entry }
  oldest := 1;
  for i := 2 to 100 do
  begin
    if UserCache[i].LastAccess < UserCache[oldest].LastAccess then
      oldest := i;
  end;

  { Replace oldest }
  UserCache[oldest].RecNum := recNum;
  UserCache[oldest].User := Result;
  UserCache[oldest].LastAccess := GetTicks;
end;
```

### Buffered I/O

**File Buffering:**
```pascal
const
  BUFFER_SIZE = 8192;

type
  BufferedFile = record
    Handle: File;
    Buffer: array[1..BUFFER_SIZE] of Byte;
    BufferPos: Integer;
    BufferSize: Integer;
    Modified: Boolean;
  end;

procedure FlushBuffer(var bf: BufferedFile);
begin
  if bf.Modified then
  begin
    BlockWrite(bf.Handle, bf.Buffer, bf.BufferSize);
    bf.Modified := False;
  end;
end;

function ReadBuffered(var bf: BufferedFile): Byte;
begin
  if bf.BufferPos >= bf.BufferSize then
  begin
    FlushBuffer(bf);
    BlockRead(bf.Handle, bf.Buffer, BUFFER_SIZE, bf.BufferSize);
    bf.BufferPos := 0;
  end;

  Inc(bf.BufferPos);
  Result := bf.Buffer[bf.BufferPos];
end;
```

## Historical Context

### BBS Era Timeline

**Pre-Renegade (1978-1991):**
- 1978: First BBS (CBBS) created by Ward Christensen
- 1983: WWIV BBS released
- 1986: PCBoard becomes popular commercial BBS
- 1987: RemoteAccess BBS released
- 1990: Maximus BBS development begins

**Renegade Era (1991-Present):**
- 1991: Renegade BBS first released
- 1992-1995: Peak BBS usage period
- 1994-1995: Internet begins replacing BBSes
- 1996-2000: BBS decline, web forums rise
- 2000-Present: Hobbyist BBSes continue
- 2024: Active preservation and telnet revival

### Technical Evolution

**Communication:**
- 300 baud modems (early 1980s)
- 1200 baud becomes standard (mid 1980s)
- 2400-9600 baud (late 1980s)
- 14.4K-28.8K modems (early 1990s)
- 33.6K-56K modems (mid 1990s)
- Telnet over internet (late 1990s-present)

**Storage:**
- 5.25" floppy disks
- 10-40 MB hard drives (early era)
- 100-500 MB hard drives (mid era)
- CD-ROM integration (mid 1990s)
- Modern: Gigabytes/Terabytes

**Networking:**
- FidoNet (1984-present)
- WWIVnet
- ILink
- RelayNet
- Internet mail gateways

### Legacy and Preservation

**Why Renegade Matters:**
- Historical significance in online communications
- Educational value for retro computing
- Preservation of BBS culture
- Active hobbyist community
- Open source under GPL v3
- Continues to evolve with modern adaptations

**Modern Relevance:**
- Study of distributed systems
- Understanding legacy protocols
- Pascal programming education
- Retro gaming and nostalgia
- Alternative to modern social media
- Privacy and community ownership

## Additional Resources

- [User Guide](User-Guide.md) - Operating instructions
- [Development](Development.md) - Contributing code
- [Troubleshooting](Troubleshooting.md) - Problem solving
- [Features](Features.md) - Feature documentation

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

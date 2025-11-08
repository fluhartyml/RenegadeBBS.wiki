# Renegade BBS Features

Renegade BBS is a comprehensive bulletin board system offering a rich feature set that made it one of the most popular BBS platforms during the 1990s. This page details all major features and capabilities.

## Core Features

### Multi-Node Support

Renegade BBS supports multiple simultaneous users through multi-node operation:

- **Up to 255 Nodes**: Support for massive multi-line systems
- **Independent Operation**: Each node runs independently with separate user sessions
- **Inter-Node Communication**: Users can chat between nodes in real-time
- **Node Monitoring**: Sysop can view all active nodes and user activity
- **Resource Sharing**: Shared message bases and file areas across all nodes
- **Record Locking**: Prevents data corruption with concurrent access

**Multi-Node Features:**
- Node-to-node chat and messaging
- Who's online listing across all nodes
- Inter-node game support
- Shared event scheduling
- Load balancing capabilities

### User Management System

Comprehensive user account and security system:

#### User Accounts
- **Unlimited Users**: Support for thousands of user accounts
- **Detailed Profiles**: Name, location, birthdate, phone, email
- **Custom Fields**: Definable user data fields
- **User Notes**: Sysop annotations for each account
- **Last Caller Information**: Track login history and activity

#### Security Levels
- **255 Security Levels**: Granular access control (0-255)
- **Access Flags**: 26 binary flags (A-Z) for special permissions
- **Time Banking**: Daily time limits with rollover/banking options
- **Download Ratios**: Upload/download ratio requirements
- **Post/Call Ratios**: Message posting requirements
- **Age Verification**: Birthday-based age restrictions

#### User Statistics
- **Call Count**: Number of logins tracked
- **Time Usage**: Total time online and daily limits
- **Upload/Download Stats**: Bytes transferred, file counts
- **Message Statistics**: Messages posted, read, replied
- **Last Activity**: Last call date, time, and node

### Message System

Powerful message base capabilities:

#### Message Bases
- **Unlimited Areas**: Create as many message areas as needed
- **Message Types**:
  - Local (BBS-only messages)
  - EchoMail (networked conferences)
  - NetMail (private network mail)
  - Group Mail (restricted groups)
- **Message Threading**: Reply linking and thread tracking
- **Quoting**: Quote previous messages in replies
- **Message Editing**: Edit your own messages after posting

#### Message Features
- **Full-Screen Editor**: ANSI full-screen message editor
- **Line Editor**: Traditional line-by-line editor option
- **Tag Lines**: Random signature lines appended to messages
- **Anonymous Posting**: Allow anonymous messages (configurable)
- **Message Encryption**: ROT13 encoding for sensitive content
- **Carbon Copies**: Send copies to multiple users
- **Email Notification**: Alert users of new private messages

#### Message Search and Navigation
- **Forward/Reverse Reading**: Read messages in any order
- **Search by Keyword**: Find messages containing specific text
- **Search by Sender**: Locate messages from specific users
- **Search by Recipient**: Find messages to specific users
- **Message Scanning**: Quick scan of message headers
- **New Message Detection**: Automatic tracking of unread messages

#### Network Mail Support
- **FidoNet Compatible**: Full FidoNet Technology Network support
- **QWK Packets**: Offline mail reader packet format
- **Message Import/Export**: Integration with mail tossers
- **Network Routing**: Multi-network message routing
- **Point System**: Support for FidoNet point systems

### File Management

Extensive file area capabilities:

#### File Areas
- **Unlimited Areas**: Organize files by category
- **File Descriptions**: Detailed multi-line file descriptions
- **Upload Processing**: Automatic archive testing and virus scanning
- **Duplicate Detection**: Prevent duplicate file uploads
- **File Ratings**: User ratings and download tracking
- **Extended Descriptions**: Long format file information

#### File Transfer Protocols
- **ZMODEM**: Crash recovery, batch transfers (recommended)
- **YMODEM**: Batch file transfers
- **YMODEM-G**: Streaming protocol for error-free connections
- **XMODEM**: Simple single-file transfer
- **XMODEM-1K**: 1024-byte packet variant
- **SEALINK**: Error-correcting protocol
- **KERMIT**: Multi-platform compatible protocol
- **Custom Protocols**: Support for external protocol drivers

#### File Operations
- **Batch Downloads**: Queue multiple files for download
- **Archive Viewing**: List files inside ZIP/ARJ/LHA archives
- **Archive Extraction**: Extract specific files from archives
- **File Searching**: Search by filename, description, or keyword
- **New File Scan**: Automatically detect newly uploaded files
- **File Tagging**: Mark files for batch operations
- **Upload Testing**: Automatic integrity checking

#### Archive Format Support
- **ZIP**: PKZIP/Info-ZIP compression
- **ARJ**: ARJ archiver format
- **LHA/LZH**: LHA compression
- **PAK**: PAK archiver format
- **ZOO**: ZOO archiver format
- **RAR**: RAR compression (with external utility)
- **Auto-Detection**: Automatic archive format recognition

### Door Game Interface

Robust external program support:

#### Door Support
- **Multiple Dropfile Formats**:
  - DOOR.SYS (most common)
  - DORINFO1.DEF
  - CHAIN.TXT
  - DORINFOx.DEF (multi-node)
  - CALLINFO.BBS
  - SFDOORS.DAT
- **Fossil Driver Support**: Fossil-compatible communication
- **COM Port Redirection**: Virtual serial port support
- **Time Slicing**: Fair CPU allocation for doors
- **Door Security**: Per-door access level requirements

#### Door Features
- **Before/After Doors**: Run programs before or after doors
- **Native Doors**: Built-in door programs
- **32-Bit Door Support**: Support for modern door programs
- **Door Rating System**: Track door popularity
- **Last Played Tracking**: Monitor door usage
- **Custom Command Lines**: Flexible execution parameters

#### Popular Door Categories
- **Games**: RPGs, strategy, arcade, adventure
- **Utilities**: File tools, message readers, statistics
- **Chat**: Multi-player communication systems
- **Voting**: Polls and surveys
- **Adult**: Age-restricted content doors

### ANSI Graphics System

Advanced visual presentation:

#### ANSI Support
- **Full ANSI-BBS**: Complete ANSI X3.64 support
- **Color Support**: 16 foreground, 8 background colors
- **Extended Characters**: IBM PC character set (CP437)
- **ANSI Music**: Play music through ANSI sequences
- **Cursor Control**: Full cursor positioning
- **Screen Clearing**: Efficient screen management

#### Customization
- **Custom Welcome Screens**: Unique login graphics
- **Menu Screens**: ANSI menu displays
- **Information Screens**: News, bulletins, instructions
- **File Listings**: ANSI-formatted file displays
- **Message Headers**: Custom message formatting
- **User Prompts**: Colorized system prompts

#### ASCII Support
- **ASCII Mode**: Non-ANSI terminal support
- **Automatic Detection**: Detect terminal capabilities
- **Graceful Degradation**: Functional without graphics
- **Avatar Support**: Avatar graphics protocol (optional)

### User Interface

Highly customizable interface:

#### Menu System
- **Lightbar Menus**: Graphical menu selection with highlight bar
- **Hotkey Menus**: Single-keystroke command access
- **Menu Stacking**: Nested menu structures
- **Custom Menus**: Create unlimited custom menus
- **Context Menus**: Dynamic menus based on location
- **Help Integration**: Built-in help for all commands

#### Command System
- **Slash Commands**: Quick command execution (/)
- **Menu Hotkeys**: Single-letter command shortcuts
- **Stacked Commands**: Chain multiple commands
- **Command Aliases**: Create custom command shortcuts
- **Expert Mode**: Skip prompts for experienced users
- **Novice Mode**: Detailed prompts for new users

### Chat and Communication

Real-time interaction features:

#### Sysop Chat
- **Page Sysop**: User can page sysop for assistance
- **Chat Mode**: Real-time text-based chat
- **Split-Screen Chat**: Both parties type simultaneously
- **Chat Recording**: Log chat sessions for review
- **Page Hours**: Define when sysop is available
- **Emergency Page**: Override page hours for emergencies

#### Inter-Node Communication
- **Node-to-Node Chat**: Users chat across nodes
- **Broadcast Messages**: Send to all nodes
- **Private Messages**: Send to specific node
- **Who's Online**: See all connected users
- **Node Actions**: View what each node is doing

#### User-to-User Messaging
- **Instant Messages**: Send messages to online users
- **User Paging**: Request chat with another user
- **Chat Rooms**: Multi-user chat areas
- **Telegram System**: Send short messages to offline users

### System Administration

Comprehensive sysop tools:

#### Configuration Management
- **RGCONFIG**: Graphical configuration utility
- **System Settings**: BBS name, location, hours, contact info
- **Node Configuration**: Multi-node setup and management
- **Network Settings**: FidoNet and network parameters
- **Path Configuration**: Directory locations and structure
- **Access Controls**: Security levels and permissions

#### User Administration
- **User Editor**: Modify user accounts
- **Bulk Operations**: Mass user updates
- **User Validation**: Approve new users
- **User Deletion**: Remove inactive accounts
- **Password Reset**: Administrative password changes
- **Account Locking**: Suspend problematic users

#### System Monitoring
- **Call Statistics**: Login tracking and analysis
- **Usage Reports**: Time, upload/download statistics
- **Node Monitor**: Real-time node activity viewing
- **Error Logs**: System error tracking
- **Event Logs**: Scheduled event execution logs
- **Caller Logs**: Detailed caller activity logs

#### Maintenance Tools
- **Message Base Packing**: Remove deleted messages
- **File Index Rebuilding**: Repair file databases
- **User Database Packing**: Optimize user database
- **Log Rotation**: Automatic log file management
- **Backup Utilities**: System backup tools
- **Import/Export**: Data migration utilities

### Event Scheduler

Automated system events:

#### Event Types
- **Timed Events**: Run at specific times
- **Forced Events**: Kick users off for event
- **Background Events**: Run without interruption
- **Error Level Events**: Conditional execution
- **Repeat Events**: Daily, weekly, monthly cycles

#### Common Events
- **Mail Runs**: Import/export network mail
- **Message Maintenance**: Pack message bases
- **File Maintenance**: Sort and update file lists
- **Backups**: Automated system backups
- **Log Processing**: Parse and archive logs
- **Door Maintenance**: Door game resets and updates
- **Network Calls**: Connect to FidoNet mailers

### Voting and Surveys

Built-in polling system:

- **Multiple Polls**: Run several polls simultaneously
- **Question Types**: Yes/No, multiple choice, ranking
- **Anonymous Voting**: Optional anonymous responses
- **Vote Tracking**: Prevent duplicate voting
- **Result Display**: Real-time result viewing
- **Security Restrictions**: Limit voting by security level
- **Voting History**: Track user voting participation

### Bulletin System

Information distribution:

- **System Bulletins**: Important announcements
- **Numbered Bulletins**: Multiple bulletin tracking
- **New Bulletin Detection**: Automatic new bulletin display
- **Forced Reading**: Require reading specific bulletins
- **Expiration Dates**: Automatically remove old bulletins
- **Security-Based**: Show bulletins by access level
- **ANSI Bulletins**: Graphics-enhanced bulletins

### Auto-Validation System

Automated user verification:

- **Callback Verification**: Verify user phone numbers
- **Password Validation**: Enforce password requirements
- **Age Verification**: Birthday-based age checks
- **Questionnaire System**: Custom validation questions
- **Auto-Upgrade**: Automatic security level increases
- **Manual Override**: Sysop can validate manually
- **Validation Events**: Trigger events on validation

### Time Banking System

Advanced time management:

- **Daily Time Limits**: Per-security-level daily time
- **Time Banking**: Unused time carries forward
- **Time Purchasing**: Buy additional time (configurable)
- **Time Rewards**: Award time for uploads, posts
- **Time Penalties**: Deduct time for violations
- **Unlimited Time Flag**: Exempt users from time limits
- **Time Warnings**: Alert users of low time

### Download Management

Sophisticated download controls:

- **Download Ratios**: Require uploads before downloads
- **Download Limits**: Daily/per-call download limits
- **Free Files**: Exempt specific files from ratios
- **Download Credits**: Point-based download system
- **Upload Rewards**: Credits for uploading files
- **Ratio Override**: Temporary ratio exemptions
- **Leech Protection**: Prevent download-only users

### Security Features

Protect your BBS:

#### Access Control
- **Password Protection**: Encrypted user passwords
- **Failed Login Tracking**: Monitor brute force attempts
- **IP Blocking**: Block specific IP addresses (telnet)
- **Time-Based Access**: Restrict access by time of day
- **Date-Based Access**: Temporary account access
- **Simultaneous Login Prevention**: One session per user

#### Content Protection
- **Age Restrictions**: Adult content verification
- **Upload Scanning**: Virus detection integration
- **Content Filtering**: Block prohibited file types
- **Message Moderation**: Review messages before posting
- **User Flagging**: Mark suspicious users for review

#### Sysop Controls
- **Invisible Login**: Login without appearing online
- **User Surveillance**: Monitor user activity
- **Force Hangup**: Disconnect users remotely
- **Lock Out User**: Immediate account suspension
- **Audit Logging**: Complete activity audit trails

### Statistics and Reporting

Comprehensive system metrics:

#### System Statistics
- **Total Calls**: Lifetime call tracking
- **Peak Usage**: Busiest times and nodes
- **Message Totals**: Messages posted per area
- **Download Totals**: Files downloaded, bytes transferred
- **Door Usage**: Popular doors and games
- **User Growth**: New user registration trends

#### User Rankings
- **Top Callers**: Most frequent users
- **Top Uploaders**: Most uploads contributed
- **Top Downloaders**: Most active downloaders
- **Top Message Posters**: Most prolific posters
- **Time Online Leaders**: Users with most time
- **Door Champions**: High scores and achievements

#### Reports
- **Call Logs**: Detailed caller information
- **Error Reports**: System errors and exceptions
- **Event Reports**: Scheduled event execution
- **Usage Reports**: Resource utilization
- **Financial Reports**: Credit/time economy (if enabled)

### Customization Features

Make Renegade BBS your own:

#### Display Customization
- **Custom Prompts**: Personalize all system messages
- **Color Schemes**: Define color combinations
- **ANSI Galleries**: Custom ANSI graphic sets
- **Menu Layouts**: Design unique menu structures
- **Screen Layouts**: Custom information displays

#### Functional Customization
- **Script Language**: Internal scripting for automation
- **External Programs**: Integration with external utilities
- **Custom Commands**: Create new menu commands
- **Macro System**: Define text/command macros
- **Template System**: Customize output formats

#### Internationalization
- **Language Files**: Multi-language support
- **Character Sets**: Support for various code pages
- **Date/Time Formats**: Localized formatting
- **Currency Symbols**: Regional currency support

## Advanced Features

### RIP Graphics Support

Remote Imaging Protocol (optional):

- **Graphical Menus**: Mouse-driven interfaces
- **Icons and Buttons**: Visual controls
- **Windows and Dialogs**: Graphical UI elements
- **Image Display**: Show graphics and photos
- **RIP Script**: Programming language for graphics

### QWK/REP Mail System

Offline mail reader support:

- **QWK Packet Creation**: Export messages for offline reading
- **REP Packet Import**: Import replies from offline readers
- **Automatic Compression**: Compress mail packets
- **Multi-Base Support**: Include multiple message areas
- **Attachment Support**: Include file attachments
- **Flexible Configuration**: Customize packet contents

### FidoNet Technology

Full FidoNet network support:

- **Node/Point Support**: Operate as node or point
- **EchoMail**: Participate in conferences
- **NetMail**: Private network messages
- **File EchoMail**: Networked file distribution
- **TIC File Areas**: Automatic file distribution
- **Mailer Integration**: Works with FrontDoor, BinkleyTerm, etc.

### CD-ROM Support

Integrated CD-ROM file areas:

- **Direct Access**: Browse CD-ROM contents
- **Indexed Searching**: Fast file location
- **Multi-Disc Support**: Multiple CD-ROM drives
- **Offline Handling**: Graceful handling of missing discs
- **Mixed Media**: Combine hard drive and CD-ROM areas

### Remote Access

Advanced remote administration:

- **Remote Configuration**: Configure BBS remotely
- **Remote File Management**: Manage files from anywhere
- **Remote User Administration**: Edit users remotely
- **Remote Monitoring**: View system status remotely
- **Remote Maintenance**: Perform maintenance tasks remotely

## Performance Features

### Optimization

- **Smart Caching**: Cache frequently accessed data
- **Indexed Databases**: Fast data retrieval
- **Efficient Searching**: Optimized search algorithms
- **Memory Management**: Intelligent memory usage
- **Disk Management**: Efficient file operations

### Reliability

- **Error Recovery**: Graceful error handling
- **Data Integrity**: Record locking and validation
- **Automatic Backup**: Built-in backup systems
- **Fault Tolerance**: Continue operation after errors
- **Crash Recovery**: Recover from system crashes

## Integration Features

### Third-Party Support

- **Fossil Drivers**: BNU, X00, COM/IP fossil drivers
- **Mailer Support**: FrontDoor, BinkleyTerm, D'Bridge
- **Archiver Support**: PKZIP, ARJ, LHA, RAR, PAK
- **Door Game Support**: Thousands of compatible doors
- **Utility Support**: Message editors, file processors

### Protocol Support

- **Telnet**: Modern internet access
- **SSH**: Encrypted telnet access (with bridges)
- **Rlogin**: Berkeley rlogin protocol
- **Serial**: Traditional modem connections
- **Fossil**: Fossil driver communication

## Developer Features

### Extensibility

- **Door API**: Standard door interfaces
- **Script Support**: Internal scripting language
- **External Utilities**: Call external programs
- **Plugin Architecture**: Extend functionality
- **Source Code**: Available for modification (GPL v3)

### Documentation

- **Source Comments**: Well-documented code
- **Technical Manuals**: Detailed technical documentation
- **API Documentation**: Door and utility development guides
- **Example Code**: Sample implementations
- **Community Knowledge**: Active developer community

## Future-Proof Features

### Standards Compliance

- **Open Standards**: Uses standard protocols and formats
- **Portable Code**: Pascal source compiles on multiple platforms
- **Documented Formats**: All data formats documented
- **Export Capabilities**: Move data to other systems
- **Open Source**: GPL v3 ensures continued development

### Modernization

- **Unicode Support**: (Community mods available)
- **Web Interface**: (Third-party web frontends available)
- **API Access**: (Modern REST API projects exist)
- **Mobile Access**: (SSH/telnet mobile clients supported)
- **Cloud Deployment**: (Run in virtual machines/containers)

## Summary

Renegade BBS offers a complete, feature-rich bulletin board system suitable for:

- **Hobbyist Sysops**: Easy setup and operation
- **Retro Enthusiasts**: Authentic BBS experience
- **Developers**: Extensible and customizable
- **Communities**: Build online communities
- **Preservationists**: Keep BBS culture alive

With over 30 years of development and refinement, Renegade BBS provides everything needed to run a successful bulletin board system, whether for nostalgia, education, or active community building.

For detailed usage instructions, see the [User Guide](User-Guide.md).

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

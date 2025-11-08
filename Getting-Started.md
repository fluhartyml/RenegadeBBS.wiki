# Getting Started with Renegade BBS

This guide will walk you through the process of setting up and running your own Renegade BBS system.

## Prerequisites

Before installing Renegade BBS, you'll need:

### Hardware Requirements (Original DOS)
- **CPU**: 386 or better (486+ recommended)
- **RAM**: 4 MB minimum (8 MB+ recommended)
- **Storage**: 20 MB minimum for basic installation
- **Additional Storage**: Varies based on file areas and message bases
- **Modem**: Hayes-compatible modem (for dial-up operation)
- **Serial Ports**: COM1-COM4 support for multi-node setups

### Modern Emulation Requirements
- **DOSBox**: Version 0.74 or newer
- **FreeDOS**: Latest stable release
- **Virtual Machine**: VMware, VirtualBox, or QEMU with DOS/Windows 98
- **Host System**: Windows, Linux, or macOS with sufficient resources

### Software Requirements
- Pascal compiler (if building from source)
- Text editor for configuration files
- ANSI editor (optional, for customizing graphics)
- Telnet server software (for modern TCP/IP access)

## Installation Methods

### Method 1: Running in DOSBox (Recommended for Beginners)

DOSBox provides the easiest way to run Renegade BBS on modern systems.

#### Step 1: Install DOSBox

**Windows:**
```batch
Download from https://www.dosbox.com/download.php?main=1
Run the installer and follow the prompts
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get update
sudo apt-get install dosbox
```

**macOS:**
```bash
brew install dosbox
```

#### Step 2: Clone the Repository

```bash
git clone https://github.com/fluhartyml/RenegadeBBS.git
cd RenegadeBBS
```

#### Step 3: Configure DOSBox

Create a DOSBox configuration file (`renegade.conf`):

```ini
[cpu]
core=auto
cputype=auto
cycles=max

[dos]
xms=true
ems=true
umb=true

[autoexec]
# Mount the Renegade BBS directory
mount c: /path/to/RenegadeBBS
c:
cd \
# Start Renegade BBS
renegade.exe
```

#### Step 4: Launch Renegade BBS

```bash
dosbox -conf renegade.conf
```

### Method 2: Building from Source

If you want to compile Renegade BBS from source:

#### Step 1: Install Turbo Pascal or Free Pascal

**Turbo Pascal 7.0** (Original Development Environment):
- Obtain Turbo Pascal 7.0 (abandonware, freely available)
- Install in DOSBox or DOS environment

**Free Pascal** (Modern Alternative):
```bash
# Linux
sudo apt-get install fpc

# Windows
Download from https://www.freepascal.org/
```

#### Step 2: Clone and Build

```bash
git clone https://github.com/fluhartyml/RenegadeBBS.git
cd RenegadeBBS/SOURCE
```

**For Turbo Pascal:**
```
tpc renegade.pas
```

**For Free Pascal:**
```bash
fpc renegade.pas
```

#### Step 3: Prepare Directory Structure

```
RENEGADE/
├── DATA/          # User and system data
├── MENUS/         # Menu definition files
├── MSGS/          # Message bases
├── FILES/         # File areas
├── DOORS/         # Door games and external programs
├── ANSI/          # ANSI graphics files
├── ARCHIVE/       # Archive utilities (ZIP, ARJ, etc.)
└── LOGS/          # System logs
```

### Method 3: FreeDOS Installation

For a native DOS experience:

#### Step 1: Set Up FreeDOS

1. Download FreeDOS from https://www.freedos.org/
2. Create a virtual machine or prepare a dedicated PC
3. Install FreeDOS with full installation

#### Step 2: Transfer Renegade BBS

1. Clone the repository on your host system
2. Transfer files to FreeDOS using:
   - Shared folders (VM)
   - USB drive with FAT32 formatting
   - Network file transfer

#### Step 3: Run Renegade BBS

```
C:\RENEGADE> renegade.exe
```

## Initial Configuration

### First-Time Setup Wizard

When you first run Renegade BBS, you'll be prompted to configure:

#### 1. System Information
- **BBS Name**: Your bulletin board system's name
- **Sysop Name**: Your name as system operator
- **Location**: City, State/Province, Country
- **Phone Number**: Contact information (optional for modern setups)

#### 2. Node Configuration
- **Number of Nodes**: Single or multi-line setup
- **Port Settings**: COM port configuration (if using modems)
- **Baud Rates**: Supported connection speeds

#### 3. Network Settings
- **Telnet Port**: Default 23 or custom port (for modern access)
- **Network Address**: Your domain or IP address
- **Network Timeout**: Connection timeout values

#### 4. File Paths
Verify or modify default paths for:
- Message bases
- File areas
- ANSI graphics
- Door games
- Archive utilities

#### 5. Security Levels
Configure default security levels:
- **Level 10**: New users (restricted access)
- **Level 50**: Validated users (standard access)
- **Level 100**: Co-sysops (elevated privileges)
- **Level 255**: Sysop (full access)

### Configuration Files

Renegade BBS uses several configuration files:

#### CONFIG.DAT
Main system configuration containing:
- BBS name and information
- System paths
- Security settings
- Network configuration

#### MODEM.DAT
Modem and communication settings:
- Initialization strings
- Connection parameters
- Error correction settings

#### PROTOCOL.DAT
File transfer protocol definitions:
- ZMODEM, YMODEM, XMODEM settings
- Custom protocol configurations

#### ARCHIVE.DAT
Archive utility configuration:
- ZIP, ARJ, LHA, RAR support
- Compression/extraction commands

## Setting Up Message Areas

### Creating Message Bases

1. Run the BBS configuration utility: `RGCONFIG.EXE`
2. Navigate to **Message Areas**
3. Add new message base:
   - **Area Name**: Descriptive name (e.g., "General Discussion")
   - **Area Type**: Local, EchoMail, NetMail
   - **Path**: Storage location for messages
   - **Access Level**: Minimum security level to access
   - **Max Messages**: Maximum message retention

### Message Base Types

- **Local**: Internal BBS messages only
- **EchoMail**: Networked conference messages (FidoNet)
- **NetMail**: Private network mail
- **Group Mail**: Restricted group messaging

### Configuring FidoNet (Optional)

For networked message areas:

1. Obtain FidoNet node number from your regional coordinator
2. Configure network address in `CONFIG.DAT`
3. Set up message tosser/scanner (e.g., FrontDoor, BinkleyTerm)
4. Define EchoMail areas with proper tags
5. Schedule mail events for import/export

## Setting Up File Areas

### Creating File Directories

1. Launch `RGCONFIG.EXE`
2. Navigate to **File Areas**
3. Add new file area:
   - **Area Name**: Category name (e.g., "Utilities")
   - **Directory Path**: Physical storage location
   - **Access Level**: Download/Upload security requirements
   - **Upload Credits**: Points awarded for uploads
   - **Download Ratio**: Required upload/download ratio

### File Area Organization

Typical structure:
```
FILES/
├── GENERAL/      # General files
├── GAMES/        # Games and entertainment
├── UTILS/        # Utilities and tools
├── DOCS/         # Documentation
├── GRAPHICS/     # ANSI/graphics files
└── ADULT/        # Age-restricted content
```

### Configuring Transfer Protocols

Renegade BBS supports multiple protocols:

- **ZMODEM**: Best for modern connections (recommended)
- **YMODEM**: Reliable batch transfers
- **XMODEM**: Simple single-file transfer
- **YMODEM-G**: High-speed streaming (error-free connections)

Configure in `PROTOCOL.DAT` with:
- Protocol name and hotkey
- Upload/download command lines
- Batch transfer support flags
- Efficiency ratings

## User Account Management

### Creating the Sysop Account

1. Start Renegade BBS
2. Select "New User" from main menu
3. Complete registration
4. Exit to DOS
5. Run `RGCONFIG.EXE`
6. Navigate to **User Editor**
7. Find your account and set:
   - Security Level: 255
   - All access flags enabled

### User Security Levels

Configure level-based access:

- **Level 10-20**: New/unvalidated users
  - Limited message access
  - No downloads or restricted downloads
  - Time limits enforced

- **Level 30-90**: Validated users
  - Full message area access
  - Download capabilities
  - Extended time online

- **Level 100-200**: Co-sysops
  - User validation powers
  - File area management
  - Limited configuration access

- **Level 255**: Sysop
  - Complete system access
  - All configuration options
  - User management

## Setting Up Door Games

Door games extend BBS functionality with external programs.

### Installing a Door Game

1. Obtain door game software (e.g., Trade Wars 2002, Legend of the Red Dragon)
2. Extract to `DOORS/GAMENAME/`
3. Configure door with BBS parameters:
   - Node number
   - Dropfile type (DOOR.SYS, DORINFO1.DEF, etc.)
   - Communication settings

### Configuring Doors in Renegade

1. Run `RGCONFIG.EXE`
2. Navigate to **Doors/Externals**
3. Add new door:
   - **Door Name**: Display name
   - **Command Line**: Execution path and parameters
   - **Dropfile Type**: DOOR.SYS (most common)
   - **Security Level**: Access requirements
   - **Time Slice**: CPU time allocation

### Popular Door Games

- **Trade Wars 2002**: Space trading simulation
- **Legend of the Red Dragon (LORD)**: Fantasy RPG
- **Barren Realms Elite (BRE)**: Galactic conquest
- **Usurper**: Dark fantasy adventure
- **Food Fight**: Multi-player action game

## Telnet Access for Modern Connections

To make your BBS accessible via internet telnet:

### Using NetFoss (Windows)

1. Install NetFoss telnet bridge
2. Configure NetFoss for Renegade BBS
3. Set up port forwarding (port 23 or custom)
4. Configure Windows Firewall to allow connections

### Using GameSrv (Windows)

1. Install GameSrv telnet server
2. Point to Renegade BBS executable
3. Configure node settings
4. Enable as Windows service for auto-start

### Using DOSEMU (Linux)

1. Install DOSEMU2:
```bash
sudo apt-get install dosemu2
```

2. Configure DOSEMU for networking
3. Set up xinetd or systemd socket activation
4. Create wrapper script for telnet connections

### Using SyncTERM Bridge

1. Install SyncTERM server component
2. Configure for Renegade BBS
3. Set up SSH or telnet access
4. Enable modern terminal emulation

## System Maintenance

### Daily Tasks

- Check system logs for errors
- Review new user registrations
- Validate uploaded files
- Monitor disk space usage
- Respond to user feedback

### Weekly Tasks

- Backup user database
- Backup message bases
- Review file areas for duplicates
- Update door game scores
- Check for software updates

### Monthly Tasks

- Archive old messages
- Purge inactive user accounts
- Review and update ANSI graphics
- Update file listings
- Analyze usage statistics

## Testing Your Installation

### Local Testing

1. Start Renegade BBS
2. Create a test user account
3. Verify functionality:
   - Login process
   - Message reading/posting
   - File uploads/downloads
   - Door game access
   - Menu navigation

### Remote Testing

1. Configure telnet access
2. Connect from external client:
   ```bash
   telnet your-bbs-address.com 23
   ```
3. Test with various terminal emulators:
   - SyncTERM (recommended)
   - NetRunner
   - mTelnet
   - Standard telnet client

### Recommended Terminal Settings

- **Terminal Type**: ANSI-BBS
- **Emulation**: ANSI with color support
- **Font**: Perfect DOS VGA 437
- **Screen Size**: 80x25 (standard) or 80x43/80x50 (extended)
- **Line Endings**: CR/LF
- **Local Echo**: Disabled

## Customization Basics

### ANSI Graphics

Create custom welcome screens, menus, and graphics:

1. Use ANSI editor (TheDraw, PabloDraw, Moebius)
2. Save files to `ANSI/` directory
3. Configure display in menu definitions
4. Test appearance with various terminals

### Menu Customization

Edit menu files in `MENUS/` directory:

- Define menu options and hotkeys
- Link to BBS functions
- Set security requirements
- Configure ANSI display files

### Text Prompts

Customize system messages:

1. Run `RGCONFIG.EXE`
2. Navigate to **String Editor**
3. Modify prompts and messages
4. Add color codes with pipe codes (|xx)

## Getting Help

### Documentation Resources

- **This Wiki**: Comprehensive guides and references
- **Official Website**: http://www.rgbbs.info
- **GitHub Repository**: https://github.com/fluhartyml/RenegadeBBS
- **Source Code Comments**: Inline documentation

### Community Support

- **GitHub Issues**: Report bugs and request features
- **BBS Community Forums**: Active retro computing communities
- **Facebook Groups**: Vintage BBS enthusiast groups
- **Discord Servers**: Real-time chat with other sysops

### Troubleshooting

If you encounter issues, see the [Troubleshooting Guide](Troubleshooting.md) for:
- Common error messages
- Performance optimization
- Network connectivity issues
- Door game problems

## Next Steps

Now that you have Renegade BBS running:

1. **Customize Your System**: Create unique ANSI graphics and menus
2. **Add Content**: Populate file areas and message bases
3. **Install Doors**: Add entertaining door games
4. **Go Online**: Enable telnet access for remote users
5. **Join Networks**: Connect to FidoNet or other BBS networks
6. **Promote Your BBS**: List in BBS directories and communities

Continue to the [Features Guide](Features.md) to learn about all the capabilities Renegade BBS offers.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

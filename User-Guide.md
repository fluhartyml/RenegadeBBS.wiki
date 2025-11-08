# Renegade BBS User Guide

This comprehensive guide covers day-to-day operation and administration of your Renegade BBS system.

## Table of Contents

- [Starting and Stopping the BBS](#starting-and-stopping-the-bbs)
- [Sysop Commands](#sysop-commands)
- [Managing Users](#managing-users)
- [Message Base Management](#message-base-management)
- [File Area Management](#file-area-management)
- [Door Game Administration](#door-game-administration)
- [System Configuration](#system-configuration)
- [Monitoring and Statistics](#monitoring-and-statistics)
- [Maintenance Tasks](#maintenance-tasks)
- [User Experience](#user-experience)
- [Best Practices](#best-practices)

## Starting and Stopping the BBS

### Starting Renegade BBS

#### Method 1: Direct Execution (Single Node)
```
C:\RENEGADE> renegade.exe
```

#### Method 2: Multi-Node Startup
```
C:\RENEGADE> renegade.exe /N1    (Node 1)
C:\RENEGADE> renegade.exe /N2    (Node 2)
C:\RENEGADE> renegade.exe /N3    (Node 3)
```

#### Method 3: Batch File Startup
Create `START.BAT`:
```batch
@ECHO OFF
CD \RENEGADE
RENEGADE.EXE /N%1
```

Run with: `START 1` (for node 1)

#### Method 4: Automatic Startup (Windows)
Create Windows scheduled task or service to launch at boot.

### Command Line Parameters

- `/N#` - Specify node number (1-255)
- `/B` - Run in batch mode (no keyboard input)
- `/L` - Local login mode
- `/O` - Override events temporarily
- `/M` - Maintenance mode (prevent logins)

### Stopping the BBS

#### Graceful Shutdown
1. Press **Alt-E** to enter sysop menu
2. Select **Exit** from menu
3. Confirm shutdown

#### Emergency Stop
- Press **Ctrl-C** or **Ctrl-Break** (not recommended - may corrupt data)
- Use only if BBS is unresponsive

#### Scheduled Shutdown
Configure timed event to exit BBS at specific time.

### Restarting After Events

Configure events to automatically restart BBS:

Example batch file:
```batch
:START
RENEGADE.EXE /N1
IF ERRORLEVEL 1 GOTO START
```

## Sysop Commands

### Keyboard Commands (While User is Online)

Press **Alt** key combinations for sysop functions:

#### Essential Commands
- **Alt-C** - Chat with user (split-screen chat)
- **Alt-E** - Enter sysop menu
- **Alt-H** - Hang up on user
- **Alt-M** - Monitor user activity
- **Alt-S** - View system statistics
- **Alt-V** - Validate user (increase security)
- **Alt-W** - Who's online (all nodes)

#### User Management
- **Alt-U** - User editor (edit current user)
- **Alt-L** - Lock out user (suspend account)
- **Alt-T** - Give user more time
- **Alt-R** - Reduce user's time

#### System Control
- **Alt-N** - Node monitor (view all nodes)
- **Alt-Q** - Quick user lookup
- **Alt-X** - Execute DOS command
- **Alt-I** - Toggle invisible mode

#### Advanced Commands
- **Alt-F** - Force user to menu item
- **Alt-A** - Send alert/message to user
- **Alt-D** - Download file to user
- **Alt-P** - Post message as user

### Sysop Menu Options

Access with **Alt-E**:

1. **System Configuration** - Modify BBS settings
2. **User Management** - Edit, search, delete users
3. **File Management** - Add, edit, delete files
4. **Message Management** - Read, edit, delete messages
5. **Statistics** - View system statistics
6. **Event Manager** - Configure scheduled events
7. **Node Monitor** - View active nodes
8. **Logs** - Review system logs
9. **Utilities** - Maintenance utilities
10. **Exit** - Exit to DOS or logout

## Managing Users

### User Editor

Access via **Alt-U** (current user) or Sysop Menu > User Management

#### User Information Fields

**Basic Information:**
- Username (up to 30 characters)
- Real name (for verification)
- Address (street, city, state, ZIP)
- Phone numbers (voice, data)
- Email address
- Birthdate (for age verification)

**Security Settings:**
- Security level (0-255)
- Access flags (A-Z)
- Expiration date
- Time bank balance
- Daily time limit override

**Statistics:**
- Calls made to BBS
- Time online (total and today)
- Messages posted/read
- Files uploaded/downloaded
- Upload/download bytes
- Last call date and time

**Ratios and Credits:**
- Upload/download ratio
- Post/call ratio
- Download credits
- Time credits
- Upload credits

**Preferences:**
- Terminal type (ANSI/ASCII)
- Screen length (lines per page)
- Expert mode on/off
- Color preference
- Menu style

#### Common User Management Tasks

**Validating New Users:**
1. Review new user registrations daily
2. Press **Alt-E** > User Management > New Users
3. Review user information
4. Verify phone/email if desired
5. Increase security level to validated status (e.g., 50)
6. Enable appropriate access flags
7. Save changes

**Upgrading User Access:**
1. Open user editor
2. Increase security level
3. Add access flags as needed
4. Adjust time limits
5. Modify ratios if appropriate
6. Save changes

**Suspending Problem Users:**
1. Press **Alt-L** while user is online, or
2. Edit user account
3. Set security level to 0 or
4. Set expiration date to past date
5. Add note explaining suspension
6. Save changes

**Deleting Inactive Users:**
1. Sysop Menu > Utilities > User Maintenance
2. Select "Delete Inactive Users"
3. Set inactivity period (e.g., 90 days)
4. Confirm deletion
5. Review deletion log

### Bulk User Operations

**Mass Security Level Changes:**
```
Sysop Menu > User Management > Bulk Operations
- Select security level range
- Set new security level
- Confirm changes
```

**Mass Flag Updates:**
```
Sysop Menu > User Management > Bulk Operations
- Select users by criteria
- Add or remove flags
- Apply changes
```

**User Database Maintenance:**
```
Sysop Menu > Utilities > Pack User Database
- Removes deleted users
- Optimizes database
- Rebuilds indexes
```

## Message Base Management

### Reading Messages as Sysop

**View All Messages:**
1. Enter message area
2. Press **A** to read all messages (ignoring read/unread status)
3. Navigate with commands:
   - **Enter** - Next message
   - **-** - Previous message
   - **J** - Jump to message number
   - **S** - Search for text
   - **Q** - Quit reading

**Sysop Message Commands:**
- **D** - Delete message
- **E** - Edit message
- **M** - Move message to another area
- **P** - Make message private/public
- **V** - Validate/unvalidate message

### Message Base Maintenance

**Deleting Messages:**
1. Read message to delete
2. Press **D** for delete
3. Confirm deletion
4. Message marked for deletion (purged during pack)

**Editing Messages:**
1. Read message to edit
2. Press **E** for edit
3. Modify message text
4. Save changes

**Packing Message Bases:**
```
Sysop Menu > Utilities > Message Maintenance > Pack Messages
- Select message area or all areas
- Removes deleted messages
- Renumbers messages
- Optimizes database
```

**Importing/Exporting Messages:**
```
Sysop Menu > Message Management > Import/Export
- Select area and format
- Choose import or export
- Specify file path
- Execute operation
```

### Message Area Configuration

**Adding Message Area:**
1. Run RGCONFIG.EXE
2. Navigate to Message Areas
3. Press **Insert** to add new area
4. Configure:
   - Area name
   - Storage path
   - Message type (Local/Echo/Net)
   - Access levels (read/post)
   - Maximum messages
   - Network tag (if applicable)
5. Save configuration

**Modifying Message Area:**
1. RGCONFIG.EXE > Message Areas
2. Select area to modify
3. Update settings
4. Save changes

**Deleting Message Area:**
1. RGCONFIG.EXE > Message Areas
2. Select area to delete
3. Press **Delete**
4. Confirm deletion
5. Optionally delete message files

## File Area Management

### Managing Files

**Adding Files Manually:**
```
Sysop Menu > File Management > Add Files
1. Select file area
2. Enter filename
3. Add description
4. Set uploader credit (optional)
5. Save file entry
```

**Editing File Descriptions:**
```
Sysop Menu > File Management > Edit Files
1. Select file area
2. Find file to edit
3. Modify description
4. Update information
5. Save changes
```

**Deleting Files:**
```
Sysop Menu > File Management > Delete Files
1. Select file area
2. Find file to delete
3. Confirm deletion
4. Choose to delete physical file or index entry only
```

**Moving Files Between Areas:**
```
Sysop Menu > File Management > Move Files
1. Select source area
2. Select file to move
3. Choose destination area
4. Confirm move
5. File moved with description
```

### File Area Maintenance

**Rebuilding File Index:**
```
Sysop Menu > Utilities > File Maintenance > Rebuild Index
- Select file area or all areas
- Scans directories
- Rebuilds file database
- Removes orphaned entries
- Adds missing files
```

**Sorting File Listings:**
```
Sysop Menu > Utilities > File Maintenance > Sort Files
- Choose sort order (name, date, size, downloads)
- Select areas to sort
- Execute sort
```

**Checking for Duplicates:**
```
Sysop Menu > Utilities > File Maintenance > Find Duplicates
- Scans all file areas
- Reports duplicate filenames
- Option to delete duplicates
```

**Verifying File Integrity:**
```
Sysop Menu > Utilities > File Maintenance > Verify Files
- Tests archive integrity
- Checks for viruses (if scanner configured)
- Reports corrupt files
- Option to delete bad files
```

### Upload Processing

**Automatic Upload Handling:**
Configure in RGCONFIG.EXE > File Settings:
- Test uploads (ZIP, ARJ, etc.)
- Virus scan (configure scanner)
- Convert archives (optional)
- Extract FILE_ID.DIZ for description
- Check for duplicates
- Award upload credits

**Manual Upload Verification:**
1. Check new uploads daily
2. Review file descriptions
3. Test archive integrity
4. Verify content appropriateness
5. Move files to appropriate areas
6. Delete inappropriate uploads

## Door Game Administration

### Managing Door Games

**Adding New Door:**
1. Install door game in DOORS directory
2. Run RGCONFIG.EXE
3. Navigate to Doors/Externals
4. Press **Insert** for new door
5. Configure:
   - Door name
   - Command line
   - Dropfile type
   - Security level required
   - Time slice
   - Before/after programs
6. Save configuration
7. Test door functionality

**Configuring Door Settings:**
- **Command Line**: Full path and parameters
  - Example: `C:\RENEGADE\DOORS\LORD\START.BAT %N`
  - `%N` = Node number
  - `%P` = COM port
  - `%B` = Baud rate
  - `%D` = Dropfile directory

- **Dropfile Types**: DOOR.SYS recommended for compatibility

- **Time Limits**: Set maximum time in door

**Editing Door Configuration:**
1. RGCONFIG.EXE > Doors
2. Select door to edit
3. Modify settings
4. Save changes
5. Test changes

**Removing Door:**
1. RGCONFIG.EXE > Doors
2. Select door to remove
3. Press **Delete**
4. Confirm removal
5. Optionally delete door files

### Door Game Maintenance

**Resetting Door Scores:**
Most doors have maintenance utilities:
```
CD \RENEGADE\DOORS\DOORNAME
MAINT.EXE /RESET
```

**Clearing Door Locks:**
If door crashes, remove lock files:
```
DEL DOORS\DOORNAME\*.LOK
DEL DOORS\DOORNAME\DOOR*.LCK
```

**Updating Door Games:**
1. Backup current door directory
2. Download updated version
3. Extract to door directory
4. Preserve data files (scores, players)
5. Test functionality
6. Verify configuration

**Monitoring Door Usage:**
```
Sysop Menu > Statistics > Door Usage
- View door popularity
- See last played dates
- Review user feedback
```

## System Configuration

### Basic Configuration (RGCONFIG.EXE)

**System Information:**
- BBS name
- Sysop name
- Location
- Phone number
- Hours of operation
- Network addresses

**Paths:**
- Message base paths
- File area paths
- ANSI graphics paths
- Door game paths
- Log file paths
- Archive utility paths

**Security Levels:**
- Define security level privileges
- Set access flags
- Configure time limits
- Set download ratios
- Define upload rewards

**Network Settings:**
- FidoNet addresses
- Network mail paths
- Mailer integration
- Import/export settings

### Advanced Configuration

**Event Scheduler:**
```
RGCONFIG.EXE > Events
1. Add new event
2. Set execution time
3. Choose event type:
   - Run program
   - Pack messages
   - Process mail
   - Backup system
4. Set forced/background mode
5. Configure error levels
6. Save event
```

**String Editor:**
```
RGCONFIG.EXE > String Editor
- Customize system prompts
- Modify menu text
- Change color codes
- Localize language
```

**Protocol Configuration:**
```
RGCONFIG.EXE > File Transfer Protocols
- Add/edit protocols
- Set command lines
- Configure batch support
- Set efficiency ratings
```

**Archive Configuration:**
```
RGCONFIG.EXE > Archive Utilities
- Add archive formats
- Set compression commands
- Configure extraction
- Set test commands
- Configure virus scanning
```

## Monitoring and Statistics

### Real-Time Monitoring

**Node Monitor (Alt-N):**
- View all active nodes
- See current user on each node
- Monitor user activity
- View connection information
- Force hangup if needed
- Send messages to users

**System Statistics (Alt-S):**
- Current callers
- Calls today/total
- Messages posted today/total
- Files uploaded/downloaded today
- System uptime
- Node status

### Statistical Reports

**Caller Statistics:**
```
Sysop Menu > Statistics > Call Statistics
- Calls by hour
- Calls by day of week
- Peak usage times
- Average call duration
- New user registrations
```

**User Rankings:**
```
Sysop Menu > Statistics > User Rankings
- Top callers
- Top uploaders
- Top downloaders
- Top message posters
- Time online leaders
```

**Message Statistics:**
```
Sysop Menu > Statistics > Message Stats
- Messages by area
- Messages by author
- Message read counts
- Average message length
```

**File Statistics:**
```
Sysop Menu > Statistics > File Stats
- Downloads by area
- Downloads by file
- Upload contributions
- File area sizes
- Most popular files
```

**Door Statistics:**
```
Sysop Menu > Statistics > Door Stats
- Door usage counts
- Time spent in doors
- Most popular doors
- Last played dates
```

### Log Files

**Call Log (CALLERS.LOG):**
- User login/logout times
- Connection information
- Upload/download activity
- Messages posted
- Time online

**Error Log (ERROR.LOG):**
- System errors
- File access errors
- Communication errors
- Database errors

**Event Log (EVENT.LOG):**
- Scheduled event execution
- Event success/failure
- Event duration
- Error levels returned

**Chat Log (CHAT.LOG):**
- Sysop chat sessions
- Inter-node chats
- Chat timestamps
- Participants

## Maintenance Tasks

### Daily Maintenance

**Morning Routine:**
1. Check system status
2. Review overnight events log
3. Check new user registrations
4. Validate new users
5. Review uploaded files
6. Check error logs
7. Review caller activity

**Evening Routine:**
1. Check disk space
2. Review day's statistics
3. Respond to user feedback
4. Post bulletins if needed
5. Prepare for overnight events

### Weekly Maintenance

**User Management:**
- Review user accounts
- Delete test accounts
- Check for duplicate accounts
- Update security levels
- Respond to user emails

**File Management:**
- Add new files
- Update file descriptions
- Check for duplicates
- Verify file integrity
- Remove old/unpopular files

**Message Management:**
- Review message bases
- Delete spam/inappropriate messages
- Pack message bases
- Check message base sizes

**Door Management:**
- Reset door scores (if monthly)
- Check door functionality
- Update door games
- Clear door locks

### Monthly Maintenance

**Database Maintenance:**
```
1. Pack user database
2. Pack message bases
3. Rebuild file indexes
4. Optimize databases
5. Check data integrity
```

**Backup Procedures:**
```
1. Full system backup
2. Backup configuration files
3. Backup message bases
4. Backup user database
5. Backup file descriptions
6. Store backup off-site
```

**System Cleanup:**
```
1. Archive old logs
2. Delete temporary files
3. Clean upload test directories
4. Remove orphaned files
5. Compress archived data
```

**Performance Review:**
```
1. Review system statistics
2. Analyze peak usage times
3. Review disk usage
4. Check for bottlenecks
5. Plan capacity upgrades
```

### Backup Strategies

**Critical Files to Backup:**
- User database (USERS.DAT)
- Message bases (all .MSG files)
- File databases (FILES.DAT)
- Configuration files (*.DAT in main directory)
- ANSI graphics
- Door game data

**Automated Backup:**
Create event to run backup script:
```batch
@ECHO OFF
SET BACKUPDIR=D:\BACKUP\BBS-%DATE%
MKDIR %BACKUPDIR%
XCOPY C:\RENEGADE\DATA %BACKUPDIR%\DATA /E /I /Y
XCOPY C:\RENEGADE\*.DAT %BACKUPDIR% /Y
XCOPY C:\RENEGADE\MSGS %BACKUPDIR%\MSGS /E /I /Y
PKZIP -ex -rp %BACKUPDIR%.ZIP %BACKUPDIR%\*.*
DELTREE /Y %BACKUPDIR%
```

**Backup Rotation:**
- Daily: Keep 7 days
- Weekly: Keep 4 weeks
- Monthly: Keep 12 months
- Yearly: Keep permanently

## User Experience

### Creating Engaging Content

**Welcome Screens:**
- Create eye-catching ANSI welcome screen
- Display BBS name and artwork
- Show current statistics
- List recent updates
- Display login prompt

**Bulletins:**
- Post news and announcements
- Create numbered bulletins (1-99)
- Update regularly
- Use ANSI graphics for visual appeal
- Force reading of important bulletins

**Menus:**
- Design intuitive menu structure
- Use consistent command letters
- Provide help for all options
- Include ANSI graphics
- Consider lightbar menus

**File Descriptions:**
- Write detailed descriptions
- Include version numbers
- Note special requirements
- Add your review/rating
- Use proper grammar

### Building Community

**Message Areas:**
- Create diverse discussion topics
- Moderate content appropriately
- Participate in discussions
- Encourage user participation
- Create special interest areas

**Contests and Events:**
- Door game tournaments
- Upload contests
- Message posting challenges
- Prizes and rewards
- Announce winners

**User Recognition:**
- Display top user lists
- Award special access
- Create "User of the Month"
- Recognize contributions
- Thank uploaders

**Communication:**
- Respond to user feedback
- Chat with users when paged
- Send telegrams/emails
- Post sysop messages
- Be accessible

### Content Guidelines

**Acceptable Content:**
- Legal software (freeware, shareware)
- Original user creations
- Public domain materials
- Licensed content
- Appropriate discussions

**Prohibited Content:**
- Pirated software
- Stolen serial numbers/cracks
- Illegal materials
- Malware/viruses
- Harassment/abuse

**Age-Restricted Areas:**
- Verify user age
- Separate adult content
- Clear warnings
- Parental controls
- Legal compliance

## Best Practices

### Sysop Ethics

**User Privacy:**
- Protect user information
- Don't share email addresses
- Respect private messages
- Secure user database
- Follow privacy laws

**Fair Administration:**
- Apply rules consistently
- Explain suspensions
- Give warnings before bans
- Be approachable
- Admit mistakes

**Content Moderation:**
- Establish clear rules
- Moderate fairly
- Explain deletions
- Allow appeals
- Document actions

### Security Best Practices

**Password Security:**
- Use strong sysop password
- Change passwords regularly
- Don't share passwords
- Log out when away
- Secure physical access

**System Security:**
- Backup regularly
- Monitor logs
- Watch for hacking attempts
- Update software
- Patch vulnerabilities

**User Security:**
- Verify new users
- Watch for duplicate accounts
- Monitor suspicious activity
- Enforce password requirements
- Lock inactive accounts

### Performance Optimization

**Disk Management:**
- Defragment regularly
- Monitor free space
- Archive old data
- Remove temporary files
- Optimize file placement

**Database Optimization:**
- Pack databases regularly
- Rebuild indexes
- Limit message base size
- Prune inactive users
- Optimize queries

**Network Optimization:**
- Configure mailer efficiently
- Schedule mail events wisely
- Compress mail packets
- Use efficient protocols
- Monitor bandwidth

### Growth Strategies

**Attract Users:**
- List in BBS directories
- Promote on social media
- Offer unique content
- Provide quality doors
- Excellent user experience

**Retain Users:**
- Engage with community
- Update content regularly
- Add new features
- Respond to feedback
- Create loyal user base

**Expand Services:**
- Add more file areas
- Create new message areas
- Install popular doors
- Join FidoNet
- Add multiple nodes

## Tips and Tricks

### Keyboard Shortcuts
- **Alt-J** + number = Jump to node
- **Alt-O** = Override events temporarily
- **Ctrl-K** + letter = Color code in messages
- **/** = Quick command (slash command)

### Useful Commands
- `/U username` = Quick user lookup
- `/R area` = Read messages in specific area
- `/D area` = Change to file area
- `/S text` = Search for text

### Time Savers
- Use batch operations for multiple users
- Create macros for common tasks
- Schedule automated maintenance
- Use templates for bulletins

### Common Mistakes to Avoid
- Don't edit databases while BBS is running
- Always backup before major changes
- Test changes on single node first
- Read documentation before configuring
- Keep backups current

## Getting Help

If you need assistance:

1. **Check Documentation**: This wiki and included docs
2. **Review Logs**: Error logs often show problems
3. **Test Systematically**: Isolate the issue
4. **Ask Community**: BBS enthusiast forums
5. **Report Bugs**: GitHub issues for software bugs

For more information:
- [Features](Features.md) - Complete feature list
- [Technical Details](Technical-Details.md) - Architecture and internals
- [Troubleshooting](Troubleshooting.md) - Common problems and solutions
- [Development](Development.md) - Contributing code

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

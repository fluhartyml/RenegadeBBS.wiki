# Renegade BBS Troubleshooting Guide

This guide provides solutions to common problems encountered when running Renegade BBS.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Startup Problems](#startup-problems)
- [User Access Issues](#user-access-issues)
- [Message Base Problems](#message-base-problems)
- [File Area Issues](#file-area-issues)
- [Door Game Problems](#door-game-problems)
- [Network and Telnet Issues](#network-and-telnet-issues)
- [Performance Problems](#performance-problems)
- [Database Corruption](#database-corruption)
- [Event Scheduler Issues](#event-scheduler-issues)
- [Common Error Messages](#common-error-messages)

## Installation Issues

### Cannot Find Files After Installation

**Problem:** BBS cannot locate data files or executables.

**Solutions:**
1. **Verify Directory Structure:**
   ```
   DIR /S
   ```
   Ensure all directories exist:
   - DATA/
   - MSGS/
   - FILES/
   - MENUS/
   - ANSI/

2. **Check Path Configuration:**
   - Run RGCONFIG.EXE
   - Navigate to System Paths
   - Verify all paths are correct
   - Use absolute paths (e.g., C:\RENEGADE\DATA)

3. **Fix Permissions (Linux/DOSBox):**
   ```bash
   chmod -R 755 /path/to/renegade
   ```

### Compiler Errors During Build

**Problem:** Source code won't compile.

**Solutions:**
1. **Missing Units:**
   ```
   Error: Can't open unit file 'COMMON.TPU'
   ```
   - Ensure all .PAS files are present
   - Compile units in correct order
   - Check unit search path in IDE

2. **Version Incompatibility:**
   ```
   Error: Identifier not found
   ```
   - Use Turbo Pascal 7.0 or Free Pascal
   - Check compiler directives
   - Review conditional compilation

3. **Memory Issues:**
   ```
   Fatal: Heap overflow
   ```
   - Increase heap size in DOSBox
   - Compile in DOS real mode
   - Use Free Pascal for large memory model

### DOSBox Configuration Problems

**Problem:** BBS runs poorly or crashes in DOSBox.

**Solutions:**
1. **Optimize DOSBox Config:**
   ```ini
   [cpu]
   core=dynamic
   cputype=pentium_slow
   cycles=max

   [dos]
   xms=true
   ems=true
   umb=true

   [serial]
   serial1=nullmodem server:23
   ```

2. **Mount with Correct Options:**
   ```
   mount c /path/to/renegade -freesize 1024
   ```

3. **Disable Speed Throttling:**
   - Remove cycles limit
   - Set core to dynamic
   - Disable frameskip

## Startup Problems

### BBS Won't Start

**Problem:** Executable runs but immediately exits.

**Solutions:**
1. **Check Error Level:**
   ```batch
   RENEGADE.EXE
   ECHO %ERRORLEVEL%
   ```
   - 0 = Normal exit
   - 1 = Error occurred
   - Other = Specific error codes

2. **Review ERROR.LOG:**
   ```
   TYPE ERROR.LOG
   ```
   Look for:
   - File access errors
   - Missing files
   - Configuration problems

3. **Run in Local Mode:**
   ```
   RENEGADE.EXE /L
   ```
   Test local login to isolate communication issues.

4. **Check File Locks:**
   - Ensure no other instance is running
   - Delete *.LOK files in DATA directory
   - Check for crashed node locks

### Node Already in Use Error

**Problem:** "Node in use" message when starting.

**Solutions:**
1. **Remove Lock Files:**
   ```
   DEL DATA\NODE*.LOK
   DEL DATA\*.LCK
   ```

2. **Check Running Processes:**
   ```
   ps aux | grep renegade    # Linux
   tasklist | find "RENEGADE"  # Windows
   ```

3. **Verify Node Number:**
   ```
   RENEGADE.EXE /N1
   ```
   Ensure node number isn't already active.

### Configuration File Errors

**Problem:** BBS reports configuration file corruption.

**Solutions:**
1. **Restore from Backup:**
   ```
   COPY BACKUP\CONFIG.DAT DATA\CONFIG.DAT
   ```

2. **Rebuild Configuration:**
   - Run RGCONFIG.EXE
   - Select "Rebuild Configuration"
   - Re-enter system settings

3. **Check File Size:**
   ```
   DIR DATA\CONFIG.DAT
   ```
   Compare with known good backup.

## User Access Issues

### Users Cannot Login

**Problem:** Login fails with valid credentials.

**Solutions:**
1. **Check Security Level:**
   - Security level 0 = Account disabled
   - Increase to minimum 10

2. **Verify Password:**
   - Edit user account
   - Reset password
   - Check for special characters

3. **Check Account Expiration:**
   - Review expiration date
   - Set to future date or blank

4. **Review Access Flags:**
   - Ensure required flags are set
   - Check for LOCKOUT flag

### New Users Cannot Register

**Problem:** New user registration fails or hangs.

**Solutions:**
1. **Check New User Security:**
   - RGCONFIG > Security Levels
   - Verify level 10 exists
   - Set appropriate defaults

2. **Review Registration Settings:**
   - Enable new user registration
   - Check questionnaire configuration
   - Verify callback settings (if enabled)

3. **Check User Database:**
   ```
   RGCONFIG > Utilities > Pack User Database
   ```

4. **Disk Space:**
   ```
   DIR C:
   ```
   Ensure adequate free space.

### Time Limit Problems

**Problem:** Users immediately timed out.

**Solutions:**
1. **Check Time Settings:**
   - RGCONFIG > Security Levels
   - Verify daily time limit
   - Check time banking settings

2. **System Clock:**
   ```
   TIME
   DATE
   ```
   Ensure system clock is correct.

3. **Event Conflicts:**
   - Review event scheduler
   - Check for forced events
   - Disable overlapping events

## Message Base Problems

### Cannot Read Messages

**Problem:** Message base appears empty or errors occur.

**Solutions:**
1. **Pack Message Base:**
   ```
   Sysop Menu > Utilities > Pack Messages
   ```

2. **Rebuild Index:**
   ```
   Sysop Menu > Utilities > Rebuild Message Index
   ```

3. **Check File Permissions:**
   ```
   ATTRIB -R MSGS\*.MSG
   ```

4. **Verify Message Path:**
   - RGCONFIG > Message Areas
   - Check path configuration
   - Ensure directory exists

### Messages Not Saving

**Problem:** Posted messages disappear.

**Solutions:**
1. **Disk Space:**
   ```
   CHKDSK C:
   ```
   Ensure sufficient free space.

2. **File Locking:**
   - Check for multi-node conflicts
   - Verify lock file handling
   - Review SHARE.EXE loading

3. **Message Base Limits:**
   - Check maximum message count
   - Increase limit if needed
   - Enable message rotation

### Thread Linking Broken

**Problem:** Message replies not properly linked.

**Solutions:**
1. **Rebuild Threads:**
   ```
   Sysop Menu > Utilities > Rebuild Message Threads
   ```

2. **Check Message Numbers:**
   - Ensure sequential numbering
   - Pack message base
   - Renumber messages

## File Area Issues

### Cannot Upload Files

**Problem:** File uploads fail or hang.

**Solutions:**
1. **Check Upload Path:**
   - RGCONFIG > File Areas
   - Verify upload directory exists
   - Check write permissions

2. **Disk Space:**
   ```
   DIR C:
   ```
   Ensure sufficient free space.

3. **Protocol Configuration:**
   - RGCONFIG > Protocols
   - Verify protocol command lines
   - Test protocol separately

4. **Upload Testing:**
   - RGCONFIG > File Settings
   - Check archive testing configuration
   - Verify test commands work

### Downloads Failing

**Problem:** File downloads don't complete.

**Solutions:**
1. **Check File Existence:**
   ```
   DIR FILES\area\filename.zip
   ```
   Verify file is present.

2. **Protocol Issues:**
   - Try different protocol
   - Check protocol configuration
   - Verify external protocol driver

3. **Ratio Problems:**
   - Check user's upload/download ratio
   - Verify ratio requirements
   - Grant ratio exemption if needed

4. **Time Limits:**
   - Ensure user has sufficient time
   - Grant additional time
   - Disable time checking temporarily

### File Listings Incorrect

**Problem:** File areas show wrong files or missing files.

**Solutions:**
1. **Rebuild File Database:**
   ```
   Sysop Menu > Utilities > Rebuild File Index
   ```

2. **Remove Orphaned Entries:**
   - Manually review file listings
   - Delete entries for missing files
   - Clean up database

3. **Check FILE_ID.DIZ Extraction:**
   - Verify archive utility configuration
   - Test extraction manually
   - Update descriptions if needed

## Door Game Problems

### Door Won't Launch

**Problem:** Door games fail to start.

**Solutions:**
1. **Check Door Configuration:**
   - RGCONFIG > Doors
   - Verify command line path
   - Check for typos in path

2. **Test Door Manually:**
   ```
   CD DOORS\DOORNAME
   START.BAT 1
   ```
   Run door outside BBS to test.

3. **Dropfile Issues:**
   - Check dropfile type configuration
   - Verify dropfile is created
   - Review dropfile contents

4. **Door Lock Files:**
   ```
   DEL DOORS\DOORNAME\*.LOK
   DEL DOORS\DOORNAME\*.LCK
   ```

### Door Crashes or Hangs

**Problem:** Door starts but crashes or hangs.

**Solutions:**
1. **Check Door Compatibility:**
   - Verify door is DOS compatible
   - Check for Windows-only doors
   - Review door documentation

2. **Memory Issues:**
   - Check available memory
   - Increase DOSBox memory
   - Close other programs

3. **COM Port Problems:**
   - Verify fossil driver loaded
   - Check COM port configuration
   - Test different COM port

4. **Node Conflicts:**
   - Ensure node-specific directories
   - Check for data file conflicts
   - Use separate door instances

### Door Doesn't Return to BBS

**Problem:** Door exits but BBS doesn't resume.

**Solutions:**
1. **Check Error Level:**
   - Door may be returning error
   - Review door exit codes
   - Modify batch file handling

2. **Batch File Issues:**
   ```batch
   @ECHO OFF
   CD \RENEGADE\DOORS\DOORNAME
   DOOR.EXE %1 %2 %3
   CD \RENEGADE
   EXIT
   ```
   Ensure proper batch file structure.

3. **Time Synchronization:**
   - Door may not update time used
   - Check time tracking
   - Manually adjust user time

## Network and Telnet Issues

### Cannot Connect via Telnet

**Problem:** Remote users cannot connect.

**Solutions:**
1. **Check Telnet Server:**
   - Verify telnet server is running
   - Check server configuration
   - Review server logs

2. **Firewall Configuration:**
   ```bash
   # Linux
   sudo ufw allow 23/tcp

   # Windows
   netsh advfirewall firewall add rule name="Telnet" dir=in action=allow protocol=TCP localport=23
   ```

3. **Port Forwarding:**
   - Configure router port forwarding
   - Forward port 23 to BBS server
   - Use port checker tool to verify

4. **Test Locally:**
   ```
   telnet localhost 23
   ```

### Connection Drops Frequently

**Problem:** Users get disconnected randomly.

**Solutions:**
1. **Check Network Stability:**
   - Review network logs
   - Check for packet loss
   - Test network connectivity

2. **Timeout Settings:**
   - RGCONFIG > Network Settings
   - Increase timeout values
   - Adjust idle timeout

3. **Buffer Settings:**
   - Increase buffer sizes
   - Adjust telnet server settings
   - Review flow control

### ANSI Graphics Garbled

**Problem:** ANSI displays incorrectly for remote users.

**Solutions:**
1. **Terminal Emulation:**
   - Verify user has ANSI terminal
   - Recommend SyncTERM client
   - Check terminal settings

2. **Character Set:**
   - Ensure UTF-8/CP437 compatibility
   - Check font selection
   - Review ANSI files for corruption

3. **Line Endings:**
   - Check CR/LF settings
   - Verify telnet negotiation
   - Adjust newline handling

## Performance Problems

### BBS Running Slowly

**Problem:** System response is sluggish.

**Solutions:**
1. **Check CPU Usage:**
   - Review running processes
   - Close unnecessary programs
   - Check for malware

2. **Disk Performance:**
   ```
   CHKDSK C: /F
   ```
   Check for disk errors and fragmentation.

3. **Optimize Database:**
   ```
   Sysop Menu > Utilities > Pack Databases
   ```
   Pack all databases regularly.

4. **Memory Management:**
   - Close unused applications
   - Increase virtual memory
   - Upgrade RAM if needed

### Multi-Node Slowdowns

**Problem:** Performance degrades with multiple users.

**Solutions:**
1. **Record Locking:**
   - Ensure SHARE.EXE is loaded
   - Review lock file management
   - Optimize database access

2. **Disk I/O:**
   - Use faster storage (SSD)
   - Defragment disk
   - Optimize file placement

3. **Resource Allocation:**
   - Increase node time slices
   - Balance CPU allocation
   - Review DOSBox configuration

## Database Corruption

### User Database Corrupt

**Problem:** User database shows errors or crashes.

**Solutions:**
1. **Restore from Backup:**
   ```
   COPY BACKUP\USERS.DAT DATA\USERS.DAT
   ```

2. **Rebuild Database:**
   ```
   Sysop Menu > Utilities > Rebuild User Database
   ```

3. **Export/Import Users:**
   - Export to text file
   - Fix corrupted entries
   - Re-import users

### Message Base Corrupt

**Problem:** Message base unreadable or crashes.

**Solutions:**
1. **Pack and Rebuild:**
   ```
   Sysop Menu > Utilities > Pack Messages
   Sysop Menu > Utilities > Rebuild Message Index
   ```

2. **Export Messages:**
   - Export to QWK packet
   - Delete corrupt message base
   - Re-import messages

3. **Start Fresh:**
   - Backup current messages
   - Create new message base
   - Manually copy salvageable messages

### File Database Issues

**Problem:** File database corrupted.

**Solutions:**
1. **Rebuild from Disk:**
   ```
   Sysop Menu > Utilities > Rebuild File Index
   ```
   Scans directories and rebuilds database.

2. **Manual Recovery:**
   - Export file listings
   - Delete database
   - Re-import with descriptions

## Event Scheduler Issues

### Events Not Running

**Problem:** Scheduled events don't execute.

**Solutions:**
1. **Check Event Configuration:**
   - RGCONFIG > Events
   - Verify event time
   - Check event enabled flag

2. **Review Event Log:**
   ```
   TYPE LOGS\EVENT.LOG
   ```
   Look for execution errors.

3. **Test Event Manually:**
   - Run event command directly
   - Check for errors
   - Verify paths

4. **Check System Time:**
   ```
   TIME
   DATE
   ```
   Ensure system clock is correct.

### Events Conflict with Users

**Problem:** Events kick users off unexpectedly.

**Solutions:**
1. **Adjust Event Times:**
   - Schedule during low-usage periods
   - Review usage statistics
   - Move to overnight hours

2. **Change Event Type:**
   - Use background events instead of forced
   - Allow concurrent user access
   - Adjust priority

3. **Warning Messages:**
   - Configure event warnings
   - Give users notice
   - Increase warning time

## Common Error Messages

### "File Not Found"

**Causes and Solutions:**

1. **Missing File:**
   - Check file path
   - Verify file exists
   - Restore from backup

2. **Wrong Directory:**
   - Review path configuration
   - Use absolute paths
   - Check current directory

3. **Permissions:**
   - Check file permissions
   - Verify read access
   - Adjust ownership

### "Access Denied"

**Causes and Solutions:**

1. **File Locked:**
   - Another process has file open
   - Close other instances
   - Remove lock files

2. **Permissions:**
   - Insufficient file permissions
   - Grant read/write access
   - Check owner/group

3. **Read-Only:**
   ```
   ATTRIB -R filename
   ```

### "Disk Full"

**Causes and Solutions:**

1. **No Free Space:**
   ```
   DIR C:
   ```
   Delete unnecessary files.

2. **Quota Exceeded:**
   - Check disk quotas
   - Request increase
   - Move to larger disk

3. **Clean Up:**
   - Delete old logs
   - Archive messages
   - Remove orphaned files

### "Out of Memory"

**Causes and Solutions:**

1. **Insufficient RAM:**
   - Close other programs
   - Increase DOSBox memory
   - Upgrade system RAM

2. **Memory Leaks:**
   - Restart BBS
   - Update software
   - Report bug

3. **Large Files:**
   - Process in chunks
   - Optimize code
   - Increase heap size

### "Invalid Password"

**Causes and Solutions:**

1. **Wrong Password:**
   - Reset user password
   - Check for typos
   - Verify caps lock

2. **Corrupted User:**
   - Edit user account
   - Set new password
   - Verify user record

3. **Security Level:**
   - Check security level isn't 0
   - Verify account not locked
   - Review access flags

### "Database Error"

**Causes and Solutions:**

1. **Corruption:**
   - Pack database
   - Rebuild indexes
   - Restore from backup

2. **Version Mismatch:**
   - Update to compatible version
   - Run migration tool
   - Rebuild database

3. **Disk Error:**
   ```
   CHKDSK C: /F
   ```
   Check and repair disk.

## Advanced Troubleshooting

### Enable Debug Logging

Add to configuration:
```pascal
{$DEFINE DEBUG}
```

Or run with debug flag:
```
RENEGADE.EXE /DEBUG
```

### Trace Execution

Use debugger:
```
TD RENEGADE.EXE
```

Set breakpoints and watch variables.

### Monitor File Access

Use file monitor tool:
```bash
# Linux
strace -e file ./renegade

# Windows
procmon.exe
```

### Network Debugging

Capture network traffic:
```bash
tcpdump -i eth0 port 23 -w telnet.pcap
wireshark telnet.pcap
```

## Getting Help

### Before Asking for Help

1. **Check This Guide**: Review relevant sections
2. **Search Issues**: GitHub issue tracker
3. **Review Logs**: ERROR.LOG, EVENT.LOG, CALLER.LOG
4. **Test Systematically**: Isolate the problem
5. **Document Issue**: Note exact error messages

### Reporting Bugs

Include:
- **Renegade Version**: Version number
- **Environment**: OS, DOSBox version, etc.
- **Steps to Reproduce**: Detailed steps
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Error Messages**: Exact error text
- **Log Files**: Relevant log excerpts
- **Screenshots**: If applicable

### GitHub Issues

Submit issue at: https://github.com/fluhartyml/RenegadeBBS/issues

Use template:
```markdown
**Description**
Brief description of problem

**Environment**
- Renegade Version:
- OS:
- DOSBox Version:

**Steps to Reproduce**
1. Step one
2. Step two
3. Step three

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happens

**Error Messages**
```
Error text here
```

**Logs**
```
Log excerpts here
```
```

## Additional Resources

- [User Guide](User-Guide.md) - Operation instructions
- [Technical Details](Technical-Details.md) - Architecture information
- [Development](Development.md) - Contributing code
- [Features](Features.md) - Feature documentation

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

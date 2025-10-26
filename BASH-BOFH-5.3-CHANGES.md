# Bash-BOFH 5.3 Port

This document describes the changes made to port the bash-bofh-2.05b-0.0.1 patch to bash-5.3.

## Overview

The bash-BOFH patch adds command logging functionality to bash via syslog. All commands executed in bash can be logged for security auditing purposes. The logging can be configured to work in two modes:

1. **Interactive-only mode** (default): Logs only commands from interactive shells
2. **All shells mode**: Logs commands from both interactive shells and shell scripts

## Files Modified

### 1. config.h.in

**Location:** End of file, before `#include "config-bot.h"`

**Changes Added:**
```c
/* Bash-bofh specific define templates */
#undef BOFH
#undef SCRIPT_BOFH
#undef BOFH_LOGFACILITY
#undef BOFH_LOGLEVEL
```

### 2. configure.ac

**Location:** End of file, before `AC_OUTPUT`

**Changes Added:**
```bash
dnl Bash-bofh configuration options
opt_bofh=yes
opt_script_bofh=no
opt_bofh_logfacility=LOG_USER
opt_bofh_loglevel=LOG_INFO

AC_ARG_ENABLE(bofh, AS_HELP_STRING([--enable-bofh], [enable bash-BOFH logging (default)]), opt_bofh=$enableval)
AC_ARG_ENABLE(script-bofh, AS_HELP_STRING([--enable-script-bofh], [enable shellscript logging (disabled by default)]), opt_script_bofh=$enableval)
AC_ARG_WITH(bofh-logfacility, AS_HELP_STRING([--with-bofh-logfacility=FACILITY], [BOFH syslog facility (LOG_USER)]), opt_bofh_logfacility=$withval)
AC_ARG_WITH(bofh-loglevel, AS_HELP_STRING([--with-bofh-loglevel=LEVEL], [BOFH syslog level (LOG_INFO)]), opt_bofh_loglevel=$withval)

if test $opt_bofh = yes; then
AC_DEFINE(BOFH)
fi
if test $opt_script_bofh = yes; then
AC_DEFINE(SCRIPT_BOFH)
fi

AC_DEFINE_UNQUOTED(BOFH_LOGFACILITY,$opt_bofh_logfacility)
AC_DEFINE_UNQUOTED(BOFH_LOGLEVEL,$opt_bofh_loglevel)
```

### 3. shell.c

**Changes:**

#### A. Header Includes (after line 98)
```c
#ifdef BOFH
#include <syslog.h>
#include <sys/types.h>
#endif
```

#### B. Global Variable Declaration (after line 151)
```c
#ifdef BOFH
struct passwd *pwd_ent;
#endif
```

#### C. Interactive Shell Logging (in init_interactive() function, before closing brace)
```c
#ifdef BOFH
#ifndef SCRIPT_BOFH
  openlog("bash", LOG_PID, BOFH_LOGFACILITY);
  pwd_ent = getpwuid(getuid());
  syslog(BOFH_LOGLEVEL, "interactive shell started by username: %s UID: %d EUID: %d GID: %d EGID: %d",
         pwd_ent->pw_name, pwd_ent->pw_uid, geteuid(), getgid(), getegid());
#endif
#endif
```

#### D. Non-Interactive Shell Logging (in init_noninteractive() function, before closing brace)
```c
#ifdef BOFH
#ifdef SCRIPT_BOFH
  openlog("bash", LOG_PID|LOG_NDELAY, BOFH_LOGFACILITY);
  pwd_ent = getpwuid(getuid());
  syslog(BOFH_LOGLEVEL, "shell started by username: %s UID: %d EUID: %d GID: %d EGID: %d",
         pwd_ent->pw_name, pwd_ent->pw_uid, geteuid(), getgid(), getegid());
#endif
#endif
```

### 4. parse.y

**Changes:**

#### A. Header Includes (after line 95, after PROMPT_STRING_DECODE section)
```c
#ifdef BOFH
#  include <syslog.h>
#  include <pwd.h>
#  include <sys/types.h>
#endif
```

#### B. Local Variable in shell_getc() (after line 2485)
```c
#ifdef BOFH
  struct passwd *pwd_ent;
#endif
```

#### C. Command Logging (after `#endif /* HISTORY */` around line 2711, before `if (shell_input_line)`)
```c
#ifdef BOFH
#ifdef SCRIPT_BOFH
      pwd_ent = getpwuid(getuid());
      syslog(BOFH_LOGLEVEL, "[%s] %s", pwd_ent->pw_name, shell_input_line);
#endif
#endif

#ifdef BOFH
#ifndef SCRIPT_BOFH
      if (remember_on_history && shell_input_line && shell_input_line[0]){
       pwd_ent = getpwuid(getuid());
       syslog(BOFH_LOGLEVEL, "[%s] %s", pwd_ent->pw_name, shell_input_line);
      }
#endif
#endif
```

## Build Instructions

1. Apply the changes to bash-5.3 source files as documented above
2. Regenerate the configure script:
   ```bash
   cd bash-5.3
   autoconf
   ```

3. Configure with BOFH options:
   ```bash
   # Default: Interactive-only logging with LOG_USER facility and LOG_INFO level
   ./configure --enable-bofh

   # Enable logging for shell scripts too
   ./configure --enable-bofh --enable-script-bofh

   # Custom syslog facility and level
   ./configure --enable-bofh --with-bofh-logfacility=LOG_LOCAL0 --with-bofh-loglevel=LOG_DEBUG

   # Disable BOFH logging completely
   ./configure --disable-bofh
   ```

4. Build and install:
   ```bash
   make
   sudo make install
   ```

## Configuration Options

### --enable-bofh / --disable-bofh
Enable or disable bash-BOFH logging. Default: **enabled**

### --enable-script-bofh / --disable-script-bofh
Enable or disable logging for non-interactive shells (scripts). Default: **disabled**

When disabled, only interactive shell commands are logged.
When enabled, ALL commands including those from scripts are logged (can be very noisy).

### --with-bofh-logfacility=FACILITY
Set the syslog facility for BOFH logging. Default: **LOG_USER**

Available facilities: LOG_USER, LOG_LOCAL0, LOG_LOCAL1, ..., LOG_LOCAL7, etc.
See `man 3 syslog` for a complete list.

### --with-bofh-loglevel=LEVEL
Set the syslog priority level for BOFH logging. Default: **LOG_INFO**

Available levels: LOG_DEBUG, LOG_INFO, LOG_NOTICE, LOG_WARNING, LOG_ERR, LOG_CRIT, LOG_ALERT, LOG_EMERG
See `man 3 syslog` for details.

## Testing

The modified bash-5.3 in this directory has been successfully built and tested with BOFH support enabled.

To verify BOFH is compiled in:
```bash
strings bash | grep "interactive shell started"
nm bash | grep syslog
```

## Log Format

### Shell Startup (Interactive Mode)
```
bash[PID]: interactive shell started by username: USERNAME UID: 1000 EUID: 1000 GID: 1000 EGID: 1000
```

### Shell Startup (Script Mode, if SCRIPT_BOFH enabled)
```
bash[PID]: shell started by username: USERNAME UID: 1000 EUID: 1000 GID: 1000 EGID: 1000
```

### Command Execution
```
bash[PID]: [USERNAME] command line here
```

## Syslog Configuration

To capture bash-BOFH logs, configure your syslog daemon (rsyslog, syslog-ng, etc.).

Example rsyslog configuration (`/etc/rsyslog.d/bash-bofh.conf`):
```
# Log all bash commands to a separate file
user.*    /var/log/bash-commands.log

# Or if using a custom facility like LOG_LOCAL0:
local0.*  /var/log/bash-commands.log
```

Remember to restart rsyslog after configuration changes:
```bash
sudo systemctl restart rsyslog
```

## Security Considerations

1. **Log File Permissions**: Ensure log files have appropriate permissions to prevent users from reading or modifying them.
   ```bash
   sudo chmod 600 /var/log/bash-commands.log
   sudo chown root:root /var/log/bash-commands.log
   ```

2. **Evasion**: This logging can be circumvented in various ways (executing binaries directly, using other shells, etc.). It's meant as an audit trail, not an absolute security measure.

3. **Performance**: With SCRIPT_BOFH enabled, logging can be very noisy and may impact performance.

4. **Disk Space**: Command logging can generate significant amounts of log data. Implement log rotation.

## Split-Userlog Utility

The original patch included a utility to split bash-BOFH logs by username. This utility is located in:
```
split-userlog/
```

To build and install:
```bash
cd split-userlog
make
sudo make install
```

Usage:
```bash
split-userlog /var/log/bash-commands.log [output_directory]
```

This will create separate `USERNAME.log` files for each user found in the log.

## Original Patch Information

- Original patch: bash-bofh-2.05b-0.0.1
- Original author: EF <ef@ccitt5.net>
- Original website: http://www.ccitt5.net
- Target bash version: 2.05b (2003)
- Ported to: bash-5.3 (2024/2025)

## Changes from Original Patch

1. Updated autoconf syntax from AC_HELP_STRING to AS_HELP_STRING (modern autoconf requirement)
2. Updated configure option name from --disable-script-bofh to --enable-script-bofh with default disabled for clarity
3. Adapted to bash-5.3 code structure (function names, locations remain similar)
4. All core functionality preserved and working identically to the original patch

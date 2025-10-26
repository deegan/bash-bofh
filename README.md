# Bash-BOFH Patch for Bash 5.3

This patch adds command logging functionality to bash 5.3 via syslog, similar to the original bash-bofh-2.05b-0.0.1 patch.

## Quick Start

### 1. Download and Extract Bash 5.3

```bash
wget https://ftp.gnu.org/gnu/bash/bash-5.3.tar.gz
tar xzf bash-5.3.tar.gz
cd bash-5.3
```

### 2. Apply the Patch

```bash
patch -p1 < ../bash-bofh-5.3.patch
```

### 3. Regenerate Configure Script

```bash
autoconf
```

### 4. Configure, Build, and Install

```bash
# Default configuration (interactive-only logging)
./configure --enable-bofh

# Or with custom options
./configure --enable-bofh --enable-script-bofh \
    --with-bofh-logfacility=LOG_LOCAL0 \
    --with-bofh-loglevel=LOG_INFO

# Build
make

# Install
sudo make install
```

## Configuration Options

- `--enable-bofh` - Enable BOFH logging (default: enabled)
- `--disable-bofh` - Disable BOFH logging completely
- `--enable-script-bofh` - Log commands from scripts too (default: disabled, interactive only)
- `--with-bofh-logfacility=FACILITY` - Syslog facility (default: LOG_USER)
- `--with-bofh-loglevel=LEVEL` - Syslog level (default: LOG_INFO)

## What Gets Logged

### Interactive Mode (default)
- Shell startup with user info
- All commands entered in interactive shells

### Script Mode (with --enable-script-bofh)
- Shell startup for all shells
- All commands from both interactive shells AND scripts

## Log Format

```
bash[12345]: interactive shell started by username: john UID: 1000 EUID: 1000 GID: 1000 EGID: 1000
bash[12345]: [john] ls -la
bash[12345]: [john] cat /etc/passwd
```

## Syslog Configuration

Add to `/etc/rsyslog.d/bash-bofh.conf`:

```
# Log bash commands to separate file
user.*    /var/log/bash-commands.log
```

Then restart rsyslog:
```bash
sudo systemctl restart rsyslog
```

## Files Modified by This Patch

- `config.h.in` - Add configuration defines
- `configure.ac` - Add autoconf options
- `shell.c` - Add shell initialization logging
- `parse.y` - Add command execution logging

## Security Notes

1. Set proper permissions on log files:
   ```bash
   sudo chmod 600 /var/log/bash-commands.log
   sudo chown root:root /var/log/bash-commands.log
   ```

2. This provides an audit trail but can be circumvented (executing binaries directly, using other shells, etc.)

3. Script mode (`--enable-script-bofh`) can generate VERY large logs

4. Implement log rotation for the command log files

## Credits

- Original bash-bofh patch: EF <ef@ccitt5.net>
- Original patch URL: http://www.ccitt5.net
- Ported to bash-5.3 by: Claude Code

## See Also

- `BASH-BOFH-5.3-CHANGES.md` - Detailed technical documentation of changes
- Original README in parent directory for split-userlog utility

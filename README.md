# 🐧 Linux Command Cheat Sheet

A detailed and practical reference for essential Linux commands — for developers, sysadmins, and power users.

---

## 📁 1. Directory Navigation & Listing
```bash
ls              # List files in the current directory
ls -l           # Long listing (permissions, ownership, size, date)
ls -a           # Include hidden files
ls -lh          # Long listing with human-readable sizes
ls -lt          # Sort by modification time (newest first)
ls /etc         # List contents of /etc directory
```

## 📄 dir — Alternative to ls
```bash
dir             # Similar to ls
dir -l          # Long listing format
```

## 🚪 cd — Change Directory
```
cd /home        # Go to /home directory
cd ~            # Go to home directory
cd ..           # Move one level up
cd -            # Go back to previous directory
pwd             # Print current working directory
```

## 🔎 grep — Search Text Patterns in Files
```
grep "error" file.txt             # Find 'error' in file.txt
grep -i "error" file.txt          # Case-insensitive search
grep -r "main" /etc               # Recursively search in /etc
grep -n "failed" /var/log/syslog  # Show line numbers
grep -v "INFO" app.log            # Show lines that do NOT contain 'INFO'
```

## 🗂️ find — Locate Files or Directories
```
find /home -name "*.txt"              # Find all .txt files in /home
find . -type d -name "config"         # Find directories named 'config'
find / -size +100M                    # Find files larger than 100MB
find . -mtime -2                      # Files modified in the last 2 days
find . -perm 644                      # Files with specific permission
```

## 🌳 tree — Visualize Directory Structure
```
tree                # Display tree view of current directory
tree -L 2           # Limit depth to 2 levels
tree -a             # Include hidden files
```

## 🔑 chmod — Change File Permissions
```
# Octal Values
# 1 = Execute
# 2 = Write
# 4 = Read

chmod 755 script.sh       # rwxr-xr-x (owner can do all)
chmod 644 file.txt        # rw-r--r-- (common for text files)
chmod +x install.sh       # Add execute permission
chmod -w config.cfg       # Remove write permission
```

## 👤 chown — Change File Ownership
```
chown user file.txt               # Change owner
chown user:group file.txt         # Change owner and group
sudo chown -R root:root /etc/app  # Recursively change owner and group
```

## 🏗️ mkdir — Create Directories
```
mkdir new_folder                  # Create directory
mkdir -p /tmp/project/src         # Create nested directories
rmdir empty_folder                # Remove empty directory
rm -rf unwanted_folder            # Force remove directory with contents
```

## 📘 man — Manual Pages
```
man ls            # Detailed manual for ls
man grep          # Manual for grep command
man -k process    # Search manual pages by keyword
```

## 💬 -h / --help — Quick Help
```
ls --help         # Show quick usage summary
grep -h           # (Some commands use -h for help, others for “hide header”)
```

## 🧠 ps — View Active Processes
```
ps                # Show processes for current shell
ps -e             # Show all processes
ps -f             # Full-format listing
ps aux            # Show all processes with details (user, CPU, memory)
```

## 💀 kill — Terminate Processes
```
ps aux | grep firefox        # Find process ID (PID)
kill 1234                    # Kill process by PID
kill -9 1234                 # Force kill (SIGKILL)
pkill firefox                # Kill by process name
```

## 📊 htop — Interactive Process Viewer
```
htop                         # Real-time CPU, memory, and process stats
```

## 🧰 7. System & Package Management
```⚡ sudo — Run Commands as Superuser
sudo command                 # Run a command as root
sudo -i                      # Open root shell
sudo !!                      # Rerun previous command as sudo
```

## 📦 apt — Debian/Ubuntu Package Manager
```
sudo apt update              # Refresh package lists
sudo apt upgrade             # Upgrade all packages
sudo apt install git         # Install package
sudo apt remove nginx        # Uninstall package
sudo apt autoremove          # Remove unused dependencies
sudo apt list --installed    # Show installed packages
```

## 🔄 reboot / shutdown
```
sudo reboot                  # Reboot system
sudo shutdown now            # Shut down immediately
sudo shutdown -r now         # Restart system immediately
```

## 🧩 systemctl — Manage Systemd Services
```
sudo systemctl status mysql          # Check service status
sudo systemctl start apache2         # Start a service
sudo systemctl stop apache2          # Stop a service
sudo systemctl restart apache2       # Restart a service
sudo systemctl enable nginx          # Auto-start on boot
sudo systemctl disable nginx         # Disable auto-start
sudo systemctl list-units --type=service   # List all services
```

## 🗄️ mysql — Access MySQL CLI
```
sudo mysql -u root -p                 # Login as root user
SHOW DATABASES;                      # View all databases
EXIT;                                # Exit MySQL prompt
```

## 🧹 Useful Shortcuts & Tips
```
clear               # Clear terminal screen
history             # Show previously used commands
!!                  # Repeat last command
!sudo               # Repeat last command with sudo
ctrl + c            # Stop current process
ctrl + l            # Clear screen (same as clear)
ctrl + r            # Search command history
```

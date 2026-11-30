Linux Command-Line Reference

This document summarizes the Linux commands practiced during the Kali Linux Fundamentals lab.

System Information

Check Last Boot Time

who -b

Displays the last system boot time.

Check Linux Kernel Version

uname -r

Displays the currently running Linux kernel version.

Network Information

Display Network Interface Information

ip addr show eth0

Displays network configuration and IP address information for the eth0 interface.

Perform DNS Lookup

host fake.google.com

Resolves a hostname using DNS.

Disk Management

Check Available Disk Space

df -h /dev/sda1

Displays disk usage in human-readable units.

File System Navigation

List Root Directory

ls -l /

Displays the contents of the root directory.

Identify Current Directory

pwd

Prints the current working directory.

Environment Variables

Display PATH

echo $PATH

Displays the directories searched by the shell when locating executable commands.

File Ownership and Permissions

Create a File

touch ~/temp.txt

Change File Ownership

sudo chown root:root ~/temp.txt

Verify File Ownership

ls -l ~/temp.txt

Delete the File

rm ~/temp.txt

Administrative Privileges

The sudo command allows authorized users to execute commands with elevated privileges.

The lab demonstrated how administrative permissions are required to change file ownership to root, while deleting a file from a user-owned directory does not necessarily require root privileges.

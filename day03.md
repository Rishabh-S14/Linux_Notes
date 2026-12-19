# Day 3 : User Management & System Info Commands

- Added two users using `useradd` instead of `adduser`.
- Set passwords for both users and assigned their home directories using `usermod -d`.
- `useradd` does not create a home directory by default. Also, when assigned using `usermod -d`, the directory is not created on disk, so it has to be created manually using `sudo mkdir -p`, and then its ownership has to be assigned to the user using `sudo chown user dir`.
- A user can be locked/unlocked using `sudo passwd -l Emp1` and `sudo passwd -u Emp1`.
- `userdel` : to delete a user account
- `uname` : Prints the kernel name. Output is `Linux`.
- `uname -a` : Prints all system information. Kernel name, hostname, kernel version, architecture, etc.
- `uptime` : Shows how long the system has been running, number of logged-in users, and load average.

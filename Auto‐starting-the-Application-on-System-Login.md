# Auto-starting guide

There are several ways to automatically start a executable on system boot or user login. This document outlines three common methods: cron jobs, systemd services, and startup applications.

## 1. Cron Jobs (Recommended)

Cron is a time-based job scheduler in Unix-like operating systems. While it's primarily used for scheduling tasks, it can also be used to run programs at startup.

To set up a cron job:

1. Open the terminal and use `sudo` to edit the system-wide crontab file:

   ```
   sudo nano /etc/crontab
   ```

2. Add the following line to run your program at reboot as root:

   ```
   @reboot root /path/to/your/executable
   ```

   Note: Make sure to add this line under any existing content in the file, such as "Example of job definitions" or "Global variables" sections.

3. Save and exit the editor (in nano, press Ctrl+X, then Y, then Enter).

For more information on cron, visit: 
- [Documentation **(Basic/User-friendly)**](https://linuxiac.com/how-to-use-cron-and-crontab-on-linux)
- [Official Documentation **(Advanced)**](https://linux.die.net/man/8/crontab)
- [Wikipedia](https://en.wikipedia.org/wiki/Cron)

## 2. Systemd Services

Systemd is the init system and service manager for many modern Linux distributions. It provides a more robust way to manage services.

To create a systemd service:

1. Create a service file in `/etc/systemd/system/`, e.g., `fanctl.service`:

   ```
   [Unit]
   Description=Nvidia fan control service from https://github.com/UnknownSuperficialNight/nvidia-fan-control
   After=network.target

   [Service]
   Type=simple
   ExecStart=/path/to/your/rust/executable
   Restart=always

   [Install]
   WantedBy=multi-user.target
   ```

2. Reload systemd, enable and start the service:

   ```
   sudo systemctl daemon-reload
   sudo systemctl enable fanctl.service
   sudo systemctl start fanctl.service
   ```

For more information on systemd, visit: 
- [Documentation **(Basic/User-friendly)**](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
- [Official Documentation **(Advanced)**](https://www.freedesktop.org/software/systemd/man/latest/systemd.service)

## 3. Startup Applications (Desktop Environment) (Not Recommended)

> **Warning**: This method is not recommended because it's difficult to obtain root permissions when using desktop environment startup applications.

Most desktop environments provide a way to add startup applications:

- GNOME: Use the "Startup Applications" tool
- KDE: Go to System Settings > Startup and Shutdown > Autostart
- XFCE: Go to Settings > Session and Startup > Application Autostart

Add an entry pointing to your executable.

## 4. Other Init Systems

For systems not using systemd, refer to the documentation for your specific init system. Some common alternatives include:

- OpenRC: Used in Gentoo and Alpine Linux
- SysV init: Traditional init system used in older Linux distributions
- Upstart: Used in older versions of Ubuntu and some other distributions

General resources for init systems:
- [Comparison of Init Systems](https://wiki.gentoo.org/wiki/Comparison_of_init_systems)

Always consult your distribution's documentation for the most accurate and up-to-date information on auto-starting applications.

# Testing Your Auto-start Configuration

Remember to test your auto-start configuration to ensure it works correctly. Here are some methods to verify:

1. For Cron Jobs:
   - Add a test line to your crontab:
   @reboot root echo "Cron job executed at $(date)" >> /tmp/cron_test.log
     - Reboot and check `/tmp/cron_test.log` for the output.
     
     **OR**

     ```
     @reboot /path/to/executable -t
     ```
     - **Note**: The `-t` or `--test_fan` flag sets the GPU fan to 100% (NVIDIA only) to verify that the program has control over the GPU. This allows you to easily confirm if the auto-start configuration is working correctly.

2. For Systemd Services:

  - Check the service status with:
```
systemctl status fanctl.service
```
  - Check system logs with:
```
journalctl -u fanctl.service
```
   - **Reminder**: use `-t` or `--test_fan` to set the GPU fan to 100% to verify that the program has control over the GPU.

   3. For Startup Applications:
      - Create a simple script that checks if the user is root and logs the result:
        ```bash
        #!/bin/bash
        if [ "$(id -u)" -eq 0 ]; then
            echo "Startup application executed as root at $(date)" >> /tmp/startup_test.log
            # Your actual script or executable command here
        else
            echo "Startup application failed: not running as root at $(date)" >> /tmp/startup_test.log
            echo "This script requires root privileges to function properly."
            exit 1
        fi
        ```
      - Add this script to your startup applications and check the log after login.
      - Note: If the user is not root, the script will log the failure and exit without executing the main functionality. 
      - **This method is generally not recommended for applications requiring root privileges.**

For your Rust executable, consider adding a `-t` or `--test` flag that performs a simple operation and exits, allowing you to easily verify its execution in auto-start configurations.

# Additional Information
- When running the executable, you want to use the `-n` or `--no_tui_output` flag to disable the text user interface output (TUI). This is useful for running the program in the background without generating unnecessary output and also saves resources since it does not calculate the UI.

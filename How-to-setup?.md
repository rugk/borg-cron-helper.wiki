## 1. Download

1. Download the  [latest release](https://github.com/rugk/borg-cron-helper/releases) of the scripts.
2. It is suggested to verify them with my [public key](https://github.com/rugk/otherfiles/blob/master/RugkGitSoftwareSignKey.txt) and/or look through the scripts, so you know what they do and that they do not do anything malicious.
   To do so just run `gpg --verify download.zip.asc`.
3. Make sure that all script are not writable by the backup user, if it is different than root.

## 2. Enter the backup parameters

In the [config directory](../blob/master/config/) you will find an example configuration file. Set the variables according to your already initialized borg backup. Each backup has its own configuration file.
Copy the template file if you want to setup more backups.

## 3. Setup statistics (optional)

To use the logging and reporting functionality, you have to create some dirs. These have to be writable by the user running the scripts.

1. For logging: Create `/var/log/borg` with appropriate permissions.
2. Create a subdirectry called `/var/log/borg/last` (configurable as [`LAST_BACKUP_DIR`](../blob/master/borgcron.sh#L9)). There the `.time` files will be written to containing the tiome of the last backup execution.
3. Include/add the [`tools/checklastbackup.sh`](../blob/master/tools/checklastbackup.sh) script to your `~/.bashrc`, `~/.zshrc` or similar, depending on your shell). It will read the `.time` files to display the time of the last execution of your backups, when you login into your shell. You may also adjust the time period ([`CRITICAL_TIME`](../blob/master/tools/checklastbackup.sh#L8)) in order to get a notification, if no successful backup has been made within that time.

## 4. Setup local log (optional)

By default `RUN_PID_DIR`, where the PID files are saved, is set to `/var/run`. It is configurable in `RUN_PID_DIR` in [`borgcron.sh`](../blob/master/orgcron.sh#L10). Note that for the system to work, the `RUN_PID_DIR` must **exist and be writable**. This is [usually done](https://askubuntu.com/questions/303120/how-folders-created-in-var-run-on-each-reboot) by init scripts or systemd, because `/var/run` is often mounted as a tempfs, so all data is deleted at shutdown and you have to recreate the dirs at the (next) startup. So either:
  * change the configuration to use a dir writable by the user, or
  * create a init.d script or systemd service file, which creates the dir in `/var/run`

In order to do the second, we provide some scripts:
* If you use systemd, copy the [`tmpfile`](../blob/master/system/tmpfile) configuration file to `/usr/lib/tmpfiles.d` (suggested name: `borg.conf`) and adjust the username/group in the script to match the user, you are running the backup.
* If you use init.d, copy the [`init`](../blob/master/system/init) script to `/etc/init.d` (suggested name: `borg`), make it executable (`chmod +x`) if necessary and enable it (`update-rc.d borg defaults`).

The script also tries to create the dirs by itself, but this may only be the last fallback and certainly only works for the default configuration when it is running as root.

If the configured dir does not exist, the backup will not run for security reasons.
To disable this feature, set [`RUN_PID_DIR`](../blob/master/borgcron.sh#L10) to an empty string (`""`). This will disable the local locking system and use borg's default locking mechanism. This is useful when you run borg v1.1.0 or higher.

**Attention:** This system assumes, that you access your borg repo in a "single-user" (one client, one server) environment. As the locking is managed locally, you should ensure, that **only one client** is allowed to access the borg repository. Otherwise **data loss may occur**, as this script automatically breaks the remote lock in the borg repository, if it is not locked locally.

## 5. Setup MySQL dump (optional)

The [`databasedump.sh`](../blob/master/tools/databasedump.sh) script can be used to dump your database(s) into a dir before executing the backup. You can do this either directly before running the backup by including [`databasedump.sh`](tools/databasedump.sh) in your config file, or you can setup a new cron job using another user, who is allowed to dump the databases into a dir. The cron job should, of course, be executed before executing the actual backup.

## 6. Setup notifications (optional)

If you use a desktop system (Xorg or Wayland) and want to get notifications of your service, you may need some configuration. First, if you run borg-cron-helper as the same user as you want to see the notifications, you do not need to change anything, it should work out of the box. If not just add the `DISPLAY=:0` variable to your borg script.
However, if you execute borg under, let's say, `root`, you may need some setup your sytem.

1. First, allow the user to communicate via DBUS. To do so, add this to your `/etc/dbus-1/session-local.conf` (if the file is not there, create it):
   ```xml
   <busconfig>
   	<policy context="default">
   		<allow user="root"/>
   	</policy>
   </busconfig>
   ```
   This used `root` as the user, where borg is executed.

2. In the borg script you need to set, at least:
    ```shell
    # variable from user where notification should be shown, is usually static
    DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
    ```

    If it does not work, you may need to set `export DISPLAY=:0`.

3. In some cases (e.g. when using Wayland) you may additionally need to allow the user to access your Xorg server. Note that only root should be allowed to do that or a user, who is really only running borg.
    As the user **where the notification should be shown** execute: `xhost +SI:localuser:<user running borg>` This has to be done at each login, as the setting does not persist.
    Alternatively use su to execute zenity as the user, where the notification should be shown. For this a `zenityProxy` function is built-in:
    ```shell
    zenityProxy() {
    	if [ -z "$1" ]; then # let script verify this proxy is there
    		return 0 # (true)
    	fi
    
    	# execute command as different user
    	su <notification user> -c "zenity $*"
    }
    ```
    As this makes use of su, it of course only works for `root`. If you want to do it in a complicated way, you could use `sudo` and edit your sudoers file to allow a different user to use sudo. Just make sure, you keep your system secure.

    Or [try to get and set the XAUTHORITY variable](https://unix.stackexchange.com/questions/10121/open-a-window-on-a-remote-x-display-why-cannot-open-display#answer-10126). In older versions this is been `/home/<notification user>/.Xauthority`.

    This has been tested with a systemd-enabled distro. Further tests and adjustions are very much appreciated.
    If you do not want to hardcode the user you can use [this function](https://gist.github.com/rugk/8f90469c96b720641d7f438cf1bef863) to get all active users. Note that however, in this case, the `DBUS_SESSION_BUS_ADDRESS` address may be different and you may need to get the correct one for the user. If you want to include all users you can just use the command `users`. But you may also need to adjust the `DBUS_SESSION_BUS_ADDRESS` variable (try `DBUS_SESSION_BUS_ADDRESS=$( su <notification user> -c 'echo $DBUS_SESSION_BUS_ADDRESS' )`).

4. Finally, the easiest step: If you want to see the borg icon in your notification, enable `GUI_OVERWRITE_ICON` in the config and adjust its path to the absolute (i.e. full) path to the `borg.png`. Note that the file *must be readable* by the user, where the notification should be shown.

## 7. Setup cron/anacron/systemd timers

Finally test the backup process. Then add the cron entry for the script (use the `crontab -e` command to edit the files): 
```
# daily backup at midnight
RANDOM_DELAY=120
00 00 * * * /path/to/borgcron_starter.sh >> /var/log/borg/allbackups.log 2>&1
```

Or anacron creating the following file in `/etc/cron.daily`, `/etc/cron.weekly` or similar:
```
#!/bin/sh
/path/to/borgcron_starter.sh >> /var/log/borg/allbackups.log 2>&1
```

Do not forget to make the anacron file executable (`chmod +x`).

Alternatively you can also use systemd:
1. Copy the [`borg.service`](../blob/master/system/borg.service) and [`borg.timer`](../blob/master/system/borg.timer) scripts to `/etc/systemd/system`.
2. Adjust the files, especially the `User` and `Group` in the service file.
3. Enable the timer: `systemctl enable borg.timer`
4. Start the timer: `systemctl start borg.timer`

You can test the execution with `systemctl start borg`.

## 8. Setup logrotate
If you use a logfile to save the output, you may also use logrotate to remove old logs. Just put the [`logrotate`](../blob/master/system/logrotate) into `/etc/logrotate.d`.


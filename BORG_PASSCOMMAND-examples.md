## Read from file

* + easy, fast
* - password still saved on disk, but when file is properly secured still better than "BORG_PASSPHRASE"

```shell
cat "path/to/example-key"
```

## Ask user for password interactively

* + password never saved on disk
* + script can run in background, but user will always see prompt
* - user has to enter it every time

```shell
zenity --password --title 'BorgBackup password for \"$BACKUP_NAME\"' --name=borg-cron-helper --class=borg-cron-helper 2> /dev/null
```

`2> /dev/null` is needed to [suppress an annoying error message](https://askubuntu.com/questions/896935/how-to-make-zenity-transient-parent-warning-disappear-permanently) of zenity. It may, however, also supress other important error messages, so if you are facing problems, try to run it without it.

(currently fails, see https://github.com/borgbackup/borg/issues/3050)


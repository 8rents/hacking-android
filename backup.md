[Android Hacking Guides](README.md)

---

# <center>Android Backup with <img src="https://raw.githubusercontent.com/8rents/_/i/logos/rsync.png" width='50%' alt='rsync' text-align='center'></center>

> <center><p><em>Creating a comprehensive backup strategy for Android devices using an external SSD, cron and rsync</em></p></center>
> 
> <center><p><em>With special concerns for large media library management and small portable devices.
</em></p></center>

---

## Android Source & Destination folders

The source folder always requires a trailing slash after the directory to copy.


- **Source** `storage/shared` is aliased to `android` in Termux  home folder.
- **Destination** `/mnt/media_rw/7BF8-7822` is aliased to `ssd2tb` in Termux home folder. 

### Testing folders

- **Source** testing folder is Uppercase `Test` and requires a trailing slash.
- **Destination** testing folder is lowercase `test` and does not require a trailing slash.


```
rsync ~/android/Test/ ~/ssd2tb/test
```

> __[!Note]__
>
> #### Why the trailing slash on source but not the destination?
>
> The goal is to have the contents pop ccof Test inside of test. Like so: 
> ```
> ~/ssd2tb/test/[files]
> ```
>
> With a trailing slash on source, it will copy that directory into dest. Ending up with:
> ```
> ~/ssd2tb/test/Test/[files]
> ```
>
> Conversely a trailing slash on dest but not source would produce:
> ```
> ~/ssd2tb/Test/test/[files]
> ```
> Which is all fucked up...

## Goals with Backup

> Due to the requirement of not erasing any files off of destination, I will need a dedicated folder to work out of. Likely `Download` and `Desktop` will need to be ignored. All File processing will need to happen on those folders before the files are filed away and archived. Working outside of those folders will end up with duplicate files.

- Move all files to a directory tree on an external drive
- Do not erase any files on Destination. The primary tree will always be being pruned. The external acts as an archival backup
- Ignore Desktop, Downloads and `Share`
- Show progress bar
- Resume if error
- Checksum files for changes

### Ignored Folders

The following folders should not be backed up either because they house duplicate data or data that has not yet been processed.

- Desktop
- Download
- Share

### Rsync Options

- `r` - recurse into directories 
- `l` - links. Copies symlinks as links
- `--append-verify` - Uses a checksum to add data on to shorter files
- `--stats` - provide some stats during transfer
- `-h` - Human readable numbers
- `-P` - partial & progress rolled into one
- `-c` - checksum files instead of times and sizes

### Test command

The temporary Source/`Test` & Destination/`test`

```
rsync -rlhcP --stats --append-verify ~/android/Test/ ~/ssd2tb/test
```

> Optionally using `-n` performs a dry run.

### Production Commands

The production flow looks like this:

1. Find all my user created symlinks in the home folder and save them to a `.sh` file in the Termux backup folder.
2. Back up the Termux home folder ignoring all of the symlinks
3. Backup the Internal Storage folder to the SSD ignoring the Desktop and Download folder which are used to work on files prior to archival.
4. Lastly set up a cron job that will run the 3 backup commandaFind all my user created symlinks in the home folder and save them to a `symlinks.sh` file in the Termux backup folder.

Here we WANT to Ignore all symlimks since they can not be added to the Internal partition or the ssd and instead put them all in a script in the Termux backup. Then when we clone our repo we can just run the install and boom our symlinks are there again.

We will make a file called `~/backup.sh`. All the following commands will be placed inside there.

#### 1. Put all symlinks into the ~/symlinks.sh file

Running this file will restore all the symlinks

In the `backup.sh` file

```
# ?
```

#### 2. Backup the Termux $HOME folder 

And put it into /Android/Termux while ignoring any symlinks. The symlinks are now on the file `/Android/Termux/symlinks.sh`.

To exclude items use the following option:

-`--exclude=PATTERN` - exclude (all symlinks)

```bash
rsync -rlhcP --stats --append-verify --exclude=?? ~/ ~/android/Android/Termux
```

#### 3. Backup Internal partition to SSD

Make sure to ignore the Desktop and Download folders

```
rsync -rlhcP --stats --append-verify ~/android/ ~/ssd2tb
```

#### 4. Write a check to see if the SSD is mounted and accessible 

Only run the contents of the `backup.sh` script if the check passes

```
# if drive is not available exit the script immediately 

```

#### 5. Creating a cron job

Now that the `backup.sh` script.is.done. We want to schedule it to run once every 15 minutes.

Create a crontab

```
# ???
```
## Configuring Rsync

We want to set up a config and log file to make this a little bit more simplified

- `--config=FILE` - set a rsyncd.conf file
-`--log-file=File` set a log file path
-`--log-file-format` - choose a format



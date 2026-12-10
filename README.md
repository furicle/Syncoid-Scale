# Syncoid-Scale
Install Syncoid on TrueNAS Scale, or reinstall after an OS update

This script has been lightly tested on both TrueNAS 25.10 Goldeneye and 27.0 (unnamed).
It may work on older versions, if you'd really like it to, send me some logs from when you try, or at least open an issue with your request. 

## Background
[TrueNAS Scale](https://www.truenas.com/truenas-scale/) is great NAS operating system, based on [Debian](https://www.debian.org) and incorporating the [ZFS](https://zfsonlinux.org/) file system.

It has built in software to do replication with other systems, with options for cloud sync, rsync and with zfs replication.

The zfs replication option, however, works best with another TrueNAS system.

Some users prefer [Sanoid](https://github.com/jimsalterjrs/sanoid) and related programs to do zfs replication, which is a Perl script and related config files and systemd units.

Sanoid can be easily installed on most linux operating systems via the native package manager, or manually.  Installing on TrueNAS Scale is not as simple, however, because the Debian operating system underneath is deliberately locked down in several ways.  This is to help the reliability and predictability of TrueNAS Scale, and probably mostly to reduce support calls. :-)

The NAS software is provided as a complete appliance, and it's developers strongly encourage not changing the underpinning OS directly.

Updates to TrueNAS Scale are provided somewhat atomically.  If changes are made to files outside the data storage areas, the changes are overwritten on every operating system update.

This script makes it easy to break the 'no end user serviceable parts inside' sticker applied to TrueNAS.  Please note this is strictly at your own risk.  
I do not believe adding a few packages from Debian and then resetting everything back is going to cause any issues, and I use this script "in production.  __But__, if it breaks, you get to keep the pieces, and I get to say "I told you so"   

## Requirements and Usage

You will need an account on the NAS that can use sudo.
Typically the first local user you set up will be able to do so.

Use ssh, or the web console shell to log in as that user.
Copy [enable-syncoid-on-truenas.sh](https://github.com/furicle/Syncoid-Scale/blob/main/enable-syncoid-on-truenas.sh) to your home directory.

Run ``sudo bash enable-syncoid-on-truenas.sh``

The script will download the latest source code from the sanoid github site, unzip the tarball, and copy the following files into place.

* [findoid](https://github.com/jimsalterjrs/sanoid/blob/master/findoid)
* [sanoid](https://github.com/jimsalterjrs/sanoid/blob/master/sanoid)
* [sleepymutex](https://github.com/jimsalterjrs/sanoid/blob/master/sleepymutex)
* [syncoid](https://github.com/jimsalterjrs/sanoid/blob/master/syncoid)
* [sanoid.conf](https://github.com/jimsalterjrs/sanoid/blob/master/sanoid.conf)
* [sanoid.defaults.conf](https://github.com/jimsalterjrs/sanoid/blob/master/sanoid.defaults.conf)
* [sanoid-prune.service](https://github.com/jimsalterjrs/sanoid/blob/master/packages/debian/sanoid-prune.service)
* [sanoid.service](https://github.com/jimsalterjrs/sanoid/blob/master/packages/debian/sanoid.service)
* [sanoid.timer](https://github.com/jimsalterjrs/sanoid/blob/master/packages/debian/sanoid.timer)

Remember to edit the sanoid.conf file afterwards, to match _your_ requirements.

The script should run to the end without error and report `completed successfully`
Warnings from apt are normal, but not errors.

If the script exits before the end, please review the output and/or the log file at `/var/log/setup-script.log` carefully.

By default, the script puts ``/usr`` back as a read-only folder, but that does not happen if the run is interrupted.  The next system restart will restore the read-only state.

After every TrueNAS update, check if sanoid exists and is executable, and re-run this script if it's not present.

## Command Line Options

```
Usage: enable-syncoid-on-truenas.sh [OPTIONS]

Options:
  -i DIR   Path to a folder containing sanoid source files
  -f       Force mode; skip the check it's running on TrueNAS
  -u       Upgrade mode; skip the installed-scripts check
  -h       Show this help and exit
```

If you want to avoid downloading sanoid et al. from github, place the unzipped source into the same folder as the enable script, and run the script with ``-i folder_with_code``.  Note if it doesn't find the folder as named, it will download anyway.

If there is a sanoid update in between TrueNAS updates, use ``-u`` upgrade mode to skip checking if sanoid is installed.

## More Info

For more information, and discussions of ZFS or Sanoid, I recommend the [Practical ZFS](https://discourse.practicalzfs.com) discussion site.

## Future Changes etc...

Feedback, suggestions and patches are welcome, although speedy responses are not guaranteed.
:-)

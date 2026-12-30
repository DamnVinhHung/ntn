---
title: Breaking OrangeFox
---

OrangeFox Recovery had a password protection feature, seperate from the password used for userdata encryption.
It is claimed that no one can remove that password except OrangeFox devs

> I set up an OrangeFox password/PIN, but now I have forgotten it
>
> That's tough.
> The moral of story is - do not EVER forget your password/pin. We will certainly not assist you in trying to recover the situation - unless you can prove beyond a shadow of doubt that the device is actually yours. Note - you have to prove your ownership. Just asserting that it is yours does not constitute any proof at all.
> Why? Because if we were simply to assist everyone who comes to our forums saying that they forgot their password/pin, then the OrangeFox security feature is essentially useless.
> If your device is not maintained, then you are entirely on your own. Do not come to our groups for assistance - that will simply attract a warning or a ban.

## Then simply *stop using OrangeFox*

If OrangeFox was on the device, it is very likely that the bootloader is already unlocked.

Reboot to bootloader/fastboot/download mode and flash another one, preferably the stock recovery shipped with your ROM.

## You can also clear the password

1. Get root access in the current ROM
2. Open terminal/adb shell
3. Open `su` shell
4. Now find your persist partition
    ```sh
    mount | grep "persist"
    # /dev/block/xxxxxx on /mnt/vendor/persist type ext4
    ```
5. Assuming `/mnt/vendor/persist` is your mount point, make sure it's RW-able
    ```sh
    mount -o rw,remount /mnt/vendor/persist
    ```
6. Delete these files:
    ```sh
    rm /sdcard/Fox/.foxs
    rm /data/recovery/Fox/.foxs
    # Remember to change the path to your persist mount point
    rm /mnt/vendor/persist/.foxs
    rm /mnt/vendor/persist/.fsec
    ```
7. Done

## Explanation

https://gitlab.com/OrangeFox/bootable/Recovery/-/blob/f90ffc27bbff67e4e9642bad16c74d9fba26aa0f/data.cpp#L292-316
- First things first you need a running linux system
- Download the latest image from official sources: https://hydra.nixos.org/job/nixos/unstable/nixos.sd_image.aarch64-linux
- Decompress if compressed
- unzstd nixos-image-sd-card-changethistotheactualversion.img.zst
- Plug in the micro sd card
- dd if=nixos-image-sd-card-changethistotheactualversion.img of=/dev/mmcblk bs=4M status=progress conv=fsync

### You cannot use chroot if you are uxing a x86_64 system, but if you already in a aarch64 system you can
- mount /dev/mmcblk2 /mnt
- chroot /mnt

### But if you are in a x86_64 system and want to add some files before booting up
- mount /dev/mmcblk1 /mnt
- cd /mnt
- dowhateveryouwant

- I really really want to add my configuration before booting what i need to do?
- sudo mkdir -p /mnt/etc/nixos
- sudo cp /myconfigs/* /mnt/etc/nixos

# Overclock
mount /dev/mmcblk0p1 /mnt
vim /mnt/config.txt
```
[pi4]
...
...
# Overclock from 1.5 Ghz to 2.147 Ghz
arm_freq=2147
# Increase voltage
over_voltage=6
```
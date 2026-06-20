- First things first you need a running linux system
- Download the latest image from official sources: https://hydra.nixos.org/job/nixos/unstable/nixos.sd_image.aarch64-linux
- Plug in the micro sd card
- dd if=nixos-image-sd-card-changethistotheactualversion.img \
   of=/dev/mmcblk1 \
   bs=4M status=progress conv=fsync
- 
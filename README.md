<p align="center">
  <img src="res/ringworm_logo.png" alt="Ringworm logo" width="480">
</p>

# Ringworm

**An Xbox 360 boot chain from HFS+ to the hypervisor.**

Ringworm starts from a raw USB image on 17559. An HFS+ root-thread name overwrite starts kernel ROP; the IPTV RSA overflow then supplies a hypervisor return address. A short stage loads FreeMyXe, hands control back to XAM, and lets the signed dashboard boot. The NAND and `extended.bin` stay untouched. No CPU key or HDD payload is required.

![The HFS+ stack overwrite leads to kernel ROP; the IPTV stack overwrite leads to hypervisor code, which returns the console to dashboard boot.](docs/chain.svg)

The 303-character copy reaches the kernel return address and stops four bytes before the caller frame XAM needs to finish booting.

The source and build inputs are private while hardware testing continues.

## Use

Download [`Ringworm-v0.1.img`](https://github.com/Pheeeeenom/Ringworm/releases/download/v0.1/Ringworm-v0.1.img) and write it as a **raw disk image** to a USB drive. Writing the image erases the drive; copying the `.img` file onto a formatted drive will not work. Insert the written USB drive before powering on an Xbox 360 running dashboard 17559. The console's NAND does not need to be changed.

- **Windows:** Use [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). Select the image and the USB drive, then choose **Write**.
- **macOS:** Use [balenaEtcher](https://etcher.balena.io/). Choose **Flash from file**, select the USB drive, then flash.
- **Linux:** Use [`dd`](https://man7.org/linux/man-pages/man1/dd.1.html). Identify and unmount the USB drive's partitions, then write to the whole device (replace `/dev/sdX` with the correct device):

  ```sh
  sudo dd if=Ringworm-v0.1.img of=/dev/sdX bs=4M status=progress conv=fsync
  ```

The image's SHA-256 is `34cd561e36e0e3da98d3cfc559ea467dd034e570ebca94b5078a0507e7690c4d`.

## Credits

Máté and I independently found the HFS+ bug. Máté Kukri and Lander Brandt independently found the [IPTV flaw](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md). [Xbox360FullChain](https://github.com/kmx360/Xbox360FullChain) documents Máté’s USB-to-hypervisor path; Ringworm keeps XAM running to reach the dashboard. The runtime patches come from [FreeMyXe](https://github.com/FreeMyXe/FreeMyXe).

<p align="center">
  <img src="res/ringworm_logo.png" alt="Ringworm logo" width="480">
</p>

# Ringworm

**An Xbox 360 boot chain from HFS+ to the hypervisor.**

Ringworm starts from a raw USB image on 17559. An HFS+ root-thread name overwrite starts kernel ROP; the IPTV RSA overflow then supplies a hypervisor return address. A short stage loads FreeMyXe, hands control back to XAM, and lets the signed dashboard boot. The NAND and `extended.bin` stay untouched. No CPU key or HDD payload is required.

![The HFS+ stack overwrite leads to kernel ROP; the IPTV stack overwrite leads to hypervisor code, which returns the console to dashboard boot.](docs/chain.svg)

The 303-character copy reaches the kernel return address and stops four bytes before the caller frame XAM needs to finish booting.

The source and build inputs are private while hardware testing continues.

## Credits

Máté and I independently found the HFS+ bug. Máté Kukri and Lander Brandt independently found the [IPTV flaw](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md). [Xbox360FullChain](https://github.com/kmx360/Xbox360FullChain) documents Máté’s USB-to-hypervisor path; Ringworm keeps XAM running to reach the dashboard. The runtime patches come from [FreeMyXe](https://github.com/FreeMyXe/FreeMyXe).

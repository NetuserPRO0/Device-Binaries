## Firmware Info

- Device: OnePlus 7(T) (Pro)
- Region: Global
- Version: `OxygenOS 11.0.9.1` / `BOOT.XF.3.0-00479-SM8150LZB-1`

## Patches/Fixes

### ButtonsDxe:

- Reason: Helps navigating Menus (e.g. UEFI Menu).
- Patch: Key code was patched for the power button to be mapped as ENTER instead of SUSPEND.
- Patch Creator: [Gustave Monce](https://github.com/gus33000)

### DALSYSDxe:

- Reason: To avoid Mismatched Cached Copies.
- Patch: Enabled Cache Coherence for UFS.
- Patch Creator: [Gustave Monce](https://github.com/gus33000)

### DisplayDxe:

- Reason: To get more Control over the Display in UEFI.
- Patch Nr. 1: DisplayDxe setup routine was patched to call MDP Init without initing MMU
- Patch Nr. 2: DisplayDxe panel detection routine was patched to keep the DSI host active
- Patch Nr. 3: DisplayDxe panel detection routine was patched to not reset the panel
- Patch Nr. 4: Qcom's DSI Panel Init Function has been Modded.
- Patch Creator: [Rostislav Lastochkin](https://github.com/remtrik) && [NetuserPRO](https://github.com/NetuserPRO)

### PmicDxe:

- Reason: To disable vibration during UEFI load && Fix loading UEFI with OOS12 FW.
- Patch Nr. 1: Skipped haptic init routine.
- Patch Nr. 2: The PMIC Peripheral Disable Call has been Removed.
- Patch Creator: [NetuserPRO](https://github.com/NetuserPRO) && [Sunflower2333](https://github.com/sunflower2333)

### UsbConfigDxe:

- Reason: To Make USB Usable in the OS.
- Patch: Removed USB Deinit from Exit Boot Services.
- Patch Creator: [Gustave Monce](https://github.com/gus33000)

### UsbMsdDxe:

- Reason: To Make Device Non-Removeable in Mass Storage.
- Patch: Changed Removable State to Non-Removable.
- Patch Creator: [N1kroks](https://github.com/N1kroks)
<h2 align="center">
  <a href=#><img src="https://raw.githubusercontent.com/armbian/.github/master/profile/logosmall.png" alt="Armbian logo"></a>
  <br><br>
</h2>

# qcombin

## Purpose of This Repository

A collection of Qualcomm EDL (Emergency Download Mode) Firehose loaders, firmware blobs, and provisioning descriptors used as support files by the Armbian build system. These assets can also be used by developers and enthusiasts to provision, flash, unbrick, and recover Qualcomm-based devices.

## ⚠️ Disclaimer

**Use at your own risk.** Flashing incorrect loaders or firmware can permanently hard-brick your device. Ensure you are using the correct files for your specific device model and SoC before proceeding. The maintainers of this repository are not responsible for any damage caused to your devices.

## 📂 Repository Structure

The repository is organized by Qualcomm SoC family. Each top-level directory contains a shared Firehose programmer (`prog_firehose_ddr.elf`) and, where applicable, board-specific subdirectories with flashing/provisioning assets.

| Directory  | SoC family | Supported SoCs | Example board |
|------------|------------|----------------|---------------|
| `Agatti/`  | Agatti  | QCM2290, QCS2290, QRB2210 | Arduino Uno Q |
| `Kodiak/`  | Kodiak  | SC7280, SM7325, QCM5430, QCM6490, QCS5430, QCS6490 | Radxa Dragon Q6A |
| `Lemans/`  | Lemans  | SA8775P, QCS9100, QCS9075 | Radxa AirBox Q900 |
| `Makena/`  | Makena  | SC8280XP, SC8280XP-AB, SA8540P, SA8295P | Radxa Dragon Q8B |

Each family directory contains its own `README.md` with more detail on the supported SoCs and layout. Board-specific subdirectories (for example `Agatti/arduino-uno-q/`, `Kodiak/radxa-dragon-q6a/`, `Makena/radxa-dragon-q8b/`) hold the per-device firmware images, GPT tables, `rawprogram*.xml` flash descriptors, and — for UFS-based boards — a `provision_ufs31_lun0_only.xml` used for one-time UFS provisioning before first flash.

## Typical Usage

- **Firehose loader** — `prog_firehose_ddr.elf` at the root of each SoC family directory is the programmer uploaded to a device in EDL mode before any flashing or provisioning operation.
- **UFS provisioning** — For brand-new, unprovisioned UFS modules, apply the `provision_ufs31_lun0_only.xml` for the target board (single LUN 0 filling the module), e.g.:

  ```sh
  edl-ng --memory ufs provision <path/to/provision_ufs31_lun0_only.xml>
  ```

- **Board flashing** — Board subdirectories bundle the firmware images (`xbl.elf`, `abl.elf`, `tz.mbn`, `hyp.mbn`, `rpm.mbn`, `devcfg.mbn`, …), GPT tables, and `rawprogram*.xml` / `patch*.xml` descriptors consumed by EDL flashing tools.

Refer to each family's `README.md` for the specific SoCs and boards covered.

## Continuous Integration

The status of automated jobs for this repository is available on the Armbian CI dashboard:

<https://actions.armbian.com/?repo=qcombin>

## 🤝 Contributing

Contributions are welcome. If you have EDL loaders or firmware for additional Qualcomm SoCs or boards that fit the scope of this repository, please open a Pull Request. Place files in the correct SoC family directory (creating a new board subdirectory if needed) and use clear, consistent naming.

## Sources & References

The SoC family groupings and code names used here follow the [Qualcomm mainline status](https://linux-msm.github.io/mainline-status/) project ([linux-msm/mainline-status](https://github.com/linux-msm/mainline-status)):

- [Agatti](https://linux-msm.github.io/mainline-status/soc/agatti)
- [Kodiak](https://linux-msm.github.io/mainline-status/soc/kodiak)
- [Lemans](https://linux-msm.github.io/mainline-status/soc/lemans)
- [SC8280XP (Makena)](https://linux-msm.github.io/mainline-status/soc/sc8280xp)

For more about Armbian, see [armbian.com](https://www.armbian.com/) and the documentation at [docs.armbian.com](https://docs.armbian.com/).

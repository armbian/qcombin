# Lemans

This directory covers the **Lemans** family of Qualcomm SoCs.

## Supported SoCs

- **SA8775P**
- **QCS9100**
- **QCS9075**

## Used in

- Radxa AirBox Q900

## Layout

- `prog_firehose_ddr.elf` — Firehose programmer, shared across the Lemans family.
- `<board>/` — board-specific flash assets.
  - `radxa-airbox-q900/` — boot firmware for UFS LUNs 1 to 4, with the programmer of the same release. The Armbian image build adds LUN 0.
  - `radxa-airbox-q900/provision.xml` — UFS layout for a blank module. It erases the module.
  - `radxa-airbox-q900/sail_nor/` — SAIL firmware for the SPI NOR. Flash it on its own: `qdl --storage spinor ../prog_firehose_ddr.elf rawprogram0.xml patch0.xml`.

The files in `radxa-airbox-q900/` come from Radxa's [`noble_gnome_r2` image](https://dl.radxa.com/fogwise/airbox-q900/images/radxa-airbox-q900_noble_gnome_r2_4096.tar.gz) and [`qcs9075-provision`](https://dl.radxa.com/fogwise/airbox-q900/images/qcs9075-provision.tar.gz) kit. Armbian redistributes them with Radxa's permission.

*Source: [Lemans](https://linux-msm.github.io/mainline-status/soc/lemans) — [Qualcomm mainline status](https://linux-msm.github.io/mainline-status/) ([linux-msm/mainline-status](https://github.com/linux-msm/mainline-status)).*

# Makena

This directory covers the **Makena** family of Qualcomm SoCs.

## Supported SoCs

- **SC8280XP**
- **SC8280XP-AB**
- **SA8540P**
- **SA8295P**

*(Also known as Snapdragon 8cx Gen 3)*

## Used in

- Radxa Dragon Q8B

## Layout

- `prog_firehose_ddr.elf` — Firehose programmer, shared across the Makena family.
- `<board>/` — board-specific flash assets.
  - `radxa-dragon-q8b/provision_ufs31_lun0_only.xml` — one-time UFS provisioning (single LUN 0 filling the module). Required before flashing a brand-new, unprovisioned UFS module; apply with `edl-ng --memory ufs provision <xml>`.

*Source: [SC8280XP](https://linux-msm.github.io/mainline-status/soc/sc8280xp) — [Qualcomm mainline status](https://linux-msm.github.io/mainline-status/) ([linux-msm/mainline-status](https://github.com/linux-msm/mainline-status)).*

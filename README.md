<div align="center">

# `limonabisi` 🍋

**UEFI Firmware · Bootloaders · Mainline Linux · ARM64 Hardware Porting**

<p>
  <img src="https://img.shields.io/badge/C-181B24?style=flat-square&logo=c&logoColor=A8B9CC" alt="C" />
  <img src="https://img.shields.io/badge/ARM64_Assembly-181B24?style=flat-square&logo=arm&logoColor=0091BD" alt="ARM64 Assembly" />
  <img src="https://img.shields.io/badge/Linux_Kernel-181B24?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux Kernel" />
  <img src="https://img.shields.io/badge/UEFI-TianoCore_EDK2_%2F_Mu-EA7A1E?style=flat-square&labelColor=181B24" alt="TianoCore EDK2 / Project Mu" />
  <img src="https://img.shields.io/badge/Bootloader-U--Boot-3AA867?style=flat-square&labelColor=181B24" alt="U-Boot" />
  <img src="https://img.shields.io/badge/Shell-181B24?style=flat-square&logo=gnubash&logoColor=FFFFFF" alt="Shell" />
  <img src="https://img.shields.io/badge/Python-181B24?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
</p>

</div>

```text
limonabisi@arm64
────────────────────────────────────────────────────────────────────
Location : İstanbul, Turkey
Focus    : Bare-metal bring-up, UEFI (EDK2 / Project Mu), U-Boot,
           mainline Linux drivers, Device Tree & ACPI for ARM64
Targets  : Samsung Galaxy Tab A7 10.4 (SM-T500 / SM6115 / gta4l)
           Orange Pi Zero 2W (Allwinner H618)
OS Stack : postmarketOS · Arch Linux ARM · Mainline Linux 7.2 · WoA
```

---

### Projects

#### Samsung Galaxy Tab A7 10.4 2020 (`gta4l` · Snapdragon 662 / `SM6115`)

Full open-source bring-up stack — from bootloader and UEFI firmware to mainline Linux 7.2 and ready-to-flash distributions:

| Repository | Layer | Highlights |
|---|---|---|
| [**pmaports-gta4l**](https://github.com/limonabisi/pmaports-gta4l) | Distro · postmarketOS | KDE Plasma (Wayland), auto-detection across **15 display panel variants** (`NT36523` / `FT8201` / `HX83102E`), Adreno 610 (`freedreno` / `Turnip` Vulkan), Venus H.264/HEVC decode, ADSP sensors (`hexagonrpcd` + `libssc`), ready Odin image |
| [**archlinux-on-gta4l**](https://github.com/limonabisi/archlinux-on-gta4l) | Distro · Arch ARM | Arch Linux ARM + KDE Plasma & SDDM, custom dark-theme first-boot setup wizard (`gta4l-setup`), musl-wrapped Qualcomm daemons alongside glibc, build & diagnostic tooling |
| [**linux-gta4l**](https://github.com/limonabisi/linux-gta4l) | Kernel · Linux 7.2 | Mainline kernel (`gta4l-7.2-clean`) with custom SM6115 driver & DTS patches: `panel-samsung-gta4l`, FocalTech `FT8201AB` SPI touch, Venus `vcodec0` GDSC, `qcom_qg` coulomb counter, `smp2p` SSR, MBHC audio |
| [**u-boot-gta4l**](https://github.com/limonabisi/u-boot-gta4l) | Bootloader · U-Boot | Chainloaded from Samsung ABL: volume-key boot menu (`Boot Linux`, `fastboot`, `recovery`), offline charging screen with 4-bar battery & percentage, ABL cmdline pass-through, FIT/Odin packaging |
| [**mu-gta4l**](https://github.com/limonabisi/mu-gta4l) | Firmware · Project Mu | Mu-Silicium UEFI port with ACPI tables (**WinPE booting on 8 cores**), `DtPlatformDxe` EFI device tree for Linux, USB OTG host, built-in UEFI Shell |

#### Orange Pi Zero 2W (`opizero2w` · Allwinner `H618`)

| Repository | Layer | Highlights |
|---|---|---|
| [**opi-zero2w-uefi**](https://github.com/limonabisi/opi-zero2w-uefi) | Firmware · TianoCore EDK2 | Full EDK2 UEFI firmware (`v0.13.0-h618`) replacing U-Boot proper: graphical **F2 Setup** & **ESC Boot Menu**, 1080p HDMI GOP, USB EHCI/OHCI, persistent microSD UEFI variables, **Secure Boot** (Microsoft KEK/db), EL2 virtualization, ACPI/SMBIOS tables & **Windows 10 ARM64** boot |

---

### Boot & Bring-Up Stack

```text
  [ BROM / Samsung ABL ]
           │
           ├──▶ U-Boot (gta4l) ───────▶ Mainline Linux 7.2 ──▶ postmarketOS / Arch Linux ARM
           │
           └──▶ TianoCore EDK2 / Mu ──▶ ACPI / Device Tree ──▶ Windows on ARM / Linux (EL2)
```

---

<div align="center">
  <sub>Hardware bring-up, firmware hacking & turning ARM devices into proper open computers.</sub>
</div>

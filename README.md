
# Allwinner H313 (TX98 & X96Q) — Armbian & Device Tree Notes

Technical notes, decompiled Device Tree Source (`.dts` / `.dtb`) references, and lightweight Linux system tuning for TV boxes powered by **Allwinner H313 (`sun50iw9p1` / `allwinner,h616`)** with **1GB RAM**, built for embedded Linux CLI practice, basic coding, and technical demos.

> **Hardware Positioning:** With 1GB of RAM, these devices are positioned as **lightweight embedded Linux / CLI / basic coding & local presentation stations** with memory optimization (ZRAM, and lightweight single-tab browsing with Firefox ESR when needed), rather than heavy desktop multitasking.

---

## 1. Device Roles & Hardware Context

* **New TX98 Revision:** Newer TX98 hardware variant — no custom/patched Device Tree file available yet; hardware specifics and pin/regulator mappings still need verification and testing.
* **X96Q (`simu` / Simulation & Test Node):** Used as a simulation/test platform (`simu`) to validate boot behavior, Device Tree changes, and lightweight runtime tuning.
* **SoC & Architecture:** Allwinner H313 (`model = "sun50iw9"`, `compatible = "allwinner,h616", "arm,sun50iw9p1"`), Quad-core `ARM Cortex-A53`
* **Memory:** 1GB RAM (`memory@40000000`, size `0x40000000`)
* **PMIC:** X-Powers `AXP1530` (on `twi5` @ `0x07081400`, address `0x36`)
* **Storage & SDIO:**
  * `sdc0` (`sdmmc@04020000`): MicroSD slot (`PF0`–`PF5`, Card Detect `cd-gpios` mapped to `PF6`)
  * `sdc1` (`sdmmc@04021000`): SDIO bus (`PG0`–`PG5`, `status = "okay"`) for wireless module
  * `sdc2` (`sdmmc@04022000`): 8-bit eMMC (`PC0`–`PC16`)
* **Networking & Wireless:**
  * Ethernet `gmac1` (`eth@05030000`, `rmii` mode, `status = "okay"`)
  * `wlan` / `bt` / `btlpm` using `wlan_busnum = <0x01>` (`sdc1`), with control pins on port `PG`: `wlan_regon` (`PG18`), `wlan_hostwake` (`PG15`), `bt_rst_n` (`PG19`), `bt_wake` (`PG17`), `bt_hostwake` (`PG16`), plus a `sprd-marlin3` node present in the reference DTS
* **Display & Audio:** HDMI output via `hdmi@06000000` (`status = "okay"`), audio via `sndhdmi` and internal `sndcodec`
* **Status LEDs, Keys & Debug UART:** Status LEDs on `PH6` / `PH7`, recovery key on `PH9`, default debug UART on `ttyS0` (`115200`)

---

## 2. Suggested Repository Layout

```text
.
├── README.md
├── dts/
│   ├── sun50iw9-h313-reference.dts  # Reference decompiled DTS
│   └── sun50iw9-h313-patched.dts    # Patched DTS once verified on target hardware
└── dtb/
    └── sun50iw9-h313-patched.dtb    # Compiled DTB built from the patched DTS
```

---

## 3. Decompiling, Editing & Compiling Device Tree

### Decompile `.dtb` to `.dts`
```bash
dtc -I dtb -O dts -o dts/sun50iw9-h313-reference.dts stock.dtb
```

### Compile `.dts` back to `.dtb`
```bash
dtc -I dts -O dtb -o dtb/sun50iw9-h313-patched.dtb dts/sun50iw9-h313-patched.dts
```

> **Notes:** Vendor/Android decompiled DTS files often contain legacy `phandle` values or vendor-specific properties. When targeting mainline or Armbian kernels, double-check `mmc0` (`sdc0`), `mmc1` (`sdc1` / SDIO Wi-Fi), `AXP1530` regulators, and `chosen/bootargs` to avoid clock or GPIO conflicts.

---

## 4. Runtime Optimization on 1GB RAM

* **Favor CLI & Lightweight Environments:** Avoid heavy background services or bloated desktop environments; prioritize terminal workflows, file operations, and lightweight coding/execution.
* **Memory Compression with ZRAM:** Enable ZRAM directly in RAM to stretch available memory when running heavier apps like **Firefox ESR**.
* **Reliable Network Fallback During Demos:** If onboard Wi-Fi lacks complete driver/firmware support on the active kernel, use wired Ethernet or **USB Tethering** from a phone for steady connectivity.

---

## 5. Project Status

* [x] Extracted baseline hardware layout from reference DTS.
* [ ] Add/verify support for the newer TX98 revision (no custom file yet).
* [ ] Use X96Q (`simu`) for boot, `sdc0` / `sdc1` (`mmc0` / SDIO Wi-Fi), and Armbian stability testing.

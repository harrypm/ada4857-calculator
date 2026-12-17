# ADA4857 amp calculator

**Open it: https://harrypm.github.io/ada4857-calculator/**

A calculator for setting up Rene Wolf's [vhs-rf-amp-ada4857](https://gitlab.com/wolfre/vhs-rf-amp-ada4857) dual channel RF amplifier, the "ADA amp" used for VHS-Decode and HiFi-Decode RF capture.

You measure the peak-to-peak voltage (Vpp) at each RF tap while playing your weakest and hottest tapes, and the resistance where the signal just starts to drop (the knee). The calculator then gives you:

- R11/R12 and R21/R22 (input termination)
- R13/R23 with R14/R24 (gain), plus one resistor step either side
- the level that will reach your capture device (CX Card, MISRC, HSDAOH, Domesday Duplicator or custom), and how much headroom is left for tapes hotter than the ones you measured
- a one-line order code, a Markdown table for the wiki or your notes, and CSV rows for a spreadsheet
- a selection matrix: hottest-tape level → R13/R23 for a CX Card, MISRC or HSDAOH

To buy a board, use the page's Order an Amplifier section: the [Ko-fi store](https://ko-fi.com/s/757bc4adbd) for one or a few, or [PCBWay](https://www.pcbway.com/project/shareproject/ADA4857_Amplifyer_08b179d9.html) for 5–10.

The setup process (finding power, the pot method for the knee, measuring Vpp on a scope) is in the VHS-Decode wiki's [Amplifier Setup Guide](https://github.com/oyvindln/vhs-decode/wiki/Amplifier-Setup-Guide).

## How the numbers are worked out

These all come from the amplifier's own README, schematic and BOM (rev A):

| Part | What it does | Calculator rule |
|---|---|---|
| R11 + R12 | 1:1 divider biasing the op-amp input to the 5 V mid-rail (10 V LDO) | fit `20 × knee` in both; the tap sees `R/2` |
| R14 / R13 | non-inverting gain, R13 to ground through C12 (47 µF) | `G = 1 + R14 / R13`; R13 left off = unity |
| R15 + device input | 75 Ω series (50 Ω optional) into the device | level at device = `Vpp × G × R_load / (R15 + R_load)` |
| op-amp output | ADA4857 on 10 V | must stay under 6 Vpp (datasheet Fig. 33) |

The gain picked is the largest one your resistor series (E12, E24 or E96) can make without going past the design gain. The design gain puts the hottest tape (Headroom mode) or the middle of your tape range (Balanced mode) on the target level. It is always capped so the hottest tape stays under the do-not-exceed level and the op-amp stays under 6 Vpp.

Device presets: CX Card 1.5 Vpp target ([wolfre's CX25800 measurements](https://gitlab.com/wolfre/cx25800-11z-cxadc-rework-measurements)) with 1.8 Vpp upper level (wiki); MISRC 1.2–1.6 Vpp (1.2 Vpp target, 1.6 Vpp limit) on the 2 Vpp range; HSDAOH (Tang Nano 20K or RP2350 with AD9226 boards) the same 1.2–1.6 Vpp, with no full-scale figure since the AD9226 boards don't document theirs; Domesday Duplicator like the CX Card but 50 Ω. Every value can be edited.

Bandwidth figures are interpolated from the upstream gain table and cover the amp IC only.

## Running it

It's one HTML file with no build step and no dependencies. Pick a light, dark or automatic theme at the top of the page. Open `index.html` in any browser, online or offline (offline, it falls back to a system font). Your inputs are kept in the browser's local storage.

Every deck is different, even two of the same model. Confirm the final values on a scope and with a test decode.

## Licence

GPL-3.0, see [LICENSE](LICENSE). The amplifier design is Rene Wolf's; this repo only contains the calculator.

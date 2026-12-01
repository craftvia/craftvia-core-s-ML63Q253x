# CraftVia Core-S ML63Q253x

[日本語](README.ja.md) · [CraftVia common documentation](https://github.com/craftvia/craftvia-docs)

![CraftVia Core-S ML63Q253x v1 Rev0 3D CAD rendering](docs/images/3D_PCB1_2026-12-01.webp)

*Rev0 CAD views · [Front](docs/images/2D_PCB1_front_2026-12-01.webp) · [Back](docs/images/2D_PCB1_back_2026-12-01.webp)*

CraftVia Core-S ML63Q253x is a 25.4 mm square Core-S v1 microcontroller board. The Rev0 standard configuration uses a ROHM ML63Q2537-NNNTB in TQFP48, a regulated 3.3 V input, a 40 MHz HXT crystal, and a 32.768 kHz XT crystal.

The ML63Q2537 is a ROHM Solist-AI™ microcontroller. Its built-in AxlCORE-ODL AI accelerator supports on-device learning and inference. [ROHM product information](https://www.rohm.com/products/micon/solist-ai/ml63q2500-group/ml63q2537-nnntb_tray_-product)

Rev0 was frozen for prototype fabrication on 2026-11-30 JST. Prototype PCBs have been ordered. Hardware verification is pending. The standard configuration is `external_hxt_xt`. The ML63Q2534 and internal-clock options are candidates.

## Specification

The [root Core definition YAML](core-s-ml63q253x-v1-rev0.yaml) is the authoritative external specification. It defines contact assignments, supply limits, clock configurations, auxiliary GPIO, and development access. The frozen CAD and manufacturing files govern fabrication and assembly.

N1–N3 provide reset and SWD access. Leave N4 (BRMPN) undriven during normal use. N7/N8 carry CAN controller logic and require an external transceiver for bus connection. Keep any host USB path to those contacts isolated.

## Rev0 manufacturing files

- [Editable EasyEDA project](source/CraftVia-Core-S-ML63Q253x-v1-Rev0/) and [project archive](source/CraftVia-Core-S-ML63Q253x-v1-Rev0.epro2)
- [Gerber ZIP](fabrication/Gerber.zip) for the 25.4 mm square, four-layer PCB with nominal 1.60 mm thickness
- [SMT BOM](assembly/BOM.csv), [placement data](assembly/CPL.csv), and [assembly drawing](assembly/Assembly.pdf) for the standard build
- [Schematic](docs/Schematic.pdf), [PCB layer drawings](assembly/PCB-Layers.pdf), and [SHA-256 checksums](SHA256SUMS.txt)

The BOM and placement data cover 19 top-side SMT components. Fit J1–J7 by hand. C10 and J8 are DNP, and TP1–TP5 are bare test contacts. Confirm the supplier's fabrication and assembly previews before ordering.

## License

Hardware design files follow [CERN-OHL-P-2.0](LICENSE). See the [CraftVia licensing guide](LICENSES/README.md) for documentation licenses and the [trademark policy](LICENSES/TRADEMARK_POLICY.md) for use of the CraftVia name and marks.

Solist-AI™ is a trademark or registered trademark of ROHM Co., Ltd.

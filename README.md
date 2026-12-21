# ISA / PCI / PCIe Bus Analyzer

Passive ISA and PCI Probe Cards. (PCIe TBD)

For use with Custom TLA Support Packages and DartFrogTek MICTOR38 adapters.

* https://github.com/DartFrogTek/TLA700-CustomSupportPackages
* https://github.com/DartFrogTek/Mictor38Pin_2_Breadboard
* Protocol decoder repository: https://github.com/DartFrogTek/TLA-700-ISA-PCI-Protocols (link currently unavailable; use the custom support package repository for TLA setup files).

## ISA16
Requires Three MICTOR38
![ISA16 Probe Card](ISA16_FrontBack.png)

## PCI32
Requires Two MICTOR38
![PCI32 Probe Card](PCI32_FrontBack.png)

## TLA acquisition channel compatibility

The remapped ISA16 and PCI32 acquisition maps are not compatible with the old sequential-channel TLA setup files. Use the BusAnalyzer-remapped ISA and PCI packages from [TLA700-CustomSupportPackages](https://github.com/DartFrogTek/TLA700-CustomSupportPackages) after rebuilding the accompanying decoder DLLs. The board CSV files are the authoritative physical pinouts.

For a TLA 136-channel module with standard AMP-numbered P6434 probes:

| Board | P0 | P1 | P2 |
|---|---|---|---|
| ISA16 | A | C | D |
| PCI32 | A | C | — |

Both bus clocks are on P0/M5 (CLK:0 / CK0). Do not swap the probe cables. ISA IRQ2 and IRQ9 are the same physical ISA B4 signal; the map uses IRQ9. The 68-channel ISA_Minimal package is a separate flying-lead setup and cannot observe the entire remapped ISA board at once.

The updated support package is a statically checked candidate, not a hardware-tested release. Verify probe orientation, thresholds, clock sampling, and a known transaction before relying on decoding.


[[FirmwareImageFormats]]

[[TLA]] - Acronyms and buzzwords

# MRE

At some point, Mediatek allowed to implement "standalone" applications for their MAUI/Nucleus OS. This stuff was called "MRE" (apparently, "MAUI Runtime Environment"). It was hosted (SDKs and stuff) on http://mre.mediatek.com , but since then, was gone.

MRE uses .vxp extension for applications. The actual file format varies. For example, for RePhone, it's pure ELF pure. But there're other .vxp's seen which have different, proprietary format (e.g. initial signature 0x78 0xda).

Also, there may be ".vsm" for dynamically loadable library ("shared modules").

MRE files are usually put in /MRE directory on the phone storage/memory card.

MRE APIs have "vm_" prefix.

MRE apps are loaded and executed from RAM (not XIP ROM).

Note that other Chinese phone chipset vendors had similar "platforms", among them: MRP, WRE (Spreadtrum).
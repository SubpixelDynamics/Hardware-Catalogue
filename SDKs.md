[Hardware catalogue](README.md) · [Graphics cards](Cards.md)

# Graphics SDKs and hardware documentation

The tables pair SDK releases with their target processors. **Recovered** identifies surviving development files, **Partial** an incomplete kit or earlier release, **Reference** hardware documentation or driver source, and **Wanted** a missing release. A listed target does not guarantee compatibility with every driver.

[Vendor APIs](#vendor-apis) · [Hardware references](#hardware-references) · [Cross-vendor tools](#cross-vendor-tools) · [Engines](#engines) · [Release notes](#release-notes)

## Vendor APIs

| Vendor | SDK / API | Target GPUs | Status |
| --- | --- | --- | --- |
| ATI | ATI 3D CIF 2.28 | 3D Rage, Rage II, Rage II+DVD | Recovered |
| ATI | 3D Rage Pro SDK 4.1 / CIF 2.41 | Rage IIC, Rage Pro, Rage Pro Turbo | Recovered |
| 3dfx | Glide 2.11 | Voodoo Graphics | Recovered |
| 3dfx | Glide 2.40 | Voodoo Graphics, Voodoo Rush | Recovered |
| 3dfx | Glide 2.43 | Voodoo Graphics, Voodoo2 | Recovered |
| 3dfx | Glide 3.00 | Voodoo2, Banshee, Voodoo3 | Recovered |
| 3dfx | Glide 3.10 | Banshee, Voodoo3 | Recovered |
| 3dfx | Glide 3.10a | Voodoo4, Voodoo5 | Recovered |
| 3dfx | Developer CD 1.0 | Voodoo Graphics | Recovered |
| S3 | S3D Toolkit 2.6 | ViRGE, ViRGE/VX, DX, GX, GX2 | Recovered |
| S3 | MeTaL | Savage3D, Savage4, Savage 2000 | Partial |
| S3 | Original Savage SDK 3.0 | Savage3D, Savage4 | Wanted |
| Matrox | MSI 1.06 DOS | Mystique, Mystique 220 | Recovered |
| Matrox | MSI 1.10 Windows | Mystique, Mystique 220 | Recovered |
| Matrox | RenderWare MGA 1.3 | Impression Plus | Recovered |
| Matrox | MGA / MGABIND | Impression, Impression Plus, Millennium | Wanted |
| Rendition | Speedy3D March 1996 | Vérité V1000 | Recovered |
| Rendition | Speedy3D September 1996 | Vérité V1000 | Wanted |
| Rendition | RRedline 1997 | Vérité V1000, V2100, V2200 | Wanted |
| Rendition | RRedline December 1998 | Vérité V1000, V2100, V2200 | Recovered |
| Rendition | OpenSpeedy3D | Software compatibility implementation | Recovered |
| Creative | CGL January 1996 | 3D Blaster VLB, 3D Blaster PCI | Partial |
| Creative | CGL 1.70 | 3D Blaster VLB, 3D Blaster PCI | Wanted |
| PowerVR | PowerSGL 1.15 | PCX1 | Partial |
| PowerVR | PowerSGL 302C1 / 1.21 | PCX1 | Recovered |
| PowerVR | PowerSGL 410C3 / 1.33 | PCX1, PCX2 | Recovered |
| PowerVR | PowerSGL 411C3 / 1.33 | PCX1, PCX2 | Recovered |
| PowerVR | Original Series 1 Developer CD | PCX1, PCX2 | Wanted |
| PowerVR | SGL2 2.1 | PowerVR Series 2, Neon 250 | Partial |
| PowerVR | Original Series 2 SDK | Neon 250 | Wanted |
| NVIDIA | NV1 SDK 1.50 | NV1, SGS-Thomson STG2000 | Recovered |

## Hardware references

| Vendor | SDK / Material | Target GPUs | Status |
| --- | --- | --- | --- |
| Intel | Intel740 Performance SDK 1.5 | i740 | Recovered |
| Intel | Observation Architecture Profiler 1.5 | i740 | Recovered |
| Intel | Software Developer's Manual | i740 | Reference |
| 3Dlabs | GLINT 300SX Core Architecture | GLINT 300SX | Reference |
| 3Dlabs | GLINT 500TX Programmer's Reference | GLINT 500TX | Reference |
| 3Dlabs | PERMEDIA 2 DirectX 7 driver source | PERMEDIA 2 | Reference |
| 3Dlabs | PERMEDIA 2 register definitions | PERMEDIA 2 | Reference |
| 3Dlabs | Original GLINT development SDK | GLINT 300SX, 500TX | Wanted |
| 3Dlabs | Original PERMEDIA development SDK | PERMEDIA, PERMEDIA 2 | Wanted |
| Matrox | NT 3.51 3D DDI driver source | Impression Plus / Athena | Reference |
| Matrox | NT 4.0 OpenGL MCD source | Millennium / Storm | Reference |
| Matrox | MGA Atlas and Athena specifications | Impression family | Reference |
| PowerVR | PMX1 programming and hardware documentation | Neon 250 | Reference |
| Rendition | VLib 0.6 documentation | Vérité V3300, V4400 | Reference |
| Rendition | REND.7z engineering archive | Vérité V1000, V2000 family | Wanted |

## Cross-vendor tools

| SDK | Representative target GPUs | Status |
| --- | --- | --- |
| DirectX 3.0 | Rage II, ViRGE, Mystique, Vérité V1000 | Recovered |
| DirectX 3.0a | First-generation Direct3D accelerators | Recovered |
| DirectX 5.0 | Rage Pro, RIVA 128, Voodoo2, PCX2 | Recovered |
| DirectX 6.1 | RIVA TNT, G200, Savage3D, Banshee | Recovered |
| DirectX 7.0 | GeForce 256, Radeon, G400, Savage 2000 | Recovered |
| Microsoft OpenGL 1.1 | Any compatible OpenGL ICD | Recovered |
| GLU / GLAUX | OpenGL development utilities | Recovered |
| DirectX 7 DDK | Driver development | Recovered |
| Windows 95 DDK | Driver development | Recovered |
| Windows 98 SE DDK | Driver development | Recovered |
| Windows Me DDK | Driver development | Recovered |
| Windows NT 3.51 / 4.0 DDK | Driver development | Recovered |

## Engines

| SDK | Purpose | Status |
| --- | --- | --- |
| Unreal Engine 1 SDKs | Native renderer development, 34 SDK variants | Recovered |
| Argonaut BRender 1.4-labelled SDK | Hardware-specific rendering drivers | Recovered |
| RenderWare MGA 1.3 | Matrox Impression acceleration | Recovered |
| RenderWare 1.4 FCS | DOS rendering, eight Watcom configurations | Recovered |
| RenderWare 2.0 | Later first-generation accelerated games | Wanted |
| RenderWare 2.1 | MMX-era rendering and hardware acceleration | Wanted |
| Quake II renderer interface | Native `ref_*.dll` development | Recovered |
| Quake / GLQuake source | Native ports and MiniGL development | Recovered |

## Release notes

- **ATI 3D CIF** uses separate version numbers for the SDK and the interface. The Rage Pro SDK 4.1 includes revision 2.41 of `ati3dcif.h`.
- **Glide** 2.11 uses `glide.lib`. Later releases use `glide2x.lib` or `glide3x.lib`.
- **Creative CGL** survives in the [Euro Soccer demo sources](https://discmaster.textfiles.com/browse/22638/cd%20joy%2071No13.iso/pc/demos/eurosoc/source/library). The headers date from September 1995 and the Watcom DOS libraries from January 1996. The embedded CGL1.6 path leaves the precise release number uncertain.
- **Matrox MSI** 1.06 targets DOS and 1.10 targets Windows 95. The RenderWare MGA 1.3 files are evaluation components for Impression Plus.
- **PowerSGL** 1.15 survives as a header without a matching library. Both 410C3 and 411C3 contain header revision 1.33.
- **SGL2** 2.1 declares 60 functions. Two Neon 250 driver builds export 59, omitting `sgl2_get_surface_alignment`.
- **S3 MeTaL** headers from Deus Ex 1109f and 1112f match. The 1112f distribution also includes an import library.
- **Speedy3D** from March 1996 combines original headers with a rebuilt DOS library. The December 1998 RRedline kit includes Win32 COFF and OMF libraries.
- **BRender** carries a 1.4 archive label while the header reports `0x010300`.

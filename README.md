# Hardware catalogue

A guide to PC 3D accelerators of the 1990s and early 2000s, the graphics APIs they used and the development kits released for them.

[Graphics cards and 86Box](Cards.md) · [SDKs and hardware documentation](SDKs.md) · [Games by rendering API](https://github.com/SubpixelDynamics/Game-Catalogue/blob/main/Rendering-APIs.md)

The [hardware index](Cards.md) covers 101 boards, processors and chip identifiers. The [release index](SDKs.md) covers 118 SDKs, interfaces, driver sources and references, including 21 wanted distributions. Each hardware association links both ways. **†** indicates indirect evidence and **?** marks a candidate.

## Graphics families

| Vendor | Hardware | Graphics interfaces |
| --- | --- | --- |
| [3dfx](Cards.md#3dfx) | Voodoo Graphics, Rush, Voodoo2, Banshee, Velocity, Voodoo3–5 | Glide 2 and 3 |
| [3Dlabs](Cards.md#3dlabs) | GameGLINT, GLINT, PERMEDIA | Creative CGL, OpenGL, Direct3D |
| [ATI](Cards.md#ati) | 3D Rage, Rage II, Rage Pro, Rage 128, Radeon | ATI 3D CIF, Direct3D, OpenGL |
| [Cirrus Logic](Cards.md#cirrus-logic) | Laguna CL-GD5462 and CL-GD5464 | CGL runtime identifiers |
| [Creative](Cards.md#creative) | 3D Blaster VLB and PCI | CGL on both, Speedy3D and RRedline on PCI |
| [Intel](Cards.md#intel) | Intel740 | Direct3D, OpenGL |
| [Matrox](Cards.md#matrox) | Ultima, Impression, Millennium, Mystique, G-series | MGA, MSI, Direct3D, OpenGL |
| [NVIDIA](Cards.md#nvidia) | NV1, RIVA, GeForce 256 | NVlib, Direct3D, OpenGL |
| [PowerVR](Cards.md#powervr) | PCX1, PCX2, Neon 250, Kyro | PowerSGL, SGL2, Direct3D, OpenGL |
| [Rendition](Cards.md#rendition) | Vérité V1000, V2100, V2200, V3300, V4400 | Speedy3D, RRedline, VLib |
| [S3](Cards.md#s3) | ViRGE, Savage | S3D, MeTaL |

## Identifying a retail card

The original Creative 3D Blasters share a name and a graphics library, but the bus distinguishes two different chip families. Diamond also changed silicon vendors between the Stealth II S220 and Stealth III S540.

| Retail board | Graphics processor | Vendor API |
| --- | --- | --- |
| Creative 3D Blaster VLB | [3Dlabs GameGLINT](Cards.md#3dlabs) | CGL |
| Creative 3D Blaster PCI CT6240 | [Rendition Vérité V1000](Cards.md#rendition) | CGL, Speedy3D, RRedline |
| Diamond Edge 3D | [NVIDIA NV1](Cards.md#nvidia) | NVlib |
| Diamond Stealth II S220 | [Rendition Vérité V2100](Cards.md#rendition) | RRedline |
| Diamond Stealth III S540 | [S3 Savage4](Cards.md#s3) | MeTaL |
| Hercules Thriller 3D | [Rendition Vérité V2200](Cards.md#rendition) | RRedline |
| Matrox m3D | [PowerVR PCX2](Cards.md#powervr) | PowerSGL |
| VideoLogic Apocalypse 3D | [PowerVR PCX1](Cards.md#powervr) | PowerSGL |
| VideoLogic Apocalypse 3Dx | [PowerVR PCX2](Cards.md#powervr) | PowerSGL |
| VideoLogic Neon 250 | [PowerVR Series 2](Cards.md#powervr) | SGL2 |

## Additional board names in vendor documentation

The [Glide 2.43 driver notes](https://3dfxarchive.com/info/readme-glide-sdk-243.txt) and [RRedline programming guide](https://www.vgamuseum.info/images/doc/rendition/pguide.pdf) identify these retail boards by chip. The links open the full release list for that processor.

| Processor | Retail boards |
| --- | --- |
| [Voodoo Graphics](Cards.md#gpu-vg) | Diamond Monster 3D, Orchid Righteous 3D, Deltron Realvision Flash 3D, Skywell Magic 3D, Guillemot MaxiGamer, Canopus Pure 3D, miro HiScore |
| [Voodoo Rush](Cards.md#gpu-rush) | Hercules Stingray 128-3D, Jazz Adrenaline Rush 3D, Intergraph Intense 3D Voodoo |
| [Vérité V1000](Cards.md#gpu-v1) | Canopus Total 3D, Intergraph Intense 3D 100, miro CRYSTAL VRX, Sierra Screamin’ 3D, I/O Magic Magic Video 3D, Max 2 Tech Tornado 3D |
| [Vérité V2200](Cards.md#gpu-v22) | Jazz Bonnie & Clyde, Jazz Outlaw 3D, DSystems GLadiator, QDI Vision 1, Genoa V-Raptor 3D |

## Missing and incomplete distributions

These releases lack a verified full distribution. Some survive as headers, driver modules or descriptions in period documentation. A question mark in the indexes distinguishes a possible target from documented support.

| Family | Missing or incomplete releases |
| --- | --- |
| ATI | [CIF 2.11](SDKs.md#sdk-c11) · [CIF (Unreal 0.82)](SDKs.md#sdk-cu) · [Radeon SDK (Dec 2000)](SDKs.md#sdk-radkit) |
| 3dfx | [Glide 2.3](SDKs.md#sdk-g23) · [Glide 2.31](SDKs.md#sdk-g231) |
| S3 | [Savage SDK 3.0](SDKs.md#sdk-s30) · [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal) |
| Matrox | [MGA / MGABIND SDK](SDKs.md#sdk-mga) |
| Rendition | [Speedy3D Sep 1996](SDKs.md#sdk-spd9) · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97) · [REND.7z engineering archive](SDKs.md#sdk-rend) |
| Creative | [CGL (Wipeout JEDA)](SDKs.md#sdk-jeda) · [CGL January 1996](SDKs.md#sdk-cgl) · [CGL 1.70](SDKs.md#sdk-c170) |
| PowerVR | [PowerSGL 1.15](SDKs.md#sdk-sg115) · [Series 1 Developer CD](SDKs.md#sdk-sgcd) · [SGL2 2.1](SDKs.md#sdk-sg2) · [Series 2 SDK](SDKs.md#sdk-sg2kit) |
| NVIDIA | [NVSDK 5.0](SDKs.md#sdk-nv5) · [NVSDK 5.1](SDKs.md#sdk-nv51) |
| 3Dlabs | [GLINT development SDK](SDKs.md#sdk-gsdk) · [PERMEDIA development SDK](SDKs.md#sdk-psdk) |
| Engines and middleware | [RenderWare 1.3 BBS distribution](SDKs.md#sdk-rw13) · [RenderWare 1.35 FCS](SDKs.md#sdk-rw135) · [RenderWare 2.0](SDKs.md#sdk-rw20) · [RenderWare 2.1](SDKs.md#sdk-rw21) |
| Cross-vendor APIs | [DirectX 2.0](SDKs.md#sdk-dx2) · [DirectX 6.0](SDKs.md#sdk-dx6) · [DirectX 8.0](SDKs.md#sdk-dx8) · [DirectX 8.1](SDKs.md#sdk-dx81) |

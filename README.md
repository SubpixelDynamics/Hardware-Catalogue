# Hardware catalogue

A guide to PC 3D accelerators of the 1990s and early 2000s, the graphics APIs they used and the development kits released for them.

[Graphics cards and 86Box](Cards.md) · [SDKs and hardware documentation](SDKs.md) · [Games by rendering API](https://github.com/SubpixelDynamics/Game-Catalogue/blob/main/Rendering-APIs.md)

## Graphics families

| Vendor | Hardware | Graphics interfaces |
| --- | --- | --- |
| [3dfx](Cards.md#3dfx) | Voodoo Graphics, Rush, Voodoo2, Banshee, Voodoo3–5 | Glide 2 and 3 |
| [3Dlabs](Cards.md#3dlabs) | GameGLINT, GLINT, PERMEDIA | Creative CGL, OpenGL, Direct3D |
| [ATI](Cards.md#ati) | 3D Rage, Rage II, Rage Pro, Rage 128 | ATI 3D CIF, Direct3D, OpenGL |
| [Creative](Cards.md#creative) | 3D Blaster VLB and PCI | CGL on both, Speedy3D and RRedline on PCI |
| [Intel](Cards.md#intel) | Intel740 | Direct3D, OpenGL |
| [Matrox](Cards.md#matrox) | Impression Plus, Millennium, Mystique, G-series | MGA, MSI, Direct3D, OpenGL |
| [NVIDIA](Cards.md#nvidia) | NV1, RIVA, GeForce 256 | NVlib, Direct3D, OpenGL |
| [PowerVR](Cards.md#powervr) | PCX1, PCX2, Neon 250, Kyro | PowerSGL, SGL2, Direct3D, OpenGL |
| [Rendition](Cards.md#rendition) | Vérité V1000, V2100, V2200 | Speedy3D, RRedline |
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

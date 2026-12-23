[Hardware catalogue](README.md) · [Development kits](SDKs.md)

# Graphics cards and 86Box

The API column highlights interfaces associated with each family. Individual games may require a particular driver, patch or OEM edition.

The 86Box column describes the [Subpixel Dynamics fork](https://github.com/SubpixelDynamics/86Box/tree/8ec753739c1c21ce138cdf500514a209b1e279a5). 🟢 indicates a model, 🟡 a shared profile, experimental implementation or build option, and 🔴 no matching model in this version. Device coverage alone does not establish game compatibility.

## ATI

The Rage Pro model offers 2, 4 and 8 MB of video memory. The Xpert 128 and All-In-Wonder 128 both use Rage 128 GL. The Rage Fury MAXX pairs two Rage 128 Pro processors on one AGP board.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| 3D Rage | CIF | 🟢 Emulated |
| Rage II | CIF | 🟢 Emulated |
| Rage II+DVD | CIF | 🟢 Emulated |
| Rage IIC PCI / AGP | CIF | 🟢 Emulated |
| Rage Pro PCI | CIF | 🟢 Emulated |
| Rage Pro AGP | CIF | 🟢 Emulated |
| Rage Pro Turbo | CIF | 🟡 Rage Pro AGP alias |
| Rage LT Pro | CIF | 🟢 Emulated |
| Rage XL | CIF | 🟢 Emulated |
| Rage 128 GL PCI (Xpert 128) | Direct3D / OpenGL | 🟢 Emulated |
| All-In-Wonder 128 PCI (Rage 128 GL) | Direct3D / OpenGL | 🟢 Emulated |
| Rage 128 Pro AGP (Fury Pro) | Direct3D / OpenGL | 🟢 Emulated |
| Rage Fury MAXX AGP | Direct3D / OpenGL | 🟡 RAGE128_MAXX option |

## 3dfx

Voodoo Graphics and Voodoo2 operate alongside a primary display adapter. Both appear under the 86Box Voodoo add-on selector.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| Voodoo Graphics | Glide | 🟢 Emulated |
| Voodoo Rush | Glide | 🔴 Unavailable |
| Voodoo2 | Glide | 🟢 Emulated |
| Voodoo Banshee PCI / AGP | Glide | 🟢 Emulated |
| Voodoo3 1000 | Glide | 🟢 Emulated |
| Voodoo3 2000 | Glide | 🟢 Emulated |
| Voodoo3 3000 | Glide | 🟢 Emulated |
| Voodoo3 3500 | Glide | 🟢 Emulated |
| Voodoo4 | Glide | 🔴 Unavailable |
| Voodoo5 | Glide | 🔴 Unavailable |

## S3

ViRGE uses S3D while Savage uses MeTaL. The Savage4 model includes a Diamond Stealth III S540 BIOS option.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| ViRGE 325 | S3D | 🟢 Emulated |
| ViRGE/VX | S3D | 🟢 Emulated |
| ViRGE/DX | S3D | 🟢 Emulated |
| ViRGE/GX | S3D | 🟢 Emulated |
| ViRGE/GX2 PCI / AGP | S3D | 🟢 Emulated |
| Savage3D | MeTaL | 🔴 Unavailable |
| Savage4 PCI | MeTaL | 🟢 Emulated |
| Savage4 AGP | MeTaL | 🟢 Emulated |
| Savage 2000 | MeTaL | 🔴 Unavailable |

## Matrox

Impression Plus uses the Athena processor. Its RenderWare MGA evaluation kit is distinct from the DOS and Windows MSI kits for Mystique. The Matrox m3D uses [PowerVR PCX2](#powervr).

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| Impression Plus ISA | MGA | 🟢 Emulated |
| Impression Plus VLB | MGA | 🟢 Emulated |
| Impression Plus PCI | MGA | 🟢 Emulated |
| Millennium | MGA / OpenGL | 🟢 Emulated |
| Millennium II PCI / AGP | MGA / OpenGL | 🟢 Emulated |
| Mystique | MSI | 🟢 Emulated |
| Mystique 220 | MSI | 🟢 Emulated |
| Productiva G100 | Direct3D | 🟡 Development build |
| G200 | Direct3D / OpenGL | 🔴 Unavailable |
| G400 | Direct3D / OpenGL | 🔴 Unavailable |

## Rendition

Speedy3D targets DOS and RRedline targets Windows. The Diamond Stealth II S220 profile has 4 MB of memory. Hercules Thriller 3D profiles cover 4 and 8 MB.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| Vérité V1000 | Speedy3D / RRedline | 🟡 Experimental |
| Vérité V1000 — Creative 3D Blaster PCI CT6240 | CGL / Speedy3D / RRedline | 🟡 Experimental |
| Vérité V2100 — Diamond Stealth II S220 | RRedline | 🟡 Experimental |
| Vérité V2200 | RRedline | 🟡 Experimental |
| Vérité V2200 — Hercules Thriller 3D | RRedline | 🟡 Experimental |

## PowerVR

The default PCX2 model follows the Matrox m3D. The Apocalypse 3Dx shares its processor. The Apocalypse 3D uses the earlier PCX1, available through the `POWERVR_PCX_DEV` build option.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| PCX1 — Apocalypse 3D | PowerSGL | 🟡 Build option |
| PCX2 — Apocalypse 3Dx | PowerSGL | 🟡 Shared profile |
| PCX2 — Matrox m3D | PowerSGL | 🟢 Emulated |
| VideoLogic Neon 250 | SGL2 | 🔴 Unavailable |
| Kyro | Direct3D / OpenGL | 🔴 Unavailable |
| Kyro II | Direct3D / OpenGL | 🔴 Unavailable |

## NVIDIA

The NV1 SDK calls its graphics library NVlib. Its Windows libraries include `nvlib.lib` and `nvw32ms.lib`.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| NV1 — Diamond Edge 3D | NVlib | 🔴 Unavailable |
| SGS-Thomson STG2000 | NVlib | 🔴 Unavailable |
| RIVA 128 | Direct3D / OpenGL | 🔴 Unavailable |
| RIVA 128ZX | Direct3D / OpenGL | 🔴 Unavailable |
| RIVA TNT | Direct3D / OpenGL | 🔴 Unavailable |
| RIVA TNT2 | Direct3D / OpenGL | 🔴 Unavailable |
| GeForce 256 | Direct3D / OpenGL | 🔴 Unavailable |

## 3Dlabs

The original Creative 3D Blaster VLB used GameGLINT. The GLINT 300SX and 500TX have separate architecture and programming manuals.

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| Creative 3D Blaster VLB — GameGLINT | CGL | 🔴 Unavailable |
| GLINT 300SX | Proprietary / OpenGL | 🔴 Unavailable |
| GLINT 500TX | Proprietary / OpenGL | 🔴 Unavailable |
| PERMEDIA | Direct3D / OpenGL | 🔴 Unavailable |
| PERMEDIA 2 | Direct3D / OpenGL | 🔴 Unavailable |

## Intel

The Intel740 Performance SDK provides Direct3D optimisation tools and access to hardware performance counters. See [Intel’s announcement](https://www.intel.com/pressroom/archive/releases/1998/CN050598.HTM).

| Board or processor | Graphics API | 86Box |
| --- | --- | --- |
| Intel i740 | Direct3D / OpenGL | 🔴 Unavailable |

## Creative

Creative Graphics Library (CGL) spans two hardware families. The [VLB board](#3dlabs) uses 3Dlabs GameGLINT. The [PCI CT6240](#rendition) uses Rendition Vérité V1000 and also supports Rendition’s native interfaces.

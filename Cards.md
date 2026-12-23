[Hardware catalogue](README.md) · [Find GPUs by SDK](SDKs.md)

# Graphics cards and 86Box

[ATI](#ati) · [3dfx](#3dfx) · [S3](#s3) · [Matrox](#matrox) · [Rendition](#rendition) · [PowerVR](#powervr) · [NVIDIA](#nvidia) · [3Dlabs](#3dlabs) · [Intel](#intel) · [Cirrus Logic](#cirrus-logic) · [Creative](#creative)

An unmarked link identifies a target named in the release, its source or its documentation. **†** means indirect evidence such as a header constant, a related board, a runtime or a driver association. **?** means a candidate or planned target with no confirmed release support. An absent pairing is not a finding of incompatibility.

**◇** marks a wanted kit. The links lead to release details and sources. DirectX and OpenGL entries describe driver associations. A later driver may expose other versions.

The 86Box column describes the [Subpixel Dynamics fork](https://github.com/SubpixelDynamics/86Box/tree/8ec753739c1c21ce138cdf500514a209b1e279a5). 🟢 indicates a model, 🟡 a shared profile, experimental implementation or build option, and 🔴 no matching model in this version. Device coverage alone does not establish game compatibility. A dash means the device was outside that survey.

## ATI

Rage Pro SDK 4.1 targets the production Rage Pro. Its sample requirements are narrower than the CIF interface. The Rage Pro model offers 2, 4 and 8 MB.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-r1"></a>**3D Rage**<br>ATI 3D CIF | [CIF revisions 2.1–2.5](SDKs.md#sdk-ce1)? · [CIF 2.6](SDKs.md#sdk-c6)? · [CIF revisions 2.7–2.10](SDKs.md#sdk-ce2)? · [CIF 2.11](SDKs.md#sdk-c11)? · [CIF revisions 2.12–2.14](SDKs.md#sdk-ce3)? · [CIF revisions 2.15–2.27](SDKs.md#sdk-ce4)? · [CIF (Unreal 0.82)](SDKs.md#sdk-cu)? · [CIF 2.28](SDKs.md#sdk-c28)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) | 🟢 Emulated |
| <a id="gpu-r2"></a>**Rage II**<br>CIF | [ATI RAVE (Macintosh)](SDKs.md#sdk-atirave) · [CIF revisions 2.15–2.27](SDKs.md#sdk-ce4)† · [CIF (Unreal 0.82)](SDKs.md#sdk-cu)? · [CIF 2.28](SDKs.md#sdk-c28)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-dvd"></a>**Rage II+DVD**<br>CIF | [CIF 2.28](SDKs.md#sdk-c28)†<br>[BRender 1997 source](SDKs.md#sdk-br97)† · [BRender 1.3.2](SDKs.md#sdk-br132)† · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)†<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-iic"></a>**Rage IIC PCI / AGP**<br>CIF family | [CIF 2.28](SDKs.md#sdk-c28)†<br>[BRender 1997 source](SDKs.md#sdk-br97)† · [BRender 1.3.2](SDKs.md#sdk-br132)† · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)†<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟢 Emulated |
| <a id="gpu-rpci"></a>**Rage Pro PCI**<br>CIF | [ATI RAVE (Macintosh)](SDKs.md#sdk-atirave)† · [CIF 2.28](SDKs.md#sdk-c28) · [Rage Pro SDK 4.1 / CIF 2.41](SDKs.md#sdk-c41)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-ragp"></a>**Rage Pro AGP**<br>CIF | [ATI RAVE (Macintosh)](SDKs.md#sdk-atirave)† · [CIF 2.28](SDKs.md#sdk-c28) · [Rage Pro SDK 4.1 / CIF 2.41](SDKs.md#sdk-c41)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-turbo"></a>**Rage Pro Turbo**<br>CIF | [CIF 2.28](SDKs.md#sdk-c28)† · [Rage Pro SDK 4.1 / CIF 2.41](SDKs.md#sdk-c41)†<br>[BRender 1997 source](SDKs.md#sdk-br97)† · [BRender 1.3.2](SDKs.md#sdk-br132)† · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)†<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Rage Pro AGP alias |
| <a id="gpu-lt"></a>**Rage LT Pro**<br>CIF candidate | [Rage Pro SDK 4.1 / CIF 2.41](SDKs.md#sdk-c41)?<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟢 Emulated |
| <a id="gpu-xl"></a>**Rage XL**<br>CIF candidate | [Rage Pro SDK 4.1 / CIF 2.41](SDKs.md#sdk-c41)?<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | 🟢 Emulated |
| <a id="gpu-gl"></a>**Rage 128 GL PCI (Xpert 128)**<br>Direct3D / OpenGL | [ATI GL extensions (2000)](SDKs.md#sdk-atiogl)† · [Rage 128 Software Development Guide (Aug 1999)](SDKs.md#sdk-r128)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-aiw"></a>**All-In-Wonder 128 PCI (Rage 128 GL)**<br>Direct3D / OpenGL | [ATI GL extensions (2000)](SDKs.md#sdk-atiogl)† · [Rage 128 Software Development Guide (Aug 1999)](SDKs.md#sdk-r128)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-pro"></a>**Rage 128 Pro AGP (Fury Pro)**<br>Direct3D / OpenGL | [ATI GL extensions (2000)](SDKs.md#sdk-atiogl)† · [Rage 128 Software Development Guide (Aug 1999)](SDKs.md#sdk-r128)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-maxx"></a>**Rage Fury MAXX AGP**<br>Direct3D / OpenGL | [ATI GL extensions (2000)](SDKs.md#sdk-atiogl)† · [Rage 128 Software Development Guide (Aug 1999)](SDKs.md#sdk-r128)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 RAGE128_MAXX option |
| <a id="gpu-rad"></a>**Radeon (first generation)**<br>Direct3D / OpenGL | [ATI GL extensions (2000)](SDKs.md#sdk-atiogl) · [Radeon SDK (Dec 2000)](SDKs.md#sdk-radkit)†◇<br>[DirectX 7.0](SDKs.md#sdk-dx7)† · [DirectX 8.0](SDKs.md#sdk-dx8)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | — |
| <a id="gpu-mach"></a>**Mach32 / Mach64 (VDD examples)**<br>Display driver | [Windows 95 DDK](SDKs.md#sdk-dd95)† | — |

## 3dfx

Glide headers, bundled drivers and later source releases can name different devices. For example, [2.43](SDKs.md#sdk-g243) defines Voodoo2 but ships drivers for Voodoo Graphics and Rush.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-vg"></a>**Voodoo Graphics**<br>Glide | [Glide 2.11](SDKs.md#sdk-g211) · [Glide 2.3](SDKs.md#sdk-g23) · [Glide 2.31](SDKs.md#sdk-g231)†◇ · [Developer CD 1.0](SDKs.md#sdk-gcd) · [Arcade Toolbox](SDKs.md#sdk-atb) · [Glide 2.40](SDKs.md#sdk-g240) · [Glide 2.43](SDKs.md#sdk-g243) · [Glide 2.4 Linux SourceKit](SDKs.md#sdk-gl24) · [Glide 2.46](SDKs.md#sdk-g246) · [Glide 3.00](SDKs.md#sdk-g300)? · [Glide 3.01.0001](SDKs.md#sdk-g301) · [OpenGL ICD beta 2.1](SDKs.md#sdk-gicd) · [OpenGL ICD 1.0.0.0015 beta 1](SDKs.md#sdk-gicd2) · [Glide 2 and 3 diagnostics (Jan 1999)](SDKs.md#sdk-gd) · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)† · [Intel 3DR](SDKs.md#sdk-i3dr)† · [UE1 GlideDrv (Glide 2.43)](SDKs.md#sdk-uegl)†<br>[DirectX 2.0](SDKs.md#sdk-dx2)? · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-rush"></a>**Voodoo Rush**<br>Glide | [Glide 2.11](SDKs.md#sdk-g211)† · [Glide 2.3](SDKs.md#sdk-g23) · [Glide 2.31](SDKs.md#sdk-g231)†◇ · [Developer CD 1.0](SDKs.md#sdk-gcd) · [Glide 2.40](SDKs.md#sdk-g240) · [Glide 2.43](SDKs.md#sdk-g243) · [Glide 3.00](SDKs.md#sdk-g300)? · [OpenGL ICD beta 2.1](SDKs.md#sdk-gicd) · [OpenGL ICD 1.0.0.0015 beta 1](SDKs.md#sdk-gicd2) · [Glide 2 and 3 diagnostics (Jan 1999)](SDKs.md#sdk-gd)†<br>[BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [UE1 GlideDrv (Glide 2.43)](SDKs.md#sdk-uegl)†<br>[Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-v2"></a>**Voodoo2**<br>Glide | [Glide 2.43](SDKs.md#sdk-g243)† · [Glide 2.53](SDKs.md#sdk-g253) · [Glide 2.56](SDKs.md#sdk-g256) · [Glide 3.00](SDKs.md#sdk-g300) · [Glide 3.01 CVG](SDKs.md#sdk-g301c) · [Glide 3.03](SDKs.md#sdk-g303) · [OpenGL ICD beta 2.1](SDKs.md#sdk-gicd) · [OpenGL ICD 1.0.0.0015 beta 1](SDKs.md#sdk-gicd2) · [Glide 2 and 3 diagnostics (Jan 1999)](SDKs.md#sdk-gd) · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[UE1 GlideDrv (Glide 2.43)](SDKs.md#sdk-uegl)†<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)†<br>[Voodoo2 Glide OEM files (STB)](SDKs.md#sdk-v2oem) | 🟢 Emulated |
| <a id="gpu-ban"></a>**Voodoo Banshee PCI / AGP**<br>Glide | [Glide 2.60.00.0415](SDKs.md#sdk-g260) · [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310) · [Glide 3.10a](SDKs.md#sdk-g310a)† · [OpenGL ICD 1.0.0.0015 beta 1](SDKs.md#sdk-gicd2) · [Glide 2 and 3 diagnostics (Jan 1999)](SDKs.md#sdk-gd)† · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-v31"></a>**Voodoo3 1000**<br>Glide | [Glide 2.60.00.0415](SDKs.md#sdk-g260) · [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310) · [Glide 3.10a](SDKs.md#sdk-g310a)† · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-v32"></a>**Voodoo3 2000**<br>Glide | [Glide 2.60.00.0415](SDKs.md#sdk-g260) · [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310) · [Glide 3.10a](SDKs.md#sdk-g310a)† · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-v33"></a>**Voodoo3 3000**<br>Glide | [Glide 2.60.00.0415](SDKs.md#sdk-g260) · [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310) · [Glide 3.10a](SDKs.md#sdk-g310a)† · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-v35"></a>**Voodoo3 3500**<br>Glide | [Glide 2.60.00.0415](SDKs.md#sdk-g260) · [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310) · [Glide 3.10a](SDKs.md#sdk-g310a)† · [Glide 2 Linux SDK (Nov 2000)](SDKs.md#sdk-linux2) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-v4"></a>**Voodoo4**<br>Glide | [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310)† · [Glide 3.10.00.0658](SDKs.md#sdk-g310h) · [Glide 3.10a](SDKs.md#sdk-g310a) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 7.0](SDKs.md#sdk-dx7)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-v5"></a>**Voodoo5**<br>Glide | [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310)† · [Glide 3.10.00.0658](SDKs.md#sdk-g310h) · [Glide 3.10a](SDKs.md#sdk-g310a) · [Glide 3 Linux SDK (Nov 2000)](SDKs.md#sdk-linux3)<br>[DirectX 7.0](SDKs.md#sdk-dx7)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-vel1"></a>**Velocity 100**<br>Glide | [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310)† · [Glide 3.10a](SDKs.md#sdk-g310a)† | — |
| <a id="gpu-vel2"></a>**Velocity 200**<br>Glide | [Glide 3.10 H3 / Win32 30303](SDKs.md#sdk-g310)† · [Glide 3.10a](SDKs.md#sdk-g310a)† | — |

## S3

ViRGE/MX is an S3D target. Savage/MX uses MeTaL. The latter’s PCI device ID matters for the Windows driver.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-vi"></a>**ViRGE 325**<br>S3D | [ViRGE DOS toolkit](SDKs.md#sdk-s3rv)† · [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 2.0](SDKs.md#sdk-dx2)? · [DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† | 🟢 Emulated |
| <a id="gpu-vx"></a>**ViRGE/VX**<br>S3D | [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† | 🟢 Emulated |
| <a id="gpu-dx"></a>**ViRGE/DX**<br>S3D | [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟢 Emulated |
| <a id="gpu-gx"></a>**ViRGE/GX**<br>S3D | [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟢 Emulated |
| <a id="gpu-gx2"></a>**ViRGE/GX2 PCI / AGP**<br>S3D | [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14) · [RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 5.0](SDKs.md#sdk-dx5)†<br>[ViRGE diagnostic toolkit (April 1997)](SDKs.md#sdk-gxdiag) | 🟢 Emulated |
| <a id="gpu-sav"></a>**Savage3D**<br>MeTaL | [Savage SDK 3.0](SDKs.md#sdk-s30)◇ · [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)†<br>[Savage3D register and hardware manuals](SDKs.md#sdk-savdocs)<br>[MeTaL import library (STB, September 1998)](SDKs.md#sdk-stbmtl)†<br>[S3TC surface codec (March and April 1998 betas)](SDKs.md#sdk-s3tc98)† | 🔴 Unavailable |
| <a id="gpu-s4p"></a>**Savage4 PCI**<br>MeTaL | [Savage SDK 3.0](SDKs.md#sdk-s30)?◇<br>[Savage Island tools (May 1999)](SDKs.md#sdk-island99)† · [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | 🟢 Emulated |
| <a id="gpu-s4a"></a>**Savage4 AGP**<br>MeTaL | [Savage SDK 3.0](SDKs.md#sdk-s30)?◇<br>[Savage Island tools (May 1999)](SDKs.md#sdk-island99)† · [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | 🟢 Emulated |
| <a id="gpu-s2k"></a>**Savage 2000**<br>MeTaL | [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [DirectX 7.0](SDKs.md#sdk-dx7)? · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-mx"></a>**ViRGE/MX**<br>S3D | [S3D Toolkit 2.6](SDKs.md#sdk-s26)<br>[RenderWare (release unspecified)](SDKs.md#sdk-rwunk)† · [RealityLab 2.0](SDKs.md#sdk-reality)†<br>[Windows 98 SE DDK](SDKs.md#sdk-dd98)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | — |
| <a id="gpu-trio"></a>**86C732 / 86C764 (VDD examples)**<br>Display driver | [Windows 95 DDK](SDKs.md#sdk-dd95)† | — |
| <a id="gpu-smv"></a>**Savage/MX with MV (8C10)**<br>MeTaL | [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | — |
| <a id="gpu-smx"></a>**Savage/MX (8C11)**<br>MeTaL with patched driver | [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | — |
| <a id="gpu-six"></a>**Savage/IX with MV (8C12)**<br>MeTaL with patched driver | [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | — |
| <a id="gpu-six2"></a>**Savage/IX (8C13)**<br>MeTaL with patched driver | [MeTaL (Deus Ex 1112f)](SDKs.md#sdk-metal)†<br>[UE1 MetalDrv (1112f)](SDKs.md#sdk-uemt)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† | — |

## Matrox

Impression Plus uses Athena. Millennium uses Storm. Mystique has separate DOS and Windows MSI releases. The [Matrox m3D](#gpu-m3) uses PowerVR silicon.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-isa"></a>**Impression Plus ISA**<br>MGA | [RenderWare MGA 1.3](SDKs.md#sdk-rwm)† · [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† · [NT 3.51 3D DDI 1.0](SDKs.md#sdk-nt351) · [Atlas and Athena specifications](SDKs.md#sdk-atlas)<br>[Windows NT 3.51 DDK](SDKs.md#sdk-dd351) | 🟢 Emulated |
| <a id="gpu-vlb"></a>**Impression Plus VLB**<br>MGA | [RenderWare MGA 1.3](SDKs.md#sdk-rwm)† · [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† · [NT 3.51 3D DDI 1.0](SDKs.md#sdk-nt351) · [Atlas and Athena specifications](SDKs.md#sdk-atlas)<br>[Windows NT 3.51 DDK](SDKs.md#sdk-dd351) | 🟢 Emulated |
| <a id="gpu-pci"></a>**Impression Plus PCI**<br>MGA | [RenderWare MGA 1.3](SDKs.md#sdk-rwm)† · [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† · [NT 3.51 3D DDI 1.0](SDKs.md#sdk-nt351) · [Atlas and Athena specifications](SDKs.md#sdk-atlas)<br>[Windows NT 3.51 DDK](SDKs.md#sdk-dd351) | 🟢 Emulated |
| <a id="gpu-mil"></a>**Millennium**<br>MGA / OpenGL | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA Millennium NT 4.0 bind.h](SDKs.md#sdk-bindmil) · [NT 4.0 OpenGL MCD](SDKs.md#sdk-nt4)<br>[Windows NT 4.0 DDK](SDKs.md#sdk-dd4)<br>[Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-mil2"></a>**Millennium II PCI / AGP**<br>Direct3D / OpenGL | [DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-my"></a>**Mystique**<br>MSI | [MSI 1.06 DOS](SDKs.md#sdk-msid) · [MSI 1.10 Windows](SDKs.md#sdk-msiw) · [MSI95 (Wing Commander Prophecy)](SDKs.md#sdk-msiwcp)†<br>[BRender 1997 source](SDKs.md#sdk-br97) · [BRender 1.3.2](SDKs.md#sdk-br132) · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-my2"></a>**Mystique 220**<br>MSI | [MSI 1.06 DOS](SDKs.md#sdk-msid) · [MSI 1.10 Windows](SDKs.md#sdk-msiw) · [MSI95 (Wing Commander Prophecy)](SDKs.md#sdk-msiwcp)†<br>[BRender 1997 source](SDKs.md#sdk-br97)† · [BRender 1.3.2](SDKs.md#sdk-br132)† · [BRender 1.4-labelled SDK](SDKs.md#sdk-br14)†<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟢 Emulated |
| <a id="gpu-g1"></a>**Productiva G100**<br>Direct3D / OpenGL | [DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Development build |
| <a id="gpu-g2"></a>**G200**<br>Direct3D / OpenGL | [DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-g4"></a>**G400**<br>Direct3D / OpenGL | [DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [DirectX 7.0](SDKs.md#sdk-dx7)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-imp"></a>**Impression (Atlas)**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† · [Atlas and Athena specifications](SDKs.md#sdk-atlas) | — |
| <a id="gpu-impro"></a>**Impression Pro**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |
| <a id="gpu-impl"></a>**Impression Lite (LTE)**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† · [Atlas and Athena specifications](SDKs.md#sdk-atlas) | — |
| <a id="gpu-imp2"></a>**Impression Plus 200**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |
| <a id="gpu-ult"></a>**Ultima**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |
| <a id="gpu-uva"></a>**Ultima VAFC**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |
| <a id="gpu-ulp"></a>**Ultima Plus**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |
| <a id="gpu-ulp2"></a>**Ultima Plus 200**<br>MGA | [MGA / MGABIND SDK](SDKs.md#sdk-mga)?◇ · [MGA NT 4.0 bind.h](SDKs.md#sdk-bind)† | — |

## Rendition

Speedy3D targets DOS and RRedline targets Windows. The V3300 and V4400 entries identify design targets in the VLib draft.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-v1"></a>**Vérité V1000**<br>Speedy3D / RRedline | [Formula 1 driver sources](SDKs.md#sdk-f1src) · [RRedline March Watcom imports](SDKs.md#sdk-rrmar)† · [RRedline April runtime imports](SDKs.md#sdk-rrapr)† · [RRedline July runtime imports](SDKs.md#sdk-rrjul)† · [Speedy3D 21 Mar 1996](SDKs.md#sdk-spd3) · [Speedy3D Sep 1996](SDKs.md#sdk-spd9)† · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97)† · [RRedline (Darkstar)](SDKs.md#sdk-rrdark)† · [RRedline November runtime imports](SDKs.md#sdk-rrnov) · [RRedline 18 Dec 1998](SDKs.md#sdk-rr98) · [STB Rendition engineering files](SDKs.md#sdk-rend)†<br>[DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Experimental |
| <a id="gpu-ct"></a>**Vérité V1000 — Creative 3D Blaster PCI CT6240**<br>CGL / Speedy3D / RRedline | [Speedy3D 21 Mar 1996](SDKs.md#sdk-spd3)† · [Speedy3D Sep 1996](SDKs.md#sdk-spd9)† · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97)† · [RRedline (Darkstar)](SDKs.md#sdk-rrdark)† · [RRedline 18 Dec 1998](SDKs.md#sdk-rr98) · [STB Rendition engineering files](SDKs.md#sdk-rend)†<br>[CGL January 1996](SDKs.md#sdk-cgl)? · [CGL 1.70](SDKs.md#sdk-c170)†<br>[DirectX 2.0](SDKs.md#sdk-dx2)? · [DirectX 3.0](SDKs.md#sdk-dx3)† · [DirectX 3.0a](SDKs.md#sdk-dx3a)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Experimental |
| <a id="gpu-v21"></a>**Vérité V2100 — Diamond Stealth II S220**<br>RRedline | [Speedy3D Sep 1996](SDKs.md#sdk-spd9)? · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97)? · [RRedline November runtime imports](SDKs.md#sdk-rrnov) · [RRedline 18 Dec 1998](SDKs.md#sdk-rr98) · [STB Rendition engineering files](SDKs.md#sdk-rend)?<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Experimental |
| <a id="gpu-v22"></a>**Vérité V2200**<br>RRedline | [Speedy3D Sep 1996](SDKs.md#sdk-spd9)? · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97)? · [RRedline 18 Dec 1998](SDKs.md#sdk-rr98) · [V2200 specifications Rev B](SDKs.md#sdk-specv) · [STB Rendition engineering files](SDKs.md#sdk-rend)?<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Experimental |
| <a id="gpu-her"></a>**Vérité V2200 — Hercules Thriller 3D**<br>RRedline | [Speedy3D Sep 1996](SDKs.md#sdk-spd9)? · [RRedline Apr 1997 build 3221](SDKs.md#sdk-rr97)? · [RRedline 18 Dec 1998](SDKs.md#sdk-rr98) · [V2200 specifications Rev B](SDKs.md#sdk-specv) · [STB Rendition engineering files](SDKs.md#sdk-rend)?<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🟡 Experimental |
| <a id="gpu-v33x"></a>**Vérité V3300**<br>VLib | [VLib 0.6 draft](SDKs.md#sdk-vlib) | — |
| <a id="gpu-v44"></a>**Vérité V4400**<br>VLib | [VLib 0.6 draft](SDKs.md#sdk-vlib) | — |

## PowerVR

The default PCX2 model follows the Matrox m3D. The Apocalypse 3Dx shares its processor. PCX1 requires the POWERVR_PCX_DEV build option. PMX2 and NP2 are SDK identifiers without a confirmed retail mapping.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-pc1"></a>**PCX1 — Apocalypse 3D**<br>PowerSGL | [PowerSGL 1.15](SDKs.md#sdk-sg115)? · [PowerSGL 1.17](SDKs.md#sdk-sg117)? · [PowerSGL 302C1 / 1.21](SDKs.md#sdk-sg121)† · [PowerSGL 400B6 / 1.28](SDKs.md#sdk-sg128)† · [PowerSGL 410C3 / 1.33](SDKs.md#sdk-sg410) · [PowerSGL 411C3 / 1.33](SDKs.md#sdk-sg411) · [Series 1 driver source](SDKs.md#sdk-sgsrc) · [Series 1 Developer CD](SDKs.md#sdk-sgcd)†◇<br>[UE1 SGLDrv (SGL 1.33)](SDKs.md#sdk-uesg)† | 🟡 Build option |
| <a id="gpu-pc2"></a>**PCX2 — Apocalypse 3Dx**<br>PowerSGL | [PowerSGL 1.15](SDKs.md#sdk-sg115)? · [PowerSGL 1.17](SDKs.md#sdk-sg117)? · [PowerSGL 302C1 / 1.21](SDKs.md#sdk-sg121)† · [PowerSGL 400B6 / 1.28](SDKs.md#sdk-sg128)† · [PowerSGL 410C3 / 1.33](SDKs.md#sdk-sg410) · [PowerSGL 411C3 / 1.33](SDKs.md#sdk-sg411) · [Series 1 driver source](SDKs.md#sdk-sgsrc) · [Series 1 Developer CD](SDKs.md#sdk-sgcd)†◇ · [PCX2 data sheet](SDKs.md#sdk-pcxref)<br>[UE1 SGLDrv (SGL 1.33)](SDKs.md#sdk-uesg)†<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟡 Shared profile |
| <a id="gpu-m3"></a>**PCX2 — Matrox m3D**<br>PowerSGL | [PowerSGL 1.15](SDKs.md#sdk-sg115)? · [PowerSGL 1.17](SDKs.md#sdk-sg117)? · [PowerSGL 302C1 / 1.21](SDKs.md#sdk-sg121)† · [PowerSGL 400B6 / 1.28](SDKs.md#sdk-sg128)† · [PowerSGL 410C3 / 1.33](SDKs.md#sdk-sg410) · [PowerSGL 411C3 / 1.33](SDKs.md#sdk-sg411) · [Series 1 driver source](SDKs.md#sdk-sgsrc) · [Series 1 Developer CD](SDKs.md#sdk-sgcd)†◇ · [PCX2 data sheet](SDKs.md#sdk-pcxref)<br>[UE1 SGLDrv (SGL 1.33)](SDKs.md#sdk-uesg)†<br>[DirectX 5.0](SDKs.md#sdk-dx5)† | 🟢 Emulated |
| <a id="gpu-neon"></a>**VideoLogic Neon 250**<br>SGL2 | [SGL2 2.1](SDKs.md#sdk-sg2) · [Series 2 SDK](SDKs.md#sdk-sg2kit)†◇ · [PMX1 and PowerVR 250 guides](SDKs.md#sdk-pmxref) | 🔴 Unavailable |
| <a id="gpu-k"></a>**Kyro**<br>Direct3D / OpenGL | [SGL2 2.1](SDKs.md#sdk-sg2)†<br>[DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [DirectX 7.0](SDKs.md#sdk-dx7)† · [DirectX 8.0](SDKs.md#sdk-dx8)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-k2"></a>**Kyro II**<br>Direct3D / OpenGL | [SGL2 2.1](SDKs.md#sdk-sg2)?<br>[DirectX 8.0](SDKs.md#sdk-dx8)† · [DirectX 8.1](SDKs.md#sdk-dx81)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-mid"></a>**MIDAS arcade / MIDAS3 bridge**<br>PowerSGL | [PowerSGL 302C1 / 1.21](SDKs.md#sdk-sg121)† · [PowerSGL 410C3 / 1.33](SDKs.md#sdk-sg410)† · [PowerSGL 411C3 / 1.33](SDKs.md#sdk-sg411)† · [Series 1 driver source](SDKs.md#sdk-sgsrc) | — |
| <a id="gpu-pmx"></a>**PMX2 (header identifier)**<br>SGL2 | [SGL2 2.1](SDKs.md#sdk-sg2)† | — |
| <a id="gpu-np"></a>**NP2 (header identifier)**<br>SGL2 | [SGL2 2.1](SDKs.md#sdk-sg2)† | — |

## NVIDIA

NVlib targets NV1. The 0.81 and 0.83 beta discs supply RIVA 128, 128ZX and TNT drivers. Their board links describe disc coverage. The bump samples target TNT and have not been tested on hardware. The NVSDK 5.x samples have individual requirements.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-nv"></a>**NV1 — Diamond Edge 3D**<br>NVlib | [NV1 SDK / NVlib 1.50](SDKs.md#sdk-nv1)<br>[DirectX 2.0](SDKs.md#sdk-dx2)? | 🔴 Unavailable |
| <a id="gpu-st"></a>**SGS-Thomson STG2000**<br>NVlib | [NV1 SDK / NVlib 1.50](SDKs.md#sdk-nv1)† | 🔴 Unavailable |
| <a id="gpu-riva"></a>**RIVA 128**<br>Direct3D / OpenGL | [NVIDIA SDK 0.81 beta](SDKs.md#sdk-nv081) · [NVIDIA SDK 0.83 beta](SDKs.md#sdk-nv083)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)†<br>[NV3 and NV4 OEM SDK files (1998)](SDKs.md#sdk-rivoem)† | 🔴 Unavailable |
| <a id="gpu-zx"></a>**RIVA 128ZX**<br>Direct3D / OpenGL | [NVIDIA SDK 0.81 beta](SDKs.md#sdk-nv081) · [NVIDIA SDK 0.83 beta](SDKs.md#sdk-nv083)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-tnt"></a>**RIVA TNT**<br>Direct3D / OpenGL | [NVSDK 5.1](SDKs.md#sdk-nv51)? · [NVIDIA SDK 0.81 beta](SDKs.md#sdk-nv081) · [NVIDIA SDK 0.83 beta](SDKs.md#sdk-nv083)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)†<br>[NV3 and NV4 OEM SDK files (1998)](SDKs.md#sdk-rivoem)† | 🔴 Unavailable |
| <a id="gpu-tnt2"></a>**RIVA TNT2**<br>Direct3D / OpenGL | [DirectX 5.0](SDKs.md#sdk-dx5)† · [DirectX 6.0](SDKs.md#sdk-dx6)† · [DirectX 6.1](SDKs.md#sdk-dx61)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-gf"></a>**GeForce 256**<br>Direct3D / OpenGL | [NVSDK 5.1](SDKs.md#sdk-nv51)<br>[DirectX 7.0](SDKs.md#sdk-dx7)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |

## 3Dlabs

GameGLINT appears on the [Creative VLB board](#gpu-game). Register identifiers also cover companion chips and variants that lack a confirmed standalone SDK.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-game"></a>**Creative 3D Blaster VLB — GameGLINT**<br>CGL | [CGL (Wipeout JEDA)](SDKs.md#sdk-jeda)† · [CGL January 1996](SDKs.md#sdk-cgl)† · [CGL 1.70](SDKs.md#sdk-c170)†<br>[DirectX 2.0](SDKs.md#sdk-dx2)? | 🔴 Unavailable |
| <a id="gpu-sx"></a>**GLINT 300SX**<br>OpenGL / CGL identifiers | [CGL (Wipeout JEDA)](SDKs.md#sdk-jeda)† · [CGL January 1996](SDKs.md#sdk-cgl)† · [CGL 1.70](SDKs.md#sdk-c170)†<br>[GLINT 300SX Core Architecture](SDKs.md#sdk-sxref) · [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† · [GLINT development SDK](SDKs.md#sdk-gsdk)?◇<br>[Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-tx"></a>**GLINT 500TX**<br>Proprietary / OpenGL | [GLINT 500TX Programmer’s Reference](SDKs.md#sdk-txref) · [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† · [GLINT development SDK](SDKs.md#sdk-gsdk)?◇<br>[Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-pm"></a>**PERMEDIA**<br>Direct3D / OpenGL | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† · [PERMEDIA development SDK](SDKs.md#sdk-psdk)?◇<br>[Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |
| <a id="gpu-pm2"></a>**PERMEDIA 2**<br>Direct3D / OpenGL | [PERMEDIA 2 architecture](SDKs.md#sdk-pmref) · [PERMEDIA 2 DirectX 7 sample](SDKs.md#sdk-pmdd) · [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† · [PERMEDIA development SDK](SDKs.md#sdk-psdk)?◇<br>[DirectX 7 DDK](SDKs.md#sdk-dd7) · [Windows Me DDK](SDKs.md#sdk-ddme)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [DirectX 7.0](SDKs.md#sdk-dx7)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)†<br>[GLINT and PERMEDIA hardware manuals (STB)](SDKs.md#sdk-labdocs) | 🔴 Unavailable |
| <a id="gpu-p2v"></a>**PERMEDIA 2V**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† | — |
| <a id="gpu-p3"></a>**PERMEDIA 3**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)†<br>[GLINT and PERMEDIA hardware manuals (STB)](SDKs.md#sdk-labdocs) | — |
| <a id="gpu-p4"></a>**PERMEDIA 4**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† | — |
| <a id="gpu-gmx"></a>**GLINT MX**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)†<br>[GLINT and PERMEDIA hardware manuals (STB)](SDKs.md#sdk-labdocs) | — |
| <a id="gpu-r4"></a>**R4 / R4ALT**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† | — |
| <a id="gpu-delta"></a>**Delta, Gamma and Gamma2 (companion chips)**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)†<br>[GLINT and PERMEDIA hardware manuals (STB)](SDKs.md#sdk-labdocs) | — |
| <a id="gpu-tip"></a>**TI PERMEDIA**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† | — |
| <a id="gpu-tip2"></a>**TI PERMEDIA 2**<br>Register definitions | [X.Org GLINT 1.2.9](SDKs.md#sdk-xgl)† | — |
| <a id="gpu-pd"></a>**PERMEDIA + Delta**<br>CGL runtime | [CGL 1.70](SDKs.md#sdk-c170)† | — |

## Intel

The Intel740 performance kit contains both Direct3D and OpenGL projects. The profiler uses hardware counters.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-i7"></a>**Intel i740**<br>Direct3D / OpenGL | [Intel740 Performance SDK 1.5](SDKs.md#sdk-ips) · [Observation Architecture Profiler 1.5](SDKs.md#sdk-ioa) · [Intel740 developer manual and datasheet](SDKs.md#sdk-iman) · [X.Org i740 1.4.0](SDKs.md#sdk-ireg)<br>[DirectX 5.0](SDKs.md#sdk-dx5)† · [Microsoft OpenGL 1.1](SDKs.md#sdk-ogl)† · [GLU / GLAUX (Win32 1.1 kit)](SDKs.md#sdk-glu)† | 🔴 Unavailable |

## Cirrus Logic

The L3DTB170.CGL module contains both device names. The runtime strings do not establish that every CGL application runs on either chip.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-cl2"></a>**Laguna CL-GD5462**<br>CGL runtime | [CGL 1.70](SDKs.md#sdk-c170)† | — |
| <a id="gpu-cl4"></a>**Laguna CL-GD5464**<br>CGL runtime | [CGL 1.70](SDKs.md#sdk-c170)† | — |

## Creative

The [3D Blaster PCI CT6240](#gpu-ct) uses Rendition V1000. The [VLB board](#gpu-game) uses GameGLINT. Eagle 1 is a revision identifier in CGL headers.

| Board or processor | SDKs, drivers and references | 86Box |
| --- | --- | --- |
| <a id="gpu-eagle"></a>**Eagle 1 (header identifier)**<br>CGL | [CGL (Wipeout JEDA)](SDKs.md#sdk-jeda)† · [CGL January 1996](SDKs.md#sdk-cgl)† · [CGL 1.70](SDKs.md#sdk-c170)† | — |

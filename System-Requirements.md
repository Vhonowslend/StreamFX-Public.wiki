The System Requirements were moved to the individual releases. This page is a relic of the past now.

# Template
<table>
  <tr>
    <th width="100px"></th>
    <th colspan=2 center><img src="https://streamfx.xaymar.com/assets/platforms/platform-windows.svg" alt="Windows"></th>
    <th colspan=2 center><img src="https://streamfx.xaymar.com/assets/platforms/platform-linux.svg" alt="Linux"></th>
    <th colspan=2 center><img src="https://streamfx.xaymar.com/assets/platforms/platform-macos.svg" alt="MacOS"></th>
  </tr>
  <tr>
    <th></th>
    <th>Minimum</th>
    <th>Recommended</th>
    <th>Minimum</th>
    <th>Recommended</th>
    <th>Minimum</th>
    <th>Recommended</th>
  </tr>
  <tr>
    <th>OS</th>
    <td>Windows 10 2004+</td>
    <td>Windows 10 21H1+<br/>Windows 11 or newer</td>
    <td>Ubuntu 20.04+<br/>(or equivalent Distro)</td>
    <td>Ubuntu 22.04+<br/>(or equivalent Distro)</td>
    <td>MacOS 10.15+</td>
    <td>MacOS 12+</td>
  </tr>
  <tr>
    <th>CPU<a href="#Notes-a"><sup>a</sup></a></th>
    <td colspan=4>
      x86-64-v2 compatible (<a href="https://en.wikipedia.org/wiki/Excavator_(microarchitecture)">AMD Excavator Series (or newer)</a>, <a href="https://en.wikipedia.org/wiki/Haswell_(microarchitecture)">Intel Haswell Series (or newer)</a>)
    </td>
    <td colspan=2>
      x86-64-v2 compatible (<a href="https://en.wikipedia.org/wiki/Excavator_(microarchitecture)">AMD Excavator Series (or newer)</a>, <a href="https://en.wikipedia.org/wiki/Haswell_(microarchitecture)">Intel Haswell Series (or newer)</a>)
      arm64 compatible (<a href="https://en.wikipedia.org/wiki/Apple_M1">Apple M1 Series (or newer)</a>)
    </td>
  </tr>
  <tr>
    <th>RAM</th>
    <td align=center>4 GiB</td>
    <td align=center>8 GiB</td>
    <td align=center>4 GiB</td>
    <td align=center>6 GiB</td>
    <td align=center>4 GiB</td>
    <td align=center>6 GiB</td>
  </tr>
  <tr>
    <th>GPU</th>
    <td colspan=2>
      DirectX 11 / OpenGL 3, Shader Model 4, 4 GiB VRAM
    </td>
    <td colspan=4>
      OpenGL 3, Shader Model 4, 3 GiB VRAM
    </td>
  </tr>
  <tr>
     <th>Disk Space</th>
     <td colspan=6>Around 50MB free.</td>
  </tr>
  <tr>
    <th>OBS Studio</th>
    <td colspan=6>28.0</td>
  </tr>
  <tr>
    <th>Other</th>
    <td colspan=2><a href="https://aka.ms/vs/17/release/vc_redist.x64.exe">Microsoft Visual C/C++ Redistributable 2017-2022</a></td>
    <td colspan=2>Qt 5 or 6<br>FFmpeg 4 or 5<br>OpenGL 3+</td>
    <td colspan=2></td>
  </tr>
</table>

# Notes
a. <a name="Notes-a"></a>StreamFX requires the presence of the following architectures:
  - x86: MMX, SSE, SSE2, SSE3, SSSE3, SSE4, SSE4.1, SSE4.2, AVX, BMI, BMI2, FMA, F16C, MOVBE, PCLMUL, POPCNT
  - ARM: HardFloat, Neon
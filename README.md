<p align="center">
<a href="https://github.com/TsyVM/VanSpec/releases"><img src="docs/banner.png" alt="VanSpec: system information for Windows" width="100%"></a>
</p>

<p align="center">
<a href="https://github.com/TsyVM/VanSpec/releases"><img src="https://img.shields.io/badge/Download-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNOC41IDEuNWgyVjVoM1YxLjVoMlY1SDE3YTIgMiAwIDAgMSAyIDJ2MS41aDMuNXYySDE5djNoMy41djJIMTlWMTdhMiAyIDAgMCAxLTIgMmgtMS41djMuNWgtMlYxOWgtM3YzLjVoLTJWMTlIN2EyIDIgMCAwIDEtMi0ydi0xLjVIMS41di0ySDV2LTNIMS41di0ySDVWN2EyIDIgMCAwIDEgMi0yaDEuNXpNOC41IDguNXY3aDd2LTd6Ii8%2BPC9zdmc%2B" alt="Download"></a>
<a href="https://discord.gg/SjUA2rJz4c"><img src="https://img.shields.io/badge/Discord-12382B?style=for-the-badge&amp;logo=discord&amp;logoColor=3DE39A" alt="Discord"></a>
</p>

# VanSpec

VanSpec shows what is inside a Windows PC: processor, memory, motherboard, graphics, storage, network,
audio, battery and Windows itself, with live graphs of processor, graphics and memory load and an
always-on-top performance overlay. It reads everything through interfaces Windows documents and loads
no kernel driver.

It comes as two programs: `VanSpec-x64.exe` for 64-bit Windows and `VanSpec-x32.exe` for 32-bit Windows.
Each is one file of about 1.3 MB with nothing to install, built on [VanGUI 2.0](https://github.com/TsyVM/VanGUI).
This is version 0.1.0, the first release.

<p align="center">
<img src="docs/screenshots/summary.png" width="820" alt="VanSpec's Summary page: the PC's name, key figures, rings for memory, disk and battery, and live load graphs">
</p>

<p align="center">
<img src="docs/screenshots/processor.png" width="405" alt="The Processor page: load graph, core types and caches"> <img src="docs/screenshots/storage.png" width="405" alt="The Storage page: drive life used, data written and read, and space on each volume">
</p>

<p align="center">
<img src="docs/screenshots/graphics.png" width="405" alt="The Graphics page: load graph, video memory, driver and display"> <img src="docs/screenshots/battery.png" width="405" alt="The Battery page: charge, health against design capacity and charge cycles">
</p>

<p align="center">
<img src="docs/screenshots/sensors.png" width="405" alt="The Sensors page: the hottest thermal zone and the processor clock, live, with the °C and °F switch"> <img src="docs/screenshots/memory.png" width="405" alt="The Memory page: memory in use over two minutes and each slot's size and type">
</p>

| | |
| --- | --- |
| Status | 0.1.0, first release |
| Platform | Windows 10 and 11, x64 and 32-bit (x86), Direct3D 11 |
| Dependencies | None at run time; the C runtime is linked in |
| Licence | MIT |

## What it shows

| Page | What VanSpec reads |
| --- | --- |
| Summary | The PC's name, key figures, anything worth a look (a worn battery, a pending restart, a drive warning), and live graphs |
| Processor | Name, cores and threads, performance and efficiency cores, caches, clocks, socket and instruction sets, from CPUID, Windows' processor topology and SMBIOS |
| Memory | Installed and usable memory, every slot with its size, type and speed, from SMBIOS and Windows' memory counters |
| Motherboard | System and board maker and model, firmware, boot mode, Secure Boot and TPM |
| Graphics | Each adapter through DXGI: video memory, driver version, Direct3D feature level; each display's resolution, refresh rate, colour depth and HDR |
| Sensors | The firmware's thermal zones, the graphics temperature, processor and graphics clocks, and each drive's temperature, live |
| Storage | Each drive: type, firmware, temperature, NVMe life used, spare blocks and data written; each volume's space and TRIM |
| Network | Each adapter: link speed, addresses, DHCP and MTU |
| Audio | Playback and recording devices, and which is the default |
| Battery | Charge, design and full-charge capacity, health and charge cycles |
| Windows | Edition, version and release, how long it is supported, up time and a pending restart |

The graphs sample once a second and keep the last two minutes. Minimised, VanSpec only wakes for those
samples.

## Use it

Download `VanSpec-x64.exe` (64-bit Windows, nearly every PC today) or `VanSpec-x32.exe` (32-bit Windows)
from [Releases](https://github.com/TsyVM/VanSpec/releases) and run it. Nothing is installed.

- **°C or °F**: the switch at the top of the Sensors page (the Overlay page has it too) sets every
  temperature VanSpec shows, copies or saves, the overlay's included.
- **Copy all** puts the whole report on the clipboard as text.
- **Save report** writes it as one HTML page with no scripts or outside files, or as plain text.
- **Run as administrator**, bottom left, restarts VanSpec elevated. Without it everything is read except
  the health log of drives whose driver gives it only to an administrator.

From a command prompt:

```
VanSpec-x64.exe --report "my pc.html"     write the report without opening a window (.html or .txt)
VanSpec-x64.exe --page storage            open on a page: cpu, memory, board, graphics, sensors, storage, network, audio, battery, windows, overlay
VanSpec-x64.exe --overlay                 start the overlay on its own
```

## The performance overlay

A small readout, in the spirit of MSI Afterburner's, that stays above every window and game in a corner
of the screen: processor, graphics and memory load, clocks, and the hottest thermal zone. Start it with
**Overlay** at the top of any page; **Ctrl+Shift+O** shows or hides it.

<p align="center">
<img src="docs/screenshots/overlay.png" width="820" alt="The Overlay page: a live preview of the overlay in the corner of a stand-in screen, above its settings">
</p>

- It is a window of its own, so it touches no other program. Clicks pass through it, and it fades
  while the pointer is over it.
- The **Overlay** page, bottom left, sets everything and shows a live preview: one line, rows, or rows
  with a graph of the last minute; the corner; three sizes; a solid, see-through or no background;
  °C or °F; numbers coloured by level (green, amber, red) or plain; and which readings show. The tray
  icon has the common settings.
- The last line names the program in front and the graphics API it has loaded. That is not read while
  anti-cheat software runs.
- AMD's driver software uses Ctrl+Shift+O for its own overlay. If another program has the key, click the
  overlay's tray icon instead.
- A frame-rate counter drawn inside games may follow. It would be off until you turn it on, and it will
  never run in games with anti-cheat.

## Good to know

- No kernel driver, so VanSpec does not read voltages, fan speeds or processor temperatures. Drive
  temperatures come from the drives themselves.
- What a page shows depends on what the hardware and its drivers report; empty rows are left out.
- The 32-bit build also runs on 64-bit Windows, but its overlay cannot name the graphics API of 64-bit
  programs there; use `VanSpec-x64.exe` on 64-bit Windows.
- Logs go to `%LOCALAPPDATA%\VanSpec`; the temperature unit is kept in `settings.ini` there and the overlay's
  settings in `overlay.ini`. Nothing is sent anywhere.

## Support

Questions and bug reports: [Issues](https://github.com/TsyVM/VanSpec/issues) or [our Discord](https://discord.gg/SjUA2rJz4c).

## Licence

MIT, see [LICENSE](LICENSE). VanGUI 2.0 is TeamVanilla's own. The lettering uses Freestyle Script and
Century Gothic, drawn into the images at build time; no font files are shipped.

<p align="center"><sub>Built and maintained by <a href="https://github.com/TsyVM">TsyVM</a> · TeamVanilla</sub></p>

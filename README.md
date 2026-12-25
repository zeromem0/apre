# apre

The page that shows what an instrument reads off a wire, big, on a PC or a phone:
the result of its inspector (RS232, TTL, RS485, LIN, CAN, PWM, I2C clock, levels),
the text it reads, the frames it takes apart (LIN, Modbus RTU), and the waveform.

![The page on a phone: the instrument's screen with the mascot, AprecID reading a sensor line, then the Line, Terminal, Characters, Waveform and All views](docs/demo.gif)

The same as a video: [`docs/demo.mp4`](docs/demo.mp4).

The Screen tab shows the instrument itself, its live screen and its keys, which work from the page
(DST-210 and DSO-510 with [aprecio](https://github.com/zeromem0/aprecio)):

![The Screen tab: the DST-210 on its multimeter and the DSO-510 on its oscilloscope, drawn in outline](docs/screen.png)

The other tabs, on readings taken with a DSO-510 and a DST-210:

| | |
|---|---|
| [![The Scope tab: a 1 kHz square wave](docs/scope.png)](docs/scope.png)<br>**Scope**: the instrument's oscilloscope, its controls, cursors, CSV and picture | [![The DMM tab: 1.2382 VAC at 1000 Hz](docs/dmm.png)](docs/dmm.png)<br>**DMM**: the multimeter of the DST-210, with its figures and a graph |
| [![The All tab: the last line, the characters and the waveform together](docs/all.png)](docs/all.png)<br>**All**: the result, the line, the characters and the waveform together | [![The Line tab: the last line in large letters](docs/line.png)](docs/line.png)<br>**Line**: the last line, as big as it fits |
| [![The Terminal tab: the text in lines](docs/terminal.png)](docs/terminal.png)<br>**Terminal**: the text, line under line | [![The Characters tab: every character with its hex value](docs/characters.png)](docs/characters.png)<br>**Characters**: each one with its hex value |
| [![The Waveform tab: the serial line as sampled](docs/waveform.png)](docs/waveform.png)<br>**Waveform**: the line as sampled, with zoom and cursors |   |

**Open it:** https://zeromem0.github.io/apre/

- On a PC: Chrome or Edge (Web Serial). On Android: Chrome, with a USB-C OTG cable (WebUSB).
- Plug the instrument in, press **Connect** and choose it.
- The instrument speaks *apre protocol 1*: JSON lines over USB serial, described in the page's
  source.

One HTML file, nothing to install, nothing sent anywhere: the page talks only to the
instrument on the USB cable.

MIT licence.

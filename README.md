# apre

The page that shows what an instrument reads off a wire, big, on a PC or a phone:
the result of its inspector (RS232, TTL, RS485, LIN, CAN, PWM, I2C clock, levels),
the text it reads, the frames it takes apart (LIN, Modbus RTU), and the waveform.

![The page on a phone: the instrument's screen with the mascot, AprecID reading a sensor line, then the Line, Terminal, Characters, Waveform and All views](docs/demo.gif)

The same as a video: [`docs/demo.mp4`](docs/demo.mp4).

The Screen tab shows the instrument itself, its live screen and its keys, which work from the page
(DST-210 and DSO-510 with [aprecio](https://github.com/zeromem0/aprecio)):

![The Screen tab: the DST-210 on its multimeter and the DSO-510 on its oscilloscope, drawn in outline](docs/screen.png)

**Open it:** https://zeromem0.github.io/apre/

- On a PC: Chrome or Edge (Web Serial). On Android: Chrome, with a USB-C OTG cable (WebUSB).
- Plug the instrument in, press **Connect** and choose it.
- The instrument speaks *apre protocol 1*: JSON lines over USB serial, described in the page's
  source.

One HTML file, nothing to install, nothing sent anywhere: the page talks only to the
instrument on the USB cable.

MIT licence.

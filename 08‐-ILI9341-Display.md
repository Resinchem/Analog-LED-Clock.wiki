## The ILI9341 Touch Display

![ILI9341_Display](https://github.com/Resinchem/Analog-LED-Clock/assets/55962781/529b2a5a-5abf-4818-aec9-3cf9c8331824)

The ILI9341 TFT Touch Display is techncially not part of the clock project.  It does not connect to the clock nor use or rely on the clock for its display functionality.  The only thing it shares in common with the clock is the 5V power supply.

In addition, the display has its own controller, its own PCB and runs ESPHome, along wiht a special display library created by [kdorff](https://github.com/kdorff).  All information displayed on the screen is via Home Assistant and Home Assistant sensors.

If you wish to know more about the display and see some example uses with ESPHome and Home Assistant, please see the following:

- [Local SiriusXM Server and Touch Controls for the DIY Amp](https://youtu.be/VQ3LSnCgpeE) - YouTube video
- [Adding Local SiriusXM and Touch to the DIY Amp](https://resinchemtech.blogspot.com/2023/04/amp-siriusxm.html) - Written blog article
- [kdorff's Display Library](https://github.com/kdorff/esphome-display-panel) - Github with good examples and documentation
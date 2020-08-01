On this page you will find all the info to put together the electronics of the project
## Schematics
### With A4988
![autorido_bb](https://user-images.githubusercontent.com/55983655/89101603-b716c500-d401-11ea-9fce-88f1d05b09a9.png)

### With TMC2209
![autorido_TMC2209_bb](https://user-images.githubusercontent.com/55983655/89101604-b8e08880-d401-11ea-80a2-12be75c2b1d8.png)

### Notes
- The RF module is optional and only necessary if you intend to use a RF remote or switch to control the curtains.
- The DC-DC converter shown in the schematics is overkilled for the application, you only need 0.5A to drive the D1 mini, stepper driver and RF module.
- The 12V are supplied by a 220V AC->12VDC LED supply
- You can adapt the resistor attached to the LED (used to show connected status) if you want the led brighter or dimmer.
### Welcome to the Sharp-LCK-esp32 wiki

This is a very small project just focused in driving this low-consumption memory LCDs. If you are interested to use them in a project keep in mind to read [Sharp AppNotes for this display](https://www.sharpsde.com/fileadmin/products/Displays/2016_SDE_App_Note_for_Memory_LCD_programming_V1.3.pdf).

### The LCD Display

> Sharp’s Memory LCDs derive their name from the way the LCD pixel array is used to store image data. Each
pixel in the LCD array forms a 1-bit write-only memory, with the entire display acting like a one-frame write-
only buffer. 

This displays require a signal to prevent that DC bias accumulate in the display, eventually making the LCD unusable after long time of operating without this signal, that's why we are sending the SQW signal of the RTC directly to the EXTCOMIN pin of the LCD.

> When designing with a memory LCD panel, a decision must be made as to how VCOM will be generated.
VCOM is an alternating signal that prevents a DC bias from being built up within the panel. If this DC bias is
allowed to accumulate, it will eventually reach the point where the state of the liquid crystals in the panel
cells cannot be changed by the panel electronics and the cells will no longer change state.

### About RTC

The real-time-clock used in the demo PCB is a DS3231-M series since we target a very small form-factor. 

![ds3231-MZ](https://github.com/martinberlin/sharp-lcd-esp32/assets/2692928/6ba7072e-c051-4065-abf1-7b4ddc52de3e)

Keep in mind that this RTC has only 1 Hz output and not programmable frequencies like the big DS3231 chip. This is enough to give the signal this LCD display needs. 
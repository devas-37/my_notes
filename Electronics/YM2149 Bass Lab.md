# YM2149 Bass Lab

3 kanalli PSG bass synthesizer. Klaviatura yoki Bass Test tugmasi orqali ovozni eshitish, pitch, harmonikalar, low-pass filtr va ADSR parametrlarini sozlash mumkin.

<interactive src="ym2149-bass-lab" />

## Hardware

- YM2149: 3 square wave kanal.
- ATmega yoki RP2040: software ADSR, pitch, potensiometrlar.
- MCP6004: analog mixer va low-pass filtr.
- EEPROM: presetlar.

Tone period = round(1000000 / (16 × frequency)), 1–4095. Samarali clock 1 MHz.

Deep sub, Punch bass, Arcade bass va Soft synth presetlari mavjud. Boshlang‘ich preset: Deep sub (40 Hz).

Simulyatsiya monofonik, Web Audio asosida. ADSR va filtr dasturiy; YM2149 analog chiqishi va diskret volume darajalari aniq emulyatsiya qilinmagan.

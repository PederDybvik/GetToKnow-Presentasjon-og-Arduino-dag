### Installere Arduino IDE

1. **Last ned Arduino IDE**

   - Gå til [den offisielle Arduino-nettsiden](https://www.arduino.cc/en/software)
   - Last ned versjonen for ditt operativsystem (Windows, macOS eller Linux)
   - Følg installasjonsinstruksjonene for ditt OS

2. **Start Arduino IDE**
   - Åpne Arduino IDE etter installasjon
   - Du skal se en tom sketch med funksjonene `void setup()` og `void loop()`

### Sette opp Arduino Uno R4

For å bruke Arduino Uno R4 Minima, som er mikrokontrolleren vi skal bruke under kodekvelden, må du legge den til i Arduino IDE, tenk på det som en extension i VSCode.

1. **Installer Arduino Uno Rev4 støtte**
   - I Arduino IDE, gå til **Tools → Board → Boards Manager**
   - Søk etter "Arduino Uno R4"
   - Installer den nyeste versjonen av Arduino UNO R4 Boards-pakken
2. **Velg kortet**
   - Gå til **Tools → Board → Arduino Renesas UNO R4 Boards**
   - Velg **Arduino Uno R4 Minima**

3. **Test oppsettet ditt (Valgfritt)**
   - Koble Arduino Uno R4 til datamaskinen ved hjelp av en USB-kabel
   - Gå til **Tools → Port** og velg porten hvor Arduino er tilkoblet
   - Åpne Blink-eksempelet: **File → Examples → 01.Basics → Blink**
   - Klikk på Upload-knappen (høyrepil) øverst til venstre
   - Hvis den innebygde LED-en på Arduino begynner å blinke, fungerer oppsettet ditt riktig!
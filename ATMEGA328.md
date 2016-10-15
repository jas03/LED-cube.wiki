[Candidate: ATMEGA328P-AU (Mouser)](http://www.mouser.com/ProductDetail/Atmel/ATMEGA328P-AU/?qs=K8BHR703ZXiCmmgp6%2FGNmQ%3D%3D)

# Connection List

** Non flexible connections

| Arduino     | ATMEGA     | Connection            |
|-------------|------------|-----------------------|
| reset       | PC6        |                       |
| DIO0 (RX)   | PD0        | Programming header RX**|
| DIO1 (TX)   | PD1        | Programming header TX**|
| DIO2        | PD2        | TLC_XLAT              |
| DIO3 (PWM)  | PD3 (OC2B) | TLC _GSCLK**          |
| DIO4        | PD4        | TLC_VPRG              |
| crystal 1   | PB6        | OSC, GND via 22pF Cap |
| crystal 2   | PB7        | OSC, GND via 22pF Cap |
| DIO 5 (PWM) | PD5        | TLC_BLANK             |
| DIO6 (PWM)  | PD6        |                       |
| DIO7        | PD7        |                       |
| DIO8        | PB0        |                       |
| AIN5        | PC5        |                       |
| AIN4        | PC4        |                       |
| AIN3        | PC3        |                       |
| AIN2        | PC2        |                       |
| AIN1        | PC1        |                       |
| AIN0        | PC0        | MSG_Output            |
| AREF        | AREF       |                       |
| DIO13       | PB5 (SCK)  | TLC_SCLK**            |
| DIO12       | PB4        |                       |
| DIO11 (PWM) | PB3 (MOSI) | TLC_SIN**             |
| DIO10       | PB2        | MSG_STROBE            |
| DIO9        | PB1        | MSG_RST               |
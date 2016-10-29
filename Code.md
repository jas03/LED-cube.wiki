`#include "Tlc5940.h"`

`#define LayerOne 14 // sets the first layer to A0 (pin 23)`
`#define LayerTwo 15 // sets the second layer to A1 (pin 24)`
`#define LayerThree 16 // sets the third layer to A2 (pin 25)`

`void setup()`
`{`

  `pinMode(LayerOne, OUTPUT);`
  `pinMode(LayerTwo, OUTPUT);`
  `pinMode(LayerThree, OUTPUT);`
  
  `Tlc.init(10); // sets up the tlc. You can optionally pass an initial PWM value (0 - 4095) for all channels.`

  `digitalWrite(LayerOne, LOW);`
  `digitalWrite(LayerTwo, HIGH);`
  `digitalWrite(LayerThree, HIGH); `
`}`


`void loop(){`
`for(int i = 0; i <=28; i++){`
  `Tlc.set(i, 1000);`
  `if(i>=1)  Tlc.set(i-1, 100);`
  `Tlc.update();`
  `//delay(1);`


`}`
  
}
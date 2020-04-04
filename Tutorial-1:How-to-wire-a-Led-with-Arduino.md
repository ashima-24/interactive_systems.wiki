### Components Required:
* LEDs 
* Arduino Uno 
* Jumper wires 
* Resistance (47Ohm)
* Breadboard (optional)

### Circuit Diagram:
![GlowLED_suryaveer](https://user-images.githubusercontent.com/44822013/78422558-687a3980-7660-11ea-9022-e6c402907f60.png)

[ ![](https://user-images.githubusercontent.com/44822013/78422558-687a3980-7660-11ea-9022-e6c402907f60.png) ](https://user-images.githubusercontent.com/44822013/78422558-687a3980-7660-11ea-9022-e6c402907f60.png)

### Code:
```c
// Pin 13 has an LED connected on most Arduino boards.
// initialize it with a variable:
int led = 13;

// the setup routine runs once when you press reset:
void setup() 
{
      // initialize the digital pin as an output.
      pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:

void loop() {

      digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(1000);                      // wait for a second

      digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
      delay(1000);                      // wait for a second
}
```
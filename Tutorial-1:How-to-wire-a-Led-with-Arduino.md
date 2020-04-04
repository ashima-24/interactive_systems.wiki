### Components Required:
* LEDs 
* Arduino Uno 
* Jumper wires 
* Resistance (47 ohm)
* Breadboard (optional)

### Circuit Diagram:
[ ![](https://user-images.githubusercontent.com/44822013/78422558-687a3980-7660-11ea-9022-e6c402907f60.png) ](https://user-images.githubusercontent.com/44822013/78422558-687a3980-7660-11ea-9022-e6c402907f60.png)

You can also make circuit connection by taking help of this [link](https://www.youtube.com/watch?v=EFp6oE26__k).
### Code:
After making the connection between LED, resistor and  Arduino you can upload the below code in Arduino IDE.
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


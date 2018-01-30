### Last Updated: 1/29/18
### Author: Alexis Renderos

## public methods:
* `UltrasonicSerial(); // Constructor`
* `virtual ~UltrasonicSerial() = default; // Destructor`
* `void Init(); // Does some black magic to start up the serial port + initialize stuff.`
* `void Update(); // Updates the readBuffer array with ultrasonic values, should be called in robot periodic.`
* `int GetUltraOne(); // returns ultraOne distance.`
* `int GetUltraTwo(); // returns ultraTwo distance.`
* `int GetUltraThree(); // returns ultraThree distance.`
* `int GetUltraFour(); // returns ultraFour distance.`

## private methods + data:
* `#define BAUD_RATE_SOUL 38400`
* `#define DATA_BITS 8`
* `#define BUFFER_SIZE 100`

* `SerialPort a_Ultra;`
* `int ultraOne;`
* `int ultraTwo;`
* `int ultraThree;`
* `int ultraFour;`
* `int readIndex;`
* `char readBuffer[BUFFER_SIZE];`

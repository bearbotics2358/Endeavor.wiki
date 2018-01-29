### Last Updated: 1/29/18
### Author: Alexis Renderos

## public methods:
* `UltrasonicSerial(); // Constructor`
* `virtual ~UltrasonicSerial() = default; // Destructor`
* `void Init(); // Sets all ultrasonics and the readBuffer array to zero`
* `void Update(); // Updates the readBuffer array with ultrasonic values`
* `int GetUltraOne(); // returns ultraOne.`
* `int GetUltraTwo(); // returns ultraTwo.`
* `int GetUltraThree(); // returns ultraThree.`
* `int GetUltraFour(); // returns ultraFour.`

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

### Last Updated: 1/29/18
### Author: Alexis Renderos

## public methods:
* `Collector(int TalonPortLeft, int TalonPortRight); // Constructor`
* `virtual ~Collector() = default; // Destructor`
* `void Init(); // Sets the collector to zero. Will eventually do some more stuff.`
* `void Update(float val); // Sets collector to specified value.`
* `void Disable(); // Sets the collector to zero (again). Will eventually do some more stuff.`

## private methods + data:
* `// no private methods.`
* `WPI_TalonSRX a_leftCollector;`
* `WPI_TalonSRX a_rightCollector;`
### Last Updated: 1/29/18
### Author: Jessie Houghton
## public methods:
* `CollectorArm(int pivotArmPort); // Constructor`
* `virtual ~CollectorArm() = default; // Destructor`
* `void Init(); // Sets...`
* `void Update(float angle); // Sets collectorArm to specified value.`
* `void UpdateRollers(float velo) // Sets...;`
* `void RollerPos(int state) // Sets...;`
* `float GetAngle() // Returns;`
* `void Disable();`
## private methods + data:
* `// no private methods.`
* `WPI_TalonSRX a_pivotMotor;`
* `DoubleSolenoid a_ArmSolenoidOne;`
* `DoubleSolenoid a_ArmSolenoidTwo;`
* `Collector a_Collector;`
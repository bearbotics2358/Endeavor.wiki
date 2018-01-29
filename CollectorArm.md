### Last Updated: 1/29/18
### Author: Jessie Houghton
## public methods:
* `CollectorArm(int pivotArmPort); // Constructor`
* `virtual ~CollectorArm() = default; // Destructor`
* `void Init(); // Sets the collector arm to zero.`
* `void Update(float angle); // Sets the collector arm to specified value.`
* `void UpdateRollers(float velo); // Calls a_Collector.Update(velo) which sets collector to specified velocity.`
* `void RollerPos(int state); // Sets the collector arm to a predetermined game configuration (rest, middle, up, nothing?).`
* `float GetAngle(); // Returns zero. Should probably do more?`
* `void Disable(); // Sets the collector arm to zero (again).`
## private methods + data:
* `// no private methods.`
* `WPI_TalonSRX a_pivotMotor;`
* `DoubleSolenoid a_ArmSolenoidOne;`
* `DoubleSolenoid a_ArmSolenoidTwo;`
* `Collector a_Collector;`
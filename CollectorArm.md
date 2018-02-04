### Last Updated: 2/4/18
### Author: Alexis Renderos
## public methods:
* `CollectorArm(int pivotArmPort); // Constructor`
* `virtual ~CollectorArm() = default; // Destructor`
* `void Init(); // Sets the collector arm to zero.`
* `void Update(float angle); // Moves the arm up or down based on speed.`
* `void UpdateRollers(float velo); // Sets roller speed.`
* `void RollerPos(int state); // Sets the collector arm solenoids to activate one of three configs.`
* `void Clamp(); // make the fingers clamp the cube!`
* `void Release(); // make the fingers release the cube!`
* `bool GetCubeStatus(); // will eventually look for a limit switch value to find if the cube is in collector or not`
* `float GetAngle(); // Nothing for the time being. Will return an actual angle. In degrees.`
* `void Disable(); // Sets the collector arm to zero (again).`
## private methods + data:
* `// no private methods.`
* `WPI_TalonSRX a_pivotMotor;`
* `DoubleSolenoid a_ArmSolenoidOne;`
* `DoubleSolenoid a_ArmSolenoidTwo;`
* `Collector a_Collector; // IMPORTANT NOTE: CollectorArm creates a Collector object. Do not try to create a separate collector object in the code, use the CollectorArm methods to control it. (unless we end up having two collectors on the robot, in which case, do whatever you want)`
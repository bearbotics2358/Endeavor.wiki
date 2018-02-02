/* DiffDrive doc goes here */

### Last Updated: 2/2/2018
### Author: Alexis Renderos

## Public Methods
* `DiffDrive(int leftDriveOne, int leftDriveTwo, int leftDriveThree, int rightDriveOne, int rightDriveTwo, int rightDriveThree); // Constructor`
* 	`virtual ~DiffDrive() = default; // Destructor`
* 	`void Init(); //...`
* 	`void SetDriveType(int type); // Selects Drive Type`
* 	`void Update(Joystick &stick1, Joystick &stick2, Joystick &stick3, Joystick &stick4); // Passes joystick values`
* 	`void Shift(); // Solenoid!`
* 	`bool GetShiftState(); // Returns state of Solenoid`
* 	`void GoDistance(float targetDistance); //...`
* 	`void DriveStraight(float left, float right); // Executes drive straight`
* 	`void ArcTurn(float turnRadius, float turnAngle, bool direction); // Executes arc turn`
* 	`float GetDistanceLeft(); // Returns left encoder distance value`
* 	`float GetDistanceRight(); // Returns right encoder distance value`
* 	`float GetVelocityLeft(); // Returns left encoder velocity value`
* 	`float GetVelocityRight(); // Returns right encoder velocity value`

## Private Methods + Data

* `	WPI_TalonSRX a_leftDriveOne;`
* 	`WPI_TalonSRX a_leftDriveTwo;`
* 	`WPI_TalonSRX a_leftDriveThree;`

* 	`WPI_TalonSRX a_rightDriveOne;`
* 	`WPI_TalonSRX a_rightDriveTwo;`
* 	`WPI_TalonSRX a_rightDriveThree;`

* 	`DifferentialDrive a_Drivetrain;`

* 	`DoubleSolenoid a_DriveSolenoid;`

* 	`int driveType;`
* 	`int targetPositionRotations;`
* 	`int kSlotIdx = 0;`
* 	`int kPIDLoopIdx = 0;`
* 	`int kTimeoutMs = 10;`
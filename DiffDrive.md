### Last Updated: 2/4/2018
### Author: Alexis Renderos

## Public Methods
* `DiffDrive(int leftDriveOne, int leftDriveTwo, int leftDriveThree, int rightDriveOne, int rightDriveTwo, int rightDriveThree); // Constructor`
* 	`virtual ~DiffDrive() = default; // Destructor`
* 	`void Init(); // sets the second talon on each side to be the master and gives it the encoder to use as feedback.`
* 	`void SetDriveType(int type); // Selects Drive Type (arcade, curvature, tank)`
* 	`void Update(Joystick &stick1, Joystick &stick2, Joystick &stick3, Joystick &stick4); // Passes joystick values`
* 	`void Shift(); // activates shifting solenoid`
* 	`bool GetShiftState(); // used to get current gearing (either high or low gear)`
* 	`void GoDistance(float targetDistance); // tell it a distance in inches, and the robot will go that distance.`
* 	`void DriveStraight(float left, float right); // two params are to tell the program how aggressively to correct oversteering.`
* 	`void ArcTurn(float turnRadius, float turnAngle, bool direction); // three params, first one tells us the turning radius (imagine the bot traveling around a circle), second one tells us how far to go on that circle (tell it 90 for a quarter turn), third one is left or right. left is true.`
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
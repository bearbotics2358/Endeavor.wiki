Author: Jessie Houghton
public methods:
	CollectorArm(int pivotArmPort); // Constructor
	virtual ~CollectorArm() = default; // Destructor
	void Init(); // Initializer
	void Update(float angle); 
	void UpdateRollers(float velo);
	void RollerPos(int state);
	float GetAngle();
	void Disable();
private methods:
	WPI_TalonSRX a_pivotMotor;
	DoubleSolenoid a_ArmSolenoidOne;
	DoubleSolenoid a_ArmSolenoidTwo;
	Collector a_Collector;

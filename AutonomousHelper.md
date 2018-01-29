### Last Updated: 1/29/18
### Author: Alexis Renderos

## public methods:
* `AutonomousHelper(); // Constructor`
* `virtual ~AutonomousHelper() = default; // Destructor`
* `bool GetAllianceSide(); // Returns Alliance Side. Blue is true.`
* `bool GetAllianceSwitch(); // Returns Alliance Switch Side. Left is true.`
* `bool GetAllianceScale(); // Returns Scale Side. Left is true.`
* `bool GetOpponentSwitch();  // Returns Opponent Switch Side. Left is true.`

## private methods + data:
* `std::string GetGameData(); // Returns whatever is sent from the FMS to DS.`
* `// No data is stored by this class.`
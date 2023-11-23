# Testing and Evaluation
## Demo Video
[Team 13 Project Demo Video](https://www.youtube.com/watch?v=rruW6LESRKk)
***

## Flight Class
### luggageTestValid()
Checks if flight constructor creates a flight object with valid parameters
### luggageTestInvalid()
Checks if flight constructor creates a flight object with invalid parameters
### allowedLuggageTest()
Checks if getAllowedLuggage returns the correct value with valid parameters and returns -1 with invalid parameters
### luggageManifestTest()
Checks that the flight class creates a LuggageManifest object when constructed
### testToString()
Checks if the flight toString() method creates the expected output.

***
## LuggageMangementSystem
### initializeTestData()
Creates a sample Flight and Passenger object
### testDataAddLuggage()
Checks if addLuggage() method returns a string. Passes if it a string is returned.
### testDataExcessLuggageCost()
Checks if getExcessLuggageCost() method returns expected output
### testDataExcessLuggageCostByPassenger()
Checks if getExcessLuggageCostByPassenger() method returns a non-empty String.
### testDataToString()
Calls the addLuggage method on a LuggageManifest object. Checks if that objects’s toString method returns a non-empty String value
### testDataGetSlips()
Checks if getSlips method returns a non null value.

***
## LuggagSlip
### setUp()
Creates a Passenger object and a Flight object
### testLuggageSlipCreation()
Checks if the luggagSlip constructor creates non null object.
Checks if the getPassenger() method returns the excepted results.
Checks if the getFlightNo() method returns the excepted results.
### testLuggageSlipWithLabelCreation()
Checks if the luggagSlip overloaded  constructor creates non null object.
Checks if the getPassenger() method returns the excepted results.
Checks if the getFlightNo() method returns the excepted results.
Checks if label object is equal to luggageSlip.getLable() method
### testHasOwner()
Checks hasOwner() method with valid parameters
Checks hasOwner() method with invalid parameters
### testToString()
Checks if the toString() method returns the expected results

***

# Passenger
### testConstructor()
Checks if the constructor assigns its parameters the the valid class attributes
### testNumLuggage()
Checks if constructor creates a value returned by readNumLuggage() method is an integer
### testRandomCabinClass()
Checks that the construct creates a valid char for the canlinClass attribute
### testToString()
Checks if the toString() method returns the expected output

***

##  App
### shoudAnswerWithTrue()
Checks if runClasses() method returns successful results

***
##  LuggageMangementSystem
### testDataProcessing_Main()
Checks if the main() method runs correctly

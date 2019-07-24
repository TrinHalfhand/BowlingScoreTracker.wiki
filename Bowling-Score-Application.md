This project consists of 3 layers; controller, service (with interface), and model classes. 

## BowlingGameController.cs
This if you haven't guessed by the name is the controller. It handles the instance of the service interface and also the following:
* routes the calls to the active functions
* defines the details that show up in the swagger document page
* modifies the returned responses into ActionResults for the client


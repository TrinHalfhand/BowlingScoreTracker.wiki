## Starter Page
The API helper page is supplied by swagger and just required a few added tags above each function being called in the controller class and some added code in the startup class. Thanks to swagger you can actually execute the functions from within the helper page. 

The main body of the project consists of 3 layers; controller, service (with interface), and model classes. 

## BowlingGameController.cs
This is the interface layer and if you haven't guessed by now from it's name the controller. It handles all of the REST routing of this API along with the following:
* Holds an instance of the service interface
* Defines the details that show up in the swagger document page
* Modifies the returned responses into ActionResults for the client
* Controls the return message so even though the service may return other errors the client will only see specific types
* If an unhanded error does occur then a 500 error will return (no added detail for now)

## BowlingService.cs (Called through the interface IBowlingService.cs)
This is the business layer and is interacted with through it's interface. All of the saving of data, calculations, and filtering is done within this class for each function. The plan is to eventually add some logging but to start it's best when creating an API to control the returned messages. 

## FrameScore.cs and TotalScore.cs
These are the model classes and the data layer of the application. FrameScore model is used by the service to track the entire scoring of the game and when returning the frames for the ScoreByFrame function. TotalScore is used to return the total score results for the ScoreTotal function. 

## Testing
I have a separate project that was started first that contains a bunch of MSTests of good and bad scenarios. It was from time to time modified to fit certain changes to the design. Like when the return type was updated from a message return to an action result. 
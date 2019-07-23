This is a project API designed in stages and is both an exercise in creating a bowling score application from scratch and experimentation. I initially coding both the routing and business logic within the controller class. Then separated the business logic layer from the controller into a service so that the controller can focus on routing requests and responses. I did this in order to make expanding the business options easier to implement and then expose once they are ready to be. Finally I changed the output of the controller in order to test how you'd wrap an older API return value (HTTPResponseMessage) and return a newer format (ActionResult) to the client. I may eventually make changes to the service layer so that the controller just has to route and not modify the return content but for now I like what I've designed. 

This project consists of 3 layers; controller, service (with interface), and model classes. 

## BowlingGameController.cs
This if you haven't guessed by the name is the controller. It handles the instance of the service interface and also the following:
* routes the calls to the active functions
* defines the details that show up in the swagger document page
* modifies the returned responses into ActionResults for the client


# Data, Process flow

Consider the flow of data and processing with diagrams taken as an example of the implementation assumed at the time of actual development.

## Event

It is a simple implementation that simply notifies you that any element was clicked.

It is necessary to think differently just like "to notify you that you clicked" to the last, "sound effect sound when button is clicked" or "to shoot bullet towards clicked position".

![flow_click](https://user-images.githubusercontent.com/838945/41459416-7d930020-70c4-11e8-88fa-fa556fc212d6.jpg)

1. Call Presenter's method corresponding to the click event generated in View
1. Call the method of UseCase which knows the processing to be performed by the method of Presenter
1. Rewrite model information as necessary

## State change

It is an implementation that changes View drawing when the state of the model for state management changes for some reason.

![flow_state_change](https://user-images.githubusercontent.com/838945/41459424-860c1b24-70c4-11e8-81c4-1f4822c01ffd.jpg)

1. Data flows to a stream notifying the change of the state held by the instance of Model held by Use Case as reference
1. Presenter executes a method of UseCase that returns a stream for notifying the state change and returns the stream as it is
1. Subscribe to the stream of 2. and change the drawing when the data flows

## Timer

It is an implementation to update the text and images on the screen every second, and tell the user about the remaining time and elapsed time.

Basically, it can be realized by combining the above "event" and "state change".

![flow_timer](https://user-images.githubusercontent.com/838945/41459443-90cdf870-70c4-11e8-8494-0f940096c95d.jpg)

1. Tell Presenter that the preparation is complete, such as when scene loading is completed
1. Execute the UseCase method to start the timer
1. Change the seconds field per second
1. Returns a stream notifying change in seconds field
1. Execute a method of UseCase that returns a stream notifying the change in the number of seconds
1. Execute the method of Presenter that returns the return value of 5 as it is, and update the drawing according to the number of seconds each time the value flows

## Obtain banner

It is an implementation for acquiring a banner image from a web server etc. and drawing it in the game.

Basically it should be treated as asynchronous processing, so it will be a flow of data using Reactive Extensions as a whole.

![flow_banner_retrieve](https://user-images.githubusercontent.com/838945/41459460-9de7e32c-70c4-11e8-8ce6-4cb485e50c0e.jpg)

1. Execute Presenter's method to acquire banner image
1. Execute the UseCase banner image acquisition method for handling banner images
1. Execute the banner image acquisition method of the Repository that controls the transfer of banner image
1. Execute image acquisition method of DataStore that can interact with web server
1. Send request to web server
1. Receive a response from the web server
1. Construct received data as Entity
1. An instance of Entity is constructed by a constructor or the like
1. Return the instance built by 8.
1. Pass the instances of Entity returned by 9. to the Translator's conversion method (as implemented in UseCase)
1. Construct an instance of Model based on the passed instance of Entity
1. An instance of Model is constructed by a constructor etc.
1. Return an instance of the constructed Model
1. Draw a field representing the banner image of the passed model on the screen

## Banner Cash

It is an implementation that caches the image data obtained by "banner acquisition" in the local storage.

In most gaming products etc., it is desirable to perform appropriate caching from the viewpoint of server load and traffic volume, and it is a good idea to have an implicit caching mechanism.

In the figure below, we assume that "banner acquisition" has been completed.

When dealing with the result of saving and performing error handling etc., the process after 8. is necessary.

![flow_banner_cache](https://user-images.githubusercontent.com/838945/41459473-a77fbc5c-70c4-11e8-8a5c-45cbaca9047e.jpg)

1. Access the already constructed Model instance
1. Pass an instance of Model to Translator's conversion method (as described in the UseCase as an implementation)
1. Construct an instance of Entity based on the passed instance of Model
1. An instance of Entity is constructed by a constructor or the like
1. Pass an instance of the constructed Entity
1. Execute a DataStore image save method that can interact with local storages
1. Perform I / O processing according to platform
1. Acquire processing result
1. Return processing result
1. Return processing result

Obtain master data

Implementation of acquisition of master data when master data used in game is included in game build.

It is assumed that the master data here is deserialized to a format that can be handled in the game.

In the case of Unity, is it often to set ScriptableObject as reference of Component attached to GameObject of Scene or to obtain with `Resources.Load()` ?

Depending on requirements, you may omit 1, 2, 11, 12 of the following flow, and may not be exchanging data with View and may be closed after UseCase.

![flow_master_retrieve_normal](https://user-images.githubusercontent.com/838945/41459486-b44256d4-70c4-11e8-8a0a-3d075c0d4664.jpg)

1. Execute Presenter's method to acquire master data
1. Execute the UseCase master data acquisition method for handling master data
1. Execute the master data acquisition method of the Repository that controls the transfer of master data
1. Execute master data acquisition method of DataStore that can interact with game data
1. Access to deserialized Entity
1. Obtain an instance of Entity
1. Return the instance built by 6.
1. Pass the instances of Entity returned by 7. to the Translator's conversion method (as implemented in UseCase)
1. Construct an instance of Model based on the passed instance of Entity
1. An instance of Model is constructed by a constructor etc.
1. Return an instance of the constructed Model
1. Draw using the passed Model

In addition, when exchanging only primitive values ​​(data that does not need to be structured), it is also possible to exchange values ​​directly without building a Model as shown below.

However, in this case, changes in Entity will directly affect the View.

As a result, the Presentation layer becomes weak against the change of the Data layer, so let's implement it after understanding the danger.

![flow_master_retrieve_lite](https://user-images.githubusercontent.com/838945/41459511-c015228e-70c4-11e8-86fe-358d7b1d6be0.jpg)

1. Execute Presenter's method to acquire master data
1. Execute the UseCase master data acquisition method for handling master data
1. Execute the master data acquisition method of the Repository that controls the transfer of master data
1. Execute master data acquisition method of DataStore that can interact with game data
1. Access to deserialized Entity
1. Obtain an instance of Entity
1. Return the instance built by 6.
1. Extract necessary primitive data from Entity instances obtained in 7.
1. Return the extracted primitive data
1. Draw with primitive data passed
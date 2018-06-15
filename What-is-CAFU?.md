# What is CAFU?

CAFU is an architectural framework implementing Clean Architecture for Unity.
It is abbreviation for Clean Architecture For Unity and it reads "Ka Fu".
Based on the interpretation of the author [@monry](https://github.com/monry), I declare the interfaces and classes necessary to realize Clean Architecture on Unity.

# Layer definition

CAFU defines the following layers based on the rules of Clean Architecture.

## Presentation / View

It is a layer for **doing processing which directly interacts with the user such as visual control and input event processing**.
As the main responsibility, when an event occurs, notify Presenter of that fact or draw a Model etc. according to the drawing instruction notified from Presenter.
Ideally, you should not know about other views than child elements.

### responsibility

* Drawing elements to be displayed on the screen etc.
    * Example: Subscribe to a stream in which the number of seconds is notified when the time advances one second, and draw Sprite corresponding to the current number of seconds on the screen
* Processing input from users
    * Example: When a tap event occurs for the close button, it calls the Presenter's close button tap method
* Generation and destruction of structurally close elements
    * Example: Instantiate items that become child elements of the list at initialization


### Interest

* Presenter
    * Notify event occurrence
    * Receive a stream that is notified of Model and primitive values
* Model
    * Acquire via Presenter as a collection of data related to drawing

## Presentation / Presenter

This is a layer for **connecting View and UseCase**.
We will bridge the execution of the method of UseCase which should be used by receiving the instruction from View.
In addition, we will also receive a stream informed of Model etc. from UseCase and bridge the view so that View can subscribe.

### responsibility

* Determine and use the UseCase to call for any event
    * Example: Close button Call up the method that closes the screen of UseCase which controls the screen transition with respect to the invocation of the tap method
* Expose the stream brought by UseCase as public method property
    * Example: Expose the stream notifying the elapsed time provided by the time management UseCase every second for the stream as a stream in which the number of seconds is notified when the time advances one second

### Interest

* UseCase
    * Execute the method of UseCase necessary for processing instructions from View

## Domain / UseCase

It is a layer for **describing business logic**.

In response to instructions from Presenter, calculations are performed according to the requirements of the application, and the model held as a state is operated.
Also responsible for requesting data acquisition from Presenter, it converts Entity received from Repository into Model via Translator and returns it.
It is a place to implement as the foundation of the product and it is vital to narrow down appropriately the responsibilities given to the class itself according to the principle of single responsibility.

### responsibility

* Perform necessary calculations according to instructions from Presenter
    * Example: Initialize the time management model with the initial value of 30 seconds for the call to start the countdown timer of 30 seconds and subtract the difference seconds per frame
* By a command from Presenter, return a stream, Model, etc. that constructs and notifies a Model etc for use in the View layer
    * Example: Return an instance of Model with ReactiveProperty to notify the number of seconds of countdown timer

### Interest

* Model
    * Reflect processing result for use in View
* Repository
    * Call a method to acquire and set the Entity
* Translator
    * Convert Entity obtained from Repository to Model, convert Model to Entity, and pass it to Repository for setting

## Domain / Model

It is a layer for **handling data affecting drawing**.
If the View receives a model that has a stream (ReactiveProperty, etc.) that informs you of the value change as a property through the Presenter, you can receive the updating by UseCase on the View side while keeping the join sparse.
As far as fundamentalism is concerned, View should not directly touch an instance of Model, but if you do it strictly here, the number of Presenter's methods will be tremendously enormous, so I assume that it is acceptable as the author think.
It is worth noting that rewriting the value of Model is the role of UseCase, so it is a safe design not to directly operate View.

### responsibility

* Provide properties to hold processing result of UseCase
* Provide IObservable for monitoring changes in View
    * ReactiveProperty is useful

### Interest

None.

## Domain / Translator

This is a layer for **converting Model and Entity to each other**.
Receive a command from UseCase, build an instance of Model or Entity.
It is a layer installed so as not to modify the UseCase layer with respect to change of external data.

### responsibility

* Convert Model to Entity
* Convert Entity to Model

### Interest

* Model
    * Construct a Model based on zero or more Entities and primitive values
* Entity
    * Construct Entity based on 0 or more Model or primitive value

## Domain / Repository

It is a layer that bridges between UseCase and DataStore.
It is annoying whether or not to belong to which layer, but since there are not a lot of judgment processing etc. related to business logic, I belong to the Domain layer.
There may be just an interface-like Repository that only interacts with a single DataStore, and there may be Repositories that interact with multiple DataStores depending on the situation.

### responsibility

* Get Entity from DataStore
    * It does not know what kind of means DataStore is acquiring
* Store Entity in DataStore
    * Does not know what kind of means DataStore stores

### Interest

* DataStore
    * Handle multiple DataStore while switching according to conditions
    * Example: "Query the local storage DataStore and use it if there is a cache and retrieve it from WebAPI DataStore if it is not cached"

## Data / Entity

This layer is for **structuring and managing data outside the game**.
Stored in this layer is data provided by any external data such as local storage · Web API · object storage · mBaaS database.
The Entity layer is not a direct interface with external services that hold external data.
It is a layer for expressing the structure of external data to the last, and the DataStore layer which will be described later is in charge of interaction with the external system.

### responsibility

* Structure and manage the data handled by the external system

### Interest

None.

## Data / Entity

It is a layer that acquires data from an external system, constructs an instance of Entity, and stores and persists an instance of Entity in an external system.
I know how to talk to the external system and it is the only layer that connects the world in the product and the outside world.

### responsibility

* Interact with external systems, construct instances of Entity, and persist instances of Entity
    * Example: Deserialize a string in JSON format obtained from the server to an instance of Entity
    * Example: Serialize an instance of Entity into a JSON format string and store it in local storage

### Interest

* Entity
    * Configure the data of the external system handled by itself as Entity
    * Example: De-serialize data obtained from WebAPI using `JsonUtility.FromJson<T>()` method
    * Example: Serialize an instance of the Entity class using the `JsonUtility.ToJson()` method

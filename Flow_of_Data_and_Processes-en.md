# Data, Process flow

Consider the flow of data and processing with diagrams taken as an example of the implementation assumed at the time of actual development.

## Events

![events](./images/sequence_diagrams/events.png)

### Advance preparation

1. Initialization processing
    * Bind IInitializable with Zenject Installer to fire it
1. UseCase gets Observable to notify the timing of projectile launch from Presenter
1. Presenter gets Observable to notify the timing of bullet shot from View
1. View returns an Observable which fires when clicked
1. UseCase subscribes to the returned Observable and creates a bullet shooting method as a process on OnNext

### Actual processing

1. Screen tapped
1. OnNext message flows to Observable for click notification of View
1. Subscribed Observer.OnNext is executed in preparation
1. Bullet shot process called
1. UseCase instructs Presenter a bullet description
1. Presenter instructs View to bullet drawing
1. Bullets are rendered

## Render server error in error dialog

![render server errors](./images/sequence_diagrams/render_server_errors.png)

### Advance preparation

1. Initialization processing
1. Build Presentation Structure
1. Connect Subject to notify communication result with server defined in Injected Entity to Structure's Observer
1. Pass Structure from UseCase to Presenter
1. Pass Structure from Presenter to View
1. Subscribe to Observable in View and register processing at the time of error occurrence

### Actual processing

1. Process activation by some trigger
1. Construct Data Structure for server query
1. Connect Structure's Observable to Entity's Subject
1. Pass Structure from UseCase to Repository
1. Pass Structure from Repository to DataStore
1. Query the server from the DataStore
1. The server returns an error
1. An OnError message flows to Observer of Structure
1. A message flows to OnError which has already been subscribed in preparation
1. An error dialog is rendered
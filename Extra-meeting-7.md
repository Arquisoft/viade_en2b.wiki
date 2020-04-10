# Minutes Extra Meeting 07

- Date:           10/04/2020 
- Time:           17:17
- Duration:       1 hour 30 minutes
- Note taker:     Andrés García Celis

## Attendees

- Fernando Sáenz de Santa María Modroño
- Clara Miranda García
- Alejandro Matas Sánchez
- Violeta Ruiz Martínez
- Andrés García Celis
- Guillermo Fernández-Campoamor Fernández
- Miguel Rodríguez Huerta

### Topics discussed

#### Travis warnings

The team decided to ignore (at least for now) the warnings that were passed as errors when building in Travis, because there were parts of the code that were being passed as warnings when they were not.

#### Sharing of routes

As the sharing of routes is still being discussed in the spec, the approach taken is something that may change in the future, but the functionality is almost finished and will be the base of sharing in the application.

#### Documentation

The documentation will have to be polished entirely, mainly the diagrams and some points that were inconclusive in the first version of the documentation.

#### Notifications

More time has to be put into the sending and retrieving of notifications in the POD. As of now, results haven't been fruitful.

#### Recording of routes

We tried to add routes by recording them to practice the presentation and were succesfull in it.

### Tasks assigned

- Miguel: Point 8 of the documentation, pop-up to choose a name for the route when you end the recording, add support for GPX files, alert when you are recording the route, and review tests.
- Guillermo: Point 9 of the documentation, pop-up to share routes, pop-up to choose a name for the route when you end the recording (with Miguel).
- Clara: Add comments and sharing functionalities.
- Violeta: Get the notifications from the POD.
- Fernando: Branding and try to make the map to update in real-time when recording a route.
- Alejandro: Point 10 of the documentation, add the view for the comments.
- Andrés: Add the last tests for the backend, fill all the points in the documentation (expect points 8, 9, 10), add new end-to-end Cucumber tests.

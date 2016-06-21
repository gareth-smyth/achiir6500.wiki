## HTTP API
### Api Endpoints
The HTTP API is exposed on http://localhost:9858 and has the following endpoints  

**GET /programs** -> Returns all the programs in the servers memory.  
**POST /programs** -> Receives a list of Pc900Programs and updates the server with the values.  Also adds any new Pc900Programs. Returns 200 "OK"  
**POST /delete-programs** -> Receives a list of Pc900Programs and deletes the from the server. Returns 200 "OK"  
**POST /Start-program** -> Receives a path param containing a program id.  The selected program is sent to the first program slot in the rework station and then the program is executed.  
**GET /current-run** -> Returns all the data associated with the currently running program.  
**GET /current-run/after-point/** -> Receives a path param with an afterPoint (this id can be seen in the response to this call and /current-run) and returns all points of the current run later than the given point.  This call is not used or tested well.

### API Objects
All communication with the server is is over HTTP using JSON Objects.  The structure of the objects is based on the conversion of the .NET objects to JSON using their public properties - the following objects are most commonly used
* [Pc900Program](https://github.com/gareth-smyth/achiir6500/blob/master/server/Programs/PC900Program.cs)
* [Pc900ProgramStep](https://github.com/gareth-smyth/achiir6500/blob/master/server/Programs/PC900ProgramStep.cs)
* [Pc900ProgramRun](https://github.com/gareth-smyth/achiir6500/blob/master/server/ProgramRun/PC900ProgramRun.cs)
* [Pc900ProgramRunDataPoint](https://github.com/gareth-smyth/achiir6500/blob/master/server/ProgramRun/PC900ProgramRunDataPoint.cs)


## General Code Structure
* **Server.cs** - Main entry point into the application, starts a new AchiIr6500Server using a simple NancyBootstrapper then waits for input then quits.
* **AchiIr6500.cs** - Handles bootstrapping NancyFx, which defers to the single NancyModule, `Controller`.
* **Controller.cs** - Exposes the endpoints for the API, deferring to either the ProgramStorage or ReflowStation
* **IsolatedStorageProgramStorage** - Implementation of program storage which stores the servers programs in the users local storage.
* **InMemoryProgramStorage** - Used in server_test and server_mock for volatile storage of programs.
* **ReflowStation** - Handles communication between the server and the actual rework station.
* **MockReflowStation** - Used in server_mock to allow communication without actual connection to a rework station.
* **Pc900Translator** - Converts the commands issued by the controller into lists of bytes which can be sent to the rework station and provides a delegate which is used to parse the response from the rework station.



## HTTP API
### Api Endpoints
The HTTP API is exposed on http://localhost:9858 and has the following endpoints  

**GET /programs** -> Returns all the programs in the servers memory.  
**POST /programs** -> Receives a list of Pc900Programs and updates the server with the values.  Also adds any new Pc900Programs. Returns 200 "OK"  
**POST /delete-programs** -> Receives a list of Pc900Programs and deletes the from the server. Returns 200 "OK"  
**POST /Start-program** -> Receives a path param containing a program id.  The selected program is sent to the first program slot in the rework station and then the program is executed.  

### API Objects
All communication with the server is is over HTTP using JSON Objects.  The structure of the objects is based on the conversion of the .NET objects to JSON using their public properties - the following objects are most commonly used
* [Pc900Program](https://github.com/gareth-smyth/achiir6500/blob/master/server/PC900Program.cs)
* [Pc900ProgramStep](https://github.com/gareth-smyth/achiir6500/blob/master/server/PC900ProgramStep.cs)
* [Pc900ProgramRun](https://github.com/gareth-smyth/achiir6500/blob/master/server/PC900ProgramRun.cs) **NOT IMPLEMENTED**


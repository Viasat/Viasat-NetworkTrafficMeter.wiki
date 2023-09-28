This wiki page serves to instruct how to use the application's REST API, as well as to document each endpoint's functionality.

# Usage
## Connecting to the web server
By default, the web server runs on address `http://localhost:50000/`. You can change the address in the `webserver.go` file (look for the `router.Run` line). All endpoints listed in this page are executed by appending the endpoint address to the base server URL (that is, the endpoint `/devices` is acessed with the URL `http://localhost:50000/devices`

## Check your list of network interfaces
Make a GET request to `/devices` to get a list of all network interfaces that can be monitored on your machine. The "Description" field is the interface's _name identification_, while the "Name" field is the interface's address. Take note of the interface's address you wish to monitor.   
**Warning:** The addresses contain double backslashes (`\\`). This is to indicate a normal, single backslash, but the API returns the addresses with double backslashes. When setting the desired network interface, you must send the address with **a single backslash!**

## Set the desired network interface
Make a POST request to `/devices`. The request's body must contain an "interface" (case-sensitive) field, and its value should be the desired network interface's address. You can change the interface afterwards using the same endpoint, but you must set it at least once to run the network traffic monitor tool.
If you get a message back from the server saying `Device set`, you're good to go!
## Check your network activity in real time
Connect to the Websocket in the address `ws://localhost:50000/ws` to view your network activity. The websocket outputs the accumulated network activity within the previous second. This lets you view each application's network consumption as well as each subprocess, protocol and host activity associated to it.
## Consult your network activity and consumption statistics
The application stores your network activity in a database every 5 minutes. This database is local and can be only accessed from your machine. It is located in the application's folder and is named `database.db`. You can check for individual applications, subprocesses, protocols and hosts as well as network consumption statistics associated with them using the endpoints below.

# Endpoints
## Devices
This section covers all endpoints related to retrieving and setting network devices.
### GET
* `/devices`
  * Returns a list of all network interfaces available to be monitored on this machine.
  * Path Parameters: None
  * Query Parameters: None
  * On successful request:
    * HTTP Code: 200 OK
    * Response Body: 
```json
[
  {
    "Index": 0,
    "Description": "WAN Miniport (Network Monitor)",
    "Name": "\\Device\\NPF_{1A3E904F-98BA-45C9-BEB9-2F84CDA9F142}"
  }
]
```
  * On failed request:
    * HTTP Code: 404 Not Found
    * Response Body:
```json
{"error": "Unable to retrieve interfaces"}
```

### POST
* `/devices`
  * Set the desired network interface.
  * Body Parameters: 
    *`interface`: `string` -> Network interface's address.
  * On successful request:
    * HTTP Code: 200 OK
    * Response Body: 
```json
{"message": "Device set"}
```
  * On failed request:
    * HTTP Code: 404 Not Found
    * Response Body:
```json
{"error": "Unable to locate device"}
```
```json
{"error": "Unable to retrieve interfaces"}
```



# API Usage
ToMaTo offers an XML-RPC API that can be used to control topologies. The web-frontend also uses this API, so everything that is possible in the web-frontend is also possible via the API. The API even offers somec features like executing commands on openvz devices that are not available in the web-frontend.

Tho API can be used with the client library that can easily be used interactively, scripted, or embedded into another application. 

## The python client library
The client library can be downloaded directly from the source code ([development version](../tree/master/cli), [stable version](../tree/stable/cli)). The client library can either be used as a library to establish a connection to the API or it can be executed directly as a command-line client.

### The command-line client
The command-line client accepts the following parameters:
```
usage: tomato.py [-h] --hostname HOSTNAME [--port PORT] [--ssl]
                 [--username USERNAME] [--password PASSWORD] [--file FILE]
                 [arguments [arguments ...]]
```
The German-Lab ToMaTo API server runs on tomato.german-lab.de on port 8000 and uses SSL so the call should be `tomato.py --hostname master.tomato-lab.org --port 8001 --ssl`

It offers a python shell, where all API functions can be accessed as global functions.

### The python library
The library is contained in the `lib` folder. In order to access the API, a `ServerProxy` object has to be created using the `getConnection` function:
```
from lib import getConnection
api = getConnection(hostname, port, ssl, username, password, client_cert) #username, password and client_cert are all optional, but either username and password or client_cert have to be provided.
print api.account_info()
```

## API documentation
Good examples how to use the API can be obtained from the [test cases](../tree/master/cli/tests). More information about the API can be found in the [APIDocumentation](http://tomato.readthedocs.org/en/latest/backend/tomato/api/).
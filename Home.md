Welcome to the network_calculator wiki!

## ### [REQUIREMENTS]
👍 The calculator should support basic arithmetic operations: addition, subtraction, division, and multiplication.
👍 Upon a request for an operation from the client, the server should perform the specified operation and return the result to the client.
👍Responses received from the server must either contain the correct answer or an error message.
👍The server should have the capability to handle multiple clients concurrently.
👍Implement the solution utilizing a thread pool and individual threads for each client.



## PROTOCOLS
👍Client requests are in the format "ADD 10 20", "DIV 8 4", etc., where the first word indicates the operation type, followed by two numbers required for that operation.
👍 Responses from the server to the client are in text format. A successful response format is "Answer: (result)", while an error message format is "Error (error type)".
👍If the client inputs 'bye' in the terminal window, the connection will be terminated.




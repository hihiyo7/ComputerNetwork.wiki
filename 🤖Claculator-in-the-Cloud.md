 >*Writer: 202235056 GaeunSeo*   

 **Implement Java-based calculators to perform computations over network communication between servers and clients**
   <br/>     

## Requirements
  + #1. The client receives a calculation formula from the user and sends it to the server
  + #2. Server resolves the received formula and returns the result to the client
  + #3. Client-server communication must be implemented in a socket
  + #4. Includes error handling, and outputs appropriate messages for incorrect calculations or communication errors  
   <br/>     
 
## structural diagram
<img src="https://github.com/hihiyo7/ComputerNetwork/assets/112935266/d2e58b6b-b0d4-467e-9a63-cb664f19ddc0" width="80%" height="60%" title="px(픽셀) 크기 설정" alt="serverClient"></img>

- Create Socket Object
> Create a client socket to connect to the server (server IP address, server port number)
- Create a ServerSocket object
> Create a server socket to wait for the client to connect
- Client
> receiving mathematical formula from the user, communicating with the server, handling errors in responses from the server
- Server 
> receives communication from clients, resolves calculations and sends results or error messages to clients
- QUIT
> • The client uses QUIT messages to terminate communication with the server, and the server provides a response   
   <br/> 

## Protocol 
 - **Request format message from client to server**
   - The client sends the mathematical operation to the server in the form of "OPERATOR OPERAND1 OPERAND2"
     - OPERATOR: String representing the mathematical operators (ADD, MIN, MUL, DIV)
     - OPERAND1 & OPERAND2: numeric value representing operand   
       > ex) ADD 10 20, MIN 50 10, MUL 5 6, DIV 25 5
 - **Server to Client Response Format Message**
   - Type if successful: result format
     - If the server successfully performs the operation, the result is sent back to the client in the form of result
   - Type if failed: Error message
     - If there is an error in the request or an error occurs during calculation, the server sends an error message to the client 
       > (e.g. Error message: too many arguments, Error message: divided by zero, Error message: Invalid numeric values)
 - **Exit Message**
   - The client sends a message in the 'QUIT' format to terminate communication with the server
   - The server terminates the connection with the client and terminates the program (replys to exit in the 'End Program' format)   
   <br/> 

## Source Codes
### Server code
```

```






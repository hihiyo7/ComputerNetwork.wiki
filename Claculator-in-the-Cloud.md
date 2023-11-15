 > *Writer: 202235056 GaeunSeo*   
 > **Implement Java-based calculators to perform computations over network communication between servers and clients**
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




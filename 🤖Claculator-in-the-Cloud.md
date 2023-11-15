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
package GaeunSeo;

import java.io.*;
import java.net.*;
import java.util.StringTokenizer;

public class CalculatorServer {
	public static void main(String[] args) {
        String serverIP = "127.0.0.1"; 
        int serverPort = 1234; 

        try {
            String serverFilePath = "server_info.dat";
          //Save the client's server information as a text file
            try (FileWriter fileWriter = new FileWriter(serverFilePath)) { 
                fileWriter.write(serverIP + "\n");
                fileWriter.write(Integer.toString(serverPort) + "\n");
            }

            ServerSocket serverSocket = new ServerSocket(serverPort);

            System.out.println("200 OK (connection success)");

            while (true) {
                Socket clientSocket = serverSocket.accept();
                System.out.println("Client connected: " + clientSocket); //client connection information

                CalculatorHandler handler = new CalculatorHandler(clientSocket);
                handler.start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

//The role of handling and calculating communications with clients
class CalculatorHandler extends Thread {
    private Socket clientSocket; 

    public CalculatorHandler(Socket socket) {
        this.clientSocket = socket;
    }

    @Override
    public void run() {
        try {
        	//Provide input streams that read data from clients
            BufferedReader FromClient = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
          //Provide an output stream that sends data to the client
            DataOutputStream ToClient = new DataOutputStream(clientSocket.getOutputStream());

            String input;
            while ((input = FromClient.readLine()) != null) {//When a string from the client is not null
                if (input.equalsIgnoreCase("QUIT")) { 
                    System.out.println("End program");
                    ToClient.writeBytes("End program\n"); // transfer to client
                    break;
                }
              //Split string based on blank
                StringTokenizer tokenizer = new StringTokenizer(input);
                String operator = tokenizer.nextToken().toUpperCase();

                int operandCount = tokenizer.countTokens();
                if (operandCount > 2) { //Error message if there are more than 3 operands
                    System.out.println("Incorrect: too many arguments\n");
                    ToClient.writeBytes("Error message: too many arguments\n");
                    continue;
                }

                double operand1 = Double.parseDouble(tokenizer.nextToken());
                double operand2 = Double.parseDouble(tokenizer.nextToken());
                double result = 0.0;


                switch (operator) { //Do math
                    case "ADD":
                        result = operand1 + operand2;
                        System.out.println(operand1 + " + " + operand2 + " = " + result + "\n");
                        break;
                    case "MIN":
                        result = operand1 - operand2;
                        System.out.println(operand1 + " - " + operand2 + " = " + result + "\n");
                        break;
                    case "MUL":
                        result = operand1 * operand2;
                        System.out.println(operand1 + " * " + operand2 + " = " + result + "\n");
                        break;
                    case "DIV":
                        if (operand2 == 0) { //Send an error message if the second operator is 0
                            System.out.println("Incorrect: divided by zero\n");
                            ToClient.writeBytes("Error message: divided by zero\n");
                            continue;
                        }
                        result = operand1 / operand2;
                        System.out.println(operand1 + " / " + operand2 + " = " + result + "\n");
                        break;
                    default:
                        System.out.println("Incorrect: Invalid numeric values\n");
                    	ToClient.writeBytes("Error message: Invalid numeric values\n");
                        continue;
                }

                ToClient.writeBytes(result + "\n"); //Send results to clients
            }

            // Close the client socket
            clientSocket.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

}
```
   <br/> 

### Client code   

```
package GaeunSeo;

import java.io.*;
import java.net.*;

public class CalculatorClient {
    public static void main(String[] args) {
        String serverIP;
        int serverPort;

        String serverFilePath = "server_info.dat";
        try {
        	//Read settings file (file specified in serverFilePath)
            BufferedReader br = new BufferedReader(new FileReader(serverFilePath));

            serverIP = br.readLine();
            serverPort = Integer.parseInt(br.readLine()); ///Convert to integer and save

            br.close();
            
        } catch (IOException e) {//Set up if you get an error reading the file
            serverIP = "localhost";
            serverPort = 1234;
        }

        try {
        	// Create a client socket, connect to a serve
            Socket clientSocket = new Socket(serverIP, serverPort);
            // Role of reading user input from console
            BufferedReader FromUser = new BufferedReader(new InputStreamReader(System.in));
            // Client sends data to server
            DataOutputStream ToServer = new DataOutputStream(clientSocket.getOutputStream());
            // Role of reading data from the server through the client socket
            BufferedReader FromServer = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));

            while (true) {
                System.out.print("Enter Calculation formula: ");
                String input = FromUser.readLine();//Save user-populated formula
                ToServer.writeBytes(input + "\n");//Send user-populated formula to server via client socket

                String output = FromServer.readLine();//Response from server through client socket
                System.out.println("Answer: " + output + "\n");

                if (input.equalsIgnoreCase("QUIT")) { // Ignore the case
                    break;
                }
            }

            // Close the client socket
            clientSocket.close();
            
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```   
  <br/>   

### Output Screen Shots
> Server   

<img src="https://github.com/hihiyo7/ComputerNetwork/assets/112935266/7c908fe8-5e38-4846-9408-0ddb303c2bf1" width="60%" height="40%" title="px(픽셀) 크기 설정" alt="ServerOutput"></img>   

> Client   

<img src="https://github.com/hihiyo7/ComputerNetwork/assets/112935266/bfe8aea5-6369-4391-bd19-c42296b959e8" width="60%" height="40%" title="px(픽셀) 크기 설정" alt="ServerOutput"></img>   


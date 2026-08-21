## **Lab Assignment - 1**

---

### **Name:** Kunal Patel
### **Roll No.:** 23115052

---

**Aim:** Implement concurrent echo client-server application in java.

**Theory:** TCP (Transmission Control Protocol) is one of the core protocols that lets applications talk to each other reliably over a network. Instead of just firing off packets and hoping for the best, TCP first sets up a proper connection between the client and server, and keeps that connection alive for as long as the two sides need to exchange data. Once the connection is up, TCP breaks the data into smaller packets, sends them across, and makes sure they all arrive in order and without corruption — retransmitting anything that gets lost along the way. This is what makes it well suited for something like an echo server, where every message a client sends needs to come back exactly as it was sent, without any data getting dropped or garbled in transit.

**Code:** We make two files.

---

**TcpServer.java**
```java
import java.io.*;
import java.net.*;

public class TcpServer {
    public static void main(String[] args) throws Exception {
        try (ServerSocket ss = new ServerSocket(8088)) {
            System.out.println("Server is ready!");
            boolean keepRunning = true;
            while (keepRunning) {
                try (Socket ls = ss.accept()) {
                    BufferedReader br = new BufferedReader(new InputStreamReader(ls.getInputStream()));
                    BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(ls.getOutputStream()));
                    System.out.println("Local port: " + ls.getLocalPort());
                    System.out.println("Client port: " + ls.getPort());
                    System.out.println("Client connected: " + ls.getRemoteSocketAddress());
                    String line;
                    while ((line = br.readLine()) != null) {
                        if ("exit".equalsIgnoreCase(line.trim())) {
                            bw.write("Goodbye\n");
                            bw.flush();
                            keepRunning = false;
                            break;
                        }
                        System.out.println("Received from client: " + line);
                        bw.write(line + "\n");
                        bw.flush();
                    }
                    System.out.println("Connection closed.");
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

**Server Output:** <br>
<img src="lab1_server.png" alt="Lab 1 Server Output" style="border: 2px solid black;"/>

---

**TcpCient.java**
```java
import java.net.*;
import java.io.*;

public class TcpClient {
    public static void main(String[] args) {
        try (Socket cs = new Socket("localhost", 8088)) {
            System.out.println("Client is ready!");
            System.out.println("Local port: " + cs.getLocalPort() + "; Server port: " + cs.getPort());
            System.out.println("Local socket: " + cs);
            BufferedReader userIn = new BufferedReader(new InputStreamReader(System.in));
            BufferedWriter out = new BufferedWriter(new OutputStreamWriter(cs.getOutputStream()));
            BufferedReader in = new BufferedReader(new InputStreamReader(cs.getInputStream()));
            System.out.println("Connected. Type messages; type 'exit' to quit.");
            String msg;
            while ((msg = userIn.readLine()) != null) {
                out.write(msg);
                out.newLine();
                out.flush();
                if ("exit".equalsIgnoreCase(msg.trim())) {
                    System.out.println("Disconnected.");
                    break;
                }
                String reply = in.readLine();
                System.out.println("Received from server: " + reply);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

**Client Output:** <br>
<img src="lab1_client.png" alt="Lab 1 Client Output" style="border: 2px solid black;"/>

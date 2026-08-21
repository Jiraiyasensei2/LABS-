## **Lab Assignment - 2**

---

### **Name:** Kunal Patel
### **Roll No.:** 23115052

---

**Aim:** Implement a Distributed Chat Server using TCP Sockets in Java.

**Theory:** This assignment builds a small distributed chat system out of three Java files. `ChatGUI.java` handles the actual chat window using Java AWT/Swing — a text area to show the conversation, an input box, and a send button. Both the server and the client end up reusing this same GUI class instead of duplicating window code. `ServerApp.java` runs the server side: it opens a `ServerSocket`, and every time a new client connects, it spins up a separate thread to handle that connection so multiple clients can chat at once without blocking each other. It then hands that connection off to a `ChatGUI` window. `ClientApp.java` is the client side — it asks the user for their name, connects to the server on `localhost`, sends the name across, and opens its own `ChatGUI` window to start chatting. Together these three files give a working, if minimal, multi-client chat setup over plain TCP sockets.

**Code:** We make three files.

---

**ChatGUI.java**
```java
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.net.*;
import javax.swing.*;

public class ChatGUI extends JFrame implements ActionListener {
    private BufferedReader br;
    private BufferedWriter bw;
    private Socket s;
    private String title;
    private JTextArea ta1, ta2;
    private JButton btn;
    private JScrollPane sp1, sp2;
    private volatile boolean running = true;
    private Thread readerThread;

    ChatGUI(Socket s, String title) {
        this.s = s;
        this.title = title;
        setTitle("Messenger: " + title);
        setSize(400, 250);
        setLayout(new FlowLayout());
        setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);

        ta1 = new JTextArea(10, 30);
        ta1.setEditable(false);
        ta2 = new JTextArea(2, 20);
        ta2.getInputMap(JComponent.WHEN_FOCUSED)
                .put(KeyStroke.getKeyStroke("ENTER"), "sendMessage");
        ta2.getActionMap().put("sendMessage", new AbstractAction() {
            @Override
            public void actionPerformed(ActionEvent e) {
                sendMessage();
            }
        });
        ta2.getInputMap(JComponent.WHEN_FOCUSED)
                .put(KeyStroke.getKeyStroke("shift ENTER"), "insert-break");

        btn = new JButton("Send");
        btn.addActionListener(this);

        sp1 = new JScrollPane(ta1);
        sp2 = new JScrollPane(ta2);
        add(sp1);
        add(sp2);
        add(btn);

        addWindowListener(new WindowAdapter() {
            @Override
            public void windowClosing(WindowEvent e) {
                dispose();
                new Thread(ChatGUI.this::closeConnection, "Chat-Close").start();
                // System.exit(0);
            }
        });

        try {
            br = new BufferedReader(new InputStreamReader(s.getInputStream()));
            bw = new BufferedWriter(new OutputStreamWriter(s.getOutputStream()));
        } catch (IOException ioe) {
            ioe.printStackTrace();
            JOptionPane.showMessageDialog(this, "Connection failed: " + ioe.getMessage());
            dispose();
        }
        readerThread = new Thread(this::receiveLoop, "Chat-Reader");
        readerThread.setDaemon(true);
        readerThread.start();
        setVisible(true);
    }

    private void closeConnection() {
        running = false;
        try { if (s != null && !s.isClosed()) s.close(); } catch (IOException ignored) {}
        try { if (br != null) br.close(); } catch (IOException ignored) {}
        try { if (bw != null) bw.close(); } catch (IOException ignored) {}
        if (readerThread != null) readerThread.interrupt();
    }

    private void receiveLoop() {
        try {
            String line;
            while (running && (line = br.readLine()) != null) {
                String msg = title + ": " + line + "\n";
                SwingUtilities.invokeLater(() -> ta1.append(msg));
            }
        } catch (IOException ioe) {
            if (running) ioe.printStackTrace();
        } finally {
            SwingUtilities.invokeLater(() -> {
                closeConnection();
                if (isDisplayable()) dispose();
            });
        }
    }

    private void sendMessage() {
        String msg = ta2.getText().trim();
        if (msg.isEmpty()) { return; }
        ta2.setText("");
        new Thread(() -> {
            try {
                bw.write(msg);
                bw.newLine();
                bw.flush();
                SwingUtilities.invokeLater(() -> ta1.append("Me: " + msg + "\n"));
                if ("exit".equalsIgnoreCase(msg)) {
                    closeConnection();
                    SwingUtilities.invokeLater(ChatGUI.this::dispose);
                }
            } catch (IOException ioe) {
                ioe.printStackTrace();
                closeConnection();
                SwingUtilities.invokeLater(this::dispose);
            }
        }, "Chat-Sender").start();
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        sendMessage();
    }
}
```

---

**ServerApp.java**
```java

import java.io.*;
import java.net.*;
import javax.swing.SwingUtilities;

public class ServerApp {
    public static void main(String[] args) throws Exception {
        try (ServerSocket ss = new ServerSocket(8089)) {
            System.out.println("Server ready...");
            int i = 1;
            while (true) {
                Socket s = ss.accept();
                System.out.println("Connected to client " + i);
                i++;
                new Thread(() -> handleClient(s)).start();
            }
        } catch (IOException ioe) {
            ioe.printStackTrace();
        }
    }

    private static void handleClient(Socket client) {
        try {
            BufferedReader br = new BufferedReader(new InputStreamReader(client.getInputStream()));
            String clientName = br.readLine();
            if (!clientName.isEmpty()) {
                SwingUtilities.invokeLater(() -> new ChatGUI(client, clientName));
            }
        } catch (IOException ioe) {
            ioe.printStackTrace();
        }
    }
}
```

**ServerApp Output:** <br>
<img src="lab2_admin_gui.png" alt="Lab 2 Admin Chat GUI" style="border: 2px solid black;"/>

---

**ClientApp.java**
```java
import java.io.*;
import java.net.Socket;
import javax.swing.SwingUtilities;

public class ClientApp {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Enter your name: ");
        String name = br.readLine();
        Socket s = new Socket("localhost", 8089);
        BufferedWriter out = new BufferedWriter(new OutputStreamWriter(s.getOutputStream()));
        out.write(name);
        out.newLine();
        out.flush();
        SwingUtilities.invokeLater(() -> new ChatGUI(s, "Admin"));
    }
}
```

**ClientApp Output:** <br>
<img src="lab2_client_console.png" alt="Lab 2 Client Console" style="border: 2px solid black;"/>

**Chat GUI Output:** <br>
<img src="lab2_kunal_gui.png" alt="Lab 2 Kunal Chat GUI" style="border: 2px solid black;"/>

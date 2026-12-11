# crypto


Experiment 1: To capture and analyze FTP login packets between a client and server using Wireshark and understand how credentials are transmitted over the network.

Description:
✓ FTP (File Transfer Protocol) is used for transferring files
between client and server.
✓ FTP typically uses port 21 for control commands.
✓ FTP transmits username and password in plaintext, which can
be easily captured.
✓ Wireshark is a packet-sniffing tool used to monitor network

traffic and analyze protocol behavior.
Tools Required:
✓ Kali Linux (Client)
✓ Ubuntu Linux (FTP Server)
✓ Wireshark
✓ FTP client (command line)

Part A — Setup FTP Server on Ubuntu—In Ubuntu VM
1. Start Ubuntu VM.
2. Install FTP server:
sudo apt-get install vsftpd.
3. Start FTP service:
sudo systemctl start vsftpd.
4. Enable service on boot:
sudo systemctl enable vsftpd.
17
If the service is not running..

Sudo ufw allow 21/tcp
5. Create a test user:
sudo adduser ftpuser (password: 12345).


Pass 12345678

Part B — Capture Traffic Using Wireshark on Kali
7. Start Kali VM.
8. Launch Wireshark and select network interface (eth0).
9. Start capture.

User name : kali
Pass : kali



Part C — FTP Client Login
11. Open terminal on Kali: ftp <ubuntu-ip> (example: ftp
192.168.56.105).
12. Enter username: ftpuser.
13. Enter password: 12345.
14. Optionally, execute a command like ls, pwd…
15. Exit FTP: bye.
16. Stop Wireshark capture.



Part D — Analyze Packets
17. Apply display filter: ftp.
18. Locate USER command packet → verify username.
19. Locate PASS command packet → verify password.
20. Check server responses:
• 331 User name okay, need password
• 230 Login successful
18
21. Observe the sequence of authentication packets.

Observations:
• Username and password appear in plaintext in Wireshark.
• FTP packets can be filtered using tcp.port==21 or ftp.
• Server response codes are 331 (password required) and 230
(login successful).
• The login sequence is clearly visible:
1. USER → ftpuser
2. Server → 331
3. PASS → 12345
4. Server → 230



Packet 276: The FTP server sends a 220 banner response to greet the client and identify its software (vsFTPd 3.0.x).
Packet 280: The client sends the USER command with the username "ftpuser123" to begin authentication.
Packet 282: The server replies with a 331 response, acknowledging the username and requesting the password.
Packet 284: The client sends the PASS command with the password "12345" in plaintext.
Packet 286: The server returns a 230 response confirming that the login was successful.
Packet 288: The client issues the SYST command to request the server's operating system type.
Packet 290: The server responds with 215, stating it is a UNIX-type system.
Packet 291: The client sends the FEAT command to ask for the server's supported extended features.
Packet 292: The server begins its 211 response listing the supported features.
Packet 293: The server lists "EPRT" (Extended Port) as a supported feature.
Packet 294: The server lists "PASV" (Passive mode) as a supported feature.
Packet 296: The server lists "REST STREAM" (restart transfers) as a supported feature.
Packet 297: The server lists "SIZE" (file size querying) as a supported feature.
Packet 318: The client issues the PWD (Print Working Directory) command to find its current location on the server.
Packet 319: The server responds with 257, indicating the current directory is "/home/ftpuser1".
Packet 321: The client issues the EPSV command to request an Extended Passive Mode data connection.
Packet 322: The server sends a 229 response confirming Extended Passive Mode and provides the data port to connect to.
Packet 329: The client sends the QUIT command to end the session.
Packet 330: The server replies with a 221 Goodbye response, terminating the control connection.


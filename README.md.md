#### **SSH Protocol Traffic Analysis Using Wireshark**



##### **1. Introduction**



This report presents an analysis of SSH (Secure Shell) network traffic captured using Wireshark.



The objective is to investigate the SSH communication process, understand the TCP connection establishment, examine the SSH key exchange process, analyze user authentication attempts, and identify how the session is successfully established and terminated.



The analysis is based on the provided packet capture screenshots.



##### **2. Capture Overview**



| Field | Observed Value |

|---|---|

| Protocol | SSHv2 |

| Transport Protocol | TCP |

| Source IP | 127.0.0.1 |

| Destination IP | 127.0.0.1 |

| Client Port | 58530 |

| Server Port | 29418 |

| Total Captured Packets | 139 |

| Client Software | OpenSSH 7.6p1 |

| Server Software | OpenSSH 8.3 |

| Network Interface | Loopback (lo) |

##### 

###### **Observation:**



Both the client and server use the loopback address (127.0.0.1), indicating that the SSH communication occurred locally on the same machine rather than between two separate network devices.



The server listens on TCP port 29418 instead of the default SSH port 22.



##### **3. TCP Three-Way Handshake**



The communication begins with a TCP three-way handshake.



The following packets demonstrate the establishment of the TCP connection:



1\. **Packet 1 – SYN:** The client initiates a connection from port 58530 to port 29418.

2\. **Packet 2 – SYN, ACK:** The server responds, acknowledging the client's request and indicating that it is ready to establish the connection.

3\. **Packet 3 – ACK:** The client acknowledges the server's response.



**Result:** The TCP connection is successfully established.



##### **4. SSH Version Identification**



After the TCP connection is established, both sides exchange SSH version identification strings.



\- Client: OpenSSH\_7.6p1 Ubuntu-4ubuntu0.5

\- Server: OpenSSH\_8.3



This exchange identifies the SSH software versions running on both endpoints.

##### 

##### **5. SSH Key Exchange**



The client and server perform the SSH key exchange process to establish secure communication.



The captured packets show the following activities:



\- Key Exchange Init: Both client and server advertise their supported cryptographic algorithms.

\- Elliptic Curve Diffie-Hellman Key Exchange Init: The client initiates the key exchange.

\- Elliptic Curve Diffie-Hellman Key Exchange Reply: The server responds.

\- New Keys: Both endpoints activate the negotiated encryption keys.



###### **Cryptographic Information:**



The packet details identify the negotiated encryption algorithm as:



`aes128-gcm@openssh.com`



This indicates that AES-128-GCM is used for encrypted SSH communication.



##### **6. SSH User Authentication Analysis**



To investigate the authentication process, the following Wireshark display filters were applied:



\- `ssh.message\_code == 50` – User Authentication Request

\- `ssh.message\_code == 51` – User Authentication Failure

\- `ssh.message\_code == 52` – User Authentication Success



###### **6.1 User Authentication Requests (Message Code 50)**



Three authentication requests were identified:



**Packet 24 – Initial Authentication Request**



\- Username: `ws`

\- Service Name: `ssh-connection`

\- Authentication Method: `none`



This request indicates that the client initially attempts to determine which authentication methods are available.



**Packet 27 – Public Key Authentication Request**



\- Username: `ws`

\- Service Name: `ssh-connection`

\- Authentication Method: `publickey`

\- Public Key Algorithm: `ssh-rsa`

\- Have Signature: False



The client sends a public-key authentication request without a signature. This can be used to check whether the server accepts the proposed public key.



**Packet 30 – Signed Public Key Authentication Request**



\- Username: `ws`

\- Service Name: `ssh-connection`

\- Authentication Method: `publickey`

\- Public Key Algorithm: `ssh-rsa`

\- Have Signature: True



The client sends a signed public-key authentication request, providing proof of possession of the corresponding private key.



###### **6.2 Authentication Failure (Message Code 51)**



**Packet 25 – User Authentication Failure**



The server responds with an authentication failure message.



This response follows the initial authentication request using the `none` method.



It indicates that the initial request did not authenticate the user.



###### **6.3 Authentication Success (Message Code 52)**



**Packet 31 – User Authentication Success**



The server responds with an authentication success message.



This confirms that the client successfully authenticated using the public-key authentication process.



**Authentication Result:**



The authentication sequence indicates an initial unsuccessful attempt followed by successful public-key authentication.



##### **7. SSH Encrypted Communication**



After successful authentication, the client and server begin exchanging encrypted SSH channel data.



The captured traffic includes:



\- Channel Open

\- Channel Open Confirmation

\- Channel Data

\- Channel Success

\- Window Adjust

\- Channel EOF

\- Channel Close



The Wireshark packet details show encrypted SSH packets, meaning that the actual application data is protected by the negotiated encryption algorithm.



Although Wireshark can identify SSH message types and packet lengths, the encrypted application contents cannot be interpreted from the packet list alone without the appropriate decryption information.



##### **8. SSH Session Termination**



At the end of the communication, the following events are observed:



1\. The client sends a Channel EOF message, indicating that it has finished sending data.

2\. The SSH channel is closed.

3\. Both sides exchange SSH Disconnect messages.

4\. TCP connection termination begins using FIN, ACK packets.

5\. The final TCP ACK acknowledges the connection termination.



**Result:** The SSH session is closed successfully, followed by the termination of the underlying TCP connection.



##### **9. Security Observations**



The analysis reveals the following observations:



1\. SSHv2 is used to provide secure remote communication.

2\. The connection uses encrypted communication after the key exchange process.

3\. The initial authentication attempt using the `none` method fails.

4\. Public-key authentication is subsequently used successfully.

5\. The client and server communicate through the loopback interface.

6\. The SSH server uses a non-default TCP port (29418).



###### **Important Note:**



The observed authentication failure is part of the normal authentication negotiation process in this capture. It does not, by itself, indicate a brute-force attack or malicious activity.



##### **10. Conclusion**



The Wireshark analysis demonstrates a complete SSHv2 communication session, beginning with TCP connection establishment and SSH version identification, followed by cryptographic key exchange and user authentication.



The authentication process includes an initial failed attempt using the `none` method, followed by public-key authentication and a successful authentication response.



After authentication, encrypted SSH channel communication takes place, and the session is eventually terminated through SSH channel closure and TCP connection termination.



Overall, the captured traffic demonstrates a successfully established and terminated SSH session using public-key authentication and AES-128-GCM encryption.


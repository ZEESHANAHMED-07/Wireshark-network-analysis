## Network Traffic Analysis Report

### Packet Capturing
Packet capturing is the process of intercepting and recording data packets 
as they travel across a network. It allows security professionals to analyze 
network behavior, troubleshoot issues, and identify potential security threats.

### Why Wireshark
Wireshark is a widely used network protocol analyzer that provides detailed 
visibility into network traffic. It allows inspection of packet headers, 
protocol interactions, and communication flows in real time.

### Protocols Observed
- **TCP (Transmission Control Protocol):**  
  Used for reliable communication and session establishment. TCP three-way 
  handshakes were observed using SYN and SYN-ACK packets.

- **DNS (Domain Name System):**  
  DNS queries and responses were captured, showing how domain names are resolved 
  to IP addresses before communication begins.

- **HTTP/HTTPS:**  
  Web traffic was observed using ports 80 and 443. HTTPS traffic was encrypted, 
  but TLS handshake metadata such as server name indication (SNI) was visible.

- **ICMP:**  
  ICMP echo requests and replies were generated using the ping command to test 
  connectivity and observe network response times.

### Insights Gained
- Understood how TCP connections are initiated and maintained
- Learned how DNS plays a critical role in web communication
- Observed the difference between encrypted and unencrypted traffic
- Gained exposure to real-world network behavior including retransmissions

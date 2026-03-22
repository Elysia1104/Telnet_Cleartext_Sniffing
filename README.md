# Telnet_Cleartext_Sniffing
Used Wireshark to perform packet analysis on a Telnet session. Demonstrated the vulnerability of unencrypted protocols by intercepting login credentials (msfadmin:msfadmin) in cleartext using TCP Stream reconstruction.
## Network Traffic Analysis (Wireshark)
> **Objective:** Demonstrate the security risks of unencrypted protocols by intercepting sensitive data in transit.

### Protocol Sniffing: Telnet Cleartext Leak
While monitoring the network interface (`eth0`) with **Wireshark**, I initiated a Telnet session to the Metasploitable 2 target. Because Telnet does not use encryption, all keystrokes are sent in "Cleartext."

* **Method:** Reconstructed the communication using **TCP Stream Analysis**.
* **Finding:** Successfully intercepted the login credentials (`msfadmin:msfadmin`) and subsequent system commands in plain text.
* **Risk Assessment:** This exercise highlights the critical need for encrypted protocols like **SSH**, which prevent "Man-in-the-Middle" (MITM) credential harvesting.

### Proof of Concept: Packet Inspection


![Telnet_Cleartext_Sniffing](https://github.com/user-attachments/assets/1b916bf4-8ce9-4e60-836f-822ea6796203)

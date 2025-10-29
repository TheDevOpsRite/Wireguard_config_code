# WireGuard VPN Setup Guide (Ubuntu)
WireGuard is a modern, secure, and fast VPN protocol that runs in the Linux kernel. This guide walks you through setting up a WireGuard server and client, step-by-step, along with explanations and expected outputs.

## 📌 Prerequisites
- Ubuntu or similar 
server (20.04 or later recommended)
- Root or sudo access to the server
- WireGuard on client machine for client-config (e.g., Windows/Linux)
---


# server config file 

[Interface]
Address = 10.20.XX.X/24 (Do not use real public ip of the server)
ListenPort = 51820  (Default Port/Can change it for security)
PrivateKey = <server_private_key>

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT
PostUp = iptables -t nat -A POSTROUTING -o NETWORK_INTERFACE_NAME -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -o NETWORK_INTERFACE_NAME -j MASQUERADE


[Peer]
PublicKey = <user1_public_key>
AllowedIPs = 10.20.XX.X/32    (Must be same  in the client config file - 10.20.XX.X)



# Client config file 
[Interface]
PrivateKey = <user1_private_key> # private key of user
Address = 10.20.XX.X/32           (address assigned to the client )
DNS = 1.1.1.1

[Peer]
PublicKey = <server_public_key>
Endpoint = <server_public_ip>:51820 (Here public ip of the server is 140.245.18.178 )
AllowedIPs = 10.20.10.0/24         ( traffic subnet , tell the VPN to route the specific traffic through VPN.)
PersistentKeepalive = 25

Important Note: PLEASE  CONFIRM YOU ARE USING THE CORRECT KEY PAIR . I REQUEST YOU TO PLEASE DOUBLE CHECK , TRIPLE CHECK YOUR KEYS , IF CONFUSED THEN GENERATE NEW ONE AND USE .


Note: If you are facing erros in setting it up , Please drop your comment in the comment box of the respective video. 
Thanks.


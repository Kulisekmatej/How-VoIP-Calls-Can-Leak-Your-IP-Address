# How-VoIP-Calls-Can-Leak-Your-IP-Address

Overview

This project demonstrates how peer-to-peer (P2P) voice and video calls can unintentionally expose users' IP addresses through the STUN (Session Traversal Utilities for NAT) protocol. Using Wireshark packet analysis, I capture and analyze STUN Binding Responses to extract IP addresses revealed during calls on popular messaging platforms.

Disclaimer: This research is conducted for educational and defensive security purposes only. The goal is to raise awareness about privacy risks in VoIP communications and help users protect themselves. Never use this information to track, harass, or target anyone.

Background — What is STUN?

When two devices want to establish a direct voice/video call, they need to discover each other's public IP addresses to create a peer-to-peer connection. This is done through the STUN protocol (defined in RFC 5389).

The process works as follows:

Your device sends a STUN Binding Request to a STUN server

The STUN server responds with a Binding Response containing your public IP address

This IP is shared with the other caller to establish a direct P2P connection

Both parties now know each other's real IP addresses

This is by design — it's how P2P calling works. But it also means that anyone who captures network traffic during a call can extract IP addresses of all participants.

Affected vs. Unaffected Platforms

WhatsApp and Telegram are vulnerable and Discord is Unaffected and Signal Partial vulnerable.

Methodology

Requirements

Wireshark (latest version)

Active Wi-Fi or Ethernet connection

A test call with a consenting participant

Steps to Reproduce

Open Wireshark and select your active network interface (Wi-Fi or Ethernet)

Start packet capture before initiating the call

Make a voice or video call on the target platform (e.g., WhatsApp)

Apply the STUN display filter in Wireshark:

stun && stun.type == 0x0101

stun — filters for STUN protocol packets only

stun.type == 0x0101 — filters for Binding Success Response (the response that contains IP addresses)

Inspect the STUN attributes — look for the mapped address field:

stun.att.ipv4

This field contains the public IP address of the remote caller.

Stop the capture and analyze the results

Understanding the Filter

FilterPurposestunShow only STUN protocol trafficstun.type == 0x0101Binding Success Response — contains the IP mappingstun.att.ipv4The actual IPv4 address revealed in the responsestun.att.ipv6IPv6 address (if applicable)

Example Output

After applying the filter, you will see packets containing:

Session Traversal Utilities for NAT

Message Type: 0x0101 (Binding Success Response)

Attributes:

XOR-MAPPED-ADDRESS: <remote caller's public IP>:<port>

How to Protect Yourself

If you are concerned about IP leaks during calls:

Use a VPN — Routes your traffic through a VPN server, hiding your real IP address from the other caller

Telegram: Go to Settings → Privacy and Security → Calls → Peer-to-Peer and set to "Never" or "My Contacts" — this forces relay mode

WhatsApp: Enable Settings → Privacy → Advanced → Protect IP address in calls — this routes calls through WhatsApp relay servers

Prefer platforms with relay architecture — Discord, Zoom, and Google Meet route traffic through their servers by default

Technical Details

Protocol Stack

[Ethernet] → [IP] → [UDP] → [STUN]

STUN operates over UDP (typically port 3478 or 19302 for Google STUN servers). During a call, multiple STUN transactions occur as both endpoints perform NAT traversal to establish the optimal connection path.

Relevant RFCs

RFC 5389 — STUN Protocol

RFC 8445 — ICE (Interactive Connectivity Establishment)

RFC 3711 — SRTP (Secure Real-time Transport Protocol)

Legal & Ethical Notice

This research was conducted on my own network with consenting participants

Intercepting network traffic of others without consent is illegal in most jurisdictions

This project is intended for security awareness and education

Always follow responsible disclosure practices

Author

Matěj Kulíšek — IT Student & Aspiring Security Researcher

Portfolio: [https://kulisekmatej.github.io/]

GitHub: [github.com/Kulisekmatej]

Certifications: CCNA 1, CompTIA Security+

References

Wireshark STUN Display Filter Reference

RFC 5389 — Session Traversal Utilities for NAT

WebRTC IP Leak Explained

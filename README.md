# MITAOE Hybrid Secure Network Architecture  
> Hybrid Secure Network Architecture Design for MITAOE (Cisco VIP 2025)

---

## Project Overview  
This project presents a secure hybrid network architecture design for MIT Academy of Engineering (MITAOE). The objective was to analyze the existing campus network, identify security risks and weak points, and redesign the infrastructure using segmentation, secure remote access, firewall policies, and access control mechanisms.

The prototype was implemented and simulated using Cisco Packet Tracer.
<img width="749" height="511" alt="image" src="https://github.com/user-attachments/assets/c78b0f89-530e-4304-bc9f-e06435affa3a" />

---

## Existing Campus Network  
- 250 Mbps leased line (Gazon ISP)  
- SonicWall Firewall (basic filtering)  
- Around 300 LAN nodes  
- Campus-wide Wi-Fi (Cisco Controller & Access Points)  
- ERP, Moodle, and Email services  
- Time-based hostel internet access  

---

## Identified Security Risks  
- Flat network allowing lateral movement  
- Weak Wi-Fi authentication (MAC-based)  
- Exposure risk to internal servers  
- Phishing & credential misuse  
- ARP spoofing, DHCP rogue attacks  
- DDoS and perimeter attacks  
- Torrenting and misuse of bandwidth  

---

## Proposed Secure Hybrid Architecture  
<img width="1076" height="768" alt="image" src="https://github.com/user-attachments/assets/9669e895-3378-482d-87a1-7cd7e98a0e22" />

### Internet Entry  
- SonicWall Next-Gen Firewall (NGFW)  
- IDS/IPS enabled  
- URL filtering  
- Rate limiting for DDoS mitigation  

### Network Segmentation (VLAN Design)  
- ADMIN VLAN  
- FACULTY VLAN  
- STUDENT VLAN  
- LAB VLAN  
- GUEST VLAN  
- SERVER VLAN  
- DMZ  

ACLs enforce strict communication rules between VLANs.

---

## Secure Remote Access Model  

### Faculty (Remote)  
- VPN Access (MFA Enabled)  
- Faculty-VPN Subnet  
- Access to ERP, Moodle, File Shares  
- Lab access only through Jump Host  

### Students (Remote)  
- Identity-Aware Proxy (IAP)  
- SSO + MFA authentication  
- Access only to ERP, Moodle, Library  
- No direct access to internal server networks  

---

## Secure Wi-Fi Architecture  
- WPA3-Enterprise  
- RADIUS Authentication  
- Separate SSIDs:
  - Faculty SSID  
  - Student SSID  
  - Guest SSID  
- Guest VLAN = Internet Only  
- DHCP Snooping & Dynamic ARP Inspection enabled  

---

## Security Controls Implemented  
- VLAN Segmentation  
- ACL Enforcement  
- Port Security  
- BPDU Guard & Root Guard  
- DHCP Snooping  
- Dynamic ARP Inspection (DAI)  
- MFA for remote access  
- DNS Filtering  
- Web Access Policy (Time-based & Category-based filtering)  
- VPN Port Restrictions  
- Logging & Monitoring (Syslog/SIEM concept)  

---

## Web Access Policy  

### Faculty  
- Full academic access  
- Streaming allowed for teaching  
- VPN + MFA mandatory  

### Students  

**Class Hours (Mon–Fri 8:30–4:30):**  
- Allowed: ERP, Moodle, Education sites  
- Blocked: Streaming, Gaming, Social Media  

**Non-Class Hours:**  
- Social & Streaming allowed  
- Torrents & illegal sites always blocked  

### Guest  
- Internet only  
- No internal access  

---

## Key Advantages  
- Secure hybrid access model  
- Zero-trust based student access  
- Internal servers never exposed directly  
- Reduced lateral movement risk  
- Cost-effective (uses existing infrastructure)  
- Scalable and modular design  

---

## Limitations  
- VPN performance overhead  
- Proxy dependency for student access  
- Monitoring requires dedicated IT staff  
- Backup ISP bandwidth limitations  

---

## Conclusion  
This project demonstrates a secure, segmented, and scalable hybrid network architecture for MITAOE. By integrating VPN, Identity-Aware Proxy, VLAN segmentation, MFA, firewall controls, and policy-based filtering, the design significantly reduces attack surface while maintaining usability for faculty and students.

---

## 👩‍💻 Author  
**Shinde Vaishnavi Vinod**  
Electronics Engineering  
MIT Academy of Engineering  
Cisco VIP 2025 – Cybersecurity Project  

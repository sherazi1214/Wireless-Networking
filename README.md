# Wireless-Networking

**English:**
Wireless networking means connecting devices (laptops, phones, IoT, etc.) without cables using radio frequencies (Wi-Fi). It provides mobility and flexibility but is more vulnerable to security risks compared to wired networks.

**Urdu:**
Wireless networking ka matlab hai devices ko bina cable ke radio signals se connect karna (jaise Wi-Fi). Ye easy aur flexible hai lekin wired network se zyada hacking ke liye vulnerable hota hai.

### Wireless Networking Configuration

**English:**
When setting up Wi-Fi, configuration involves:

SSID (Service Set Identifier): Wi-Fi network name.

Authentication Mode: Open, WPA2, WPA3.

Encryption: AES or TKIP.

Channel & Frequency: 2.4 GHz vs 5 GHz.

Access Control: MAC filtering, VLANs.

**Urdu:**
Wireless configuration me hum set karte hain:

SSID (network ka naam)

Authentication (WPA2/WPA3)

Encryption (AES/TKIP)

Channel frequency (2.4GHz ya 5GHz)

Access control jaise MAC filtering

### IEEE Standards for Wi-Fi

**English:**
The IEEE (Institute of Electrical and Electronics Engineers) defines standards for Wi-Fi under 802.11 family.

802.11a: 5 GHz, up to 54 Mbps

802.11b: 2.4 GHz, up to 11 Mbps

802.11g: 2.4 GHz, up to 54 Mbps

802.11n: 2.4/5 GHz, MIMO, up to 600 Mbps

802.11ac (Wi-Fi 5): 5 GHz, gigabit speeds

802.11ax (Wi-Fi 6): 2.4/5 GHz, OFDMA, improved capacity

802.11i: Security enhancements (WPA2)

**Urdu:**
IEEE ne Wi-Fi k liye 802.11 standards banaye. Example:

802.11b (slow, 11 Mbps)

802.11n (MIMO, fast)

802.11ac (Wi-Fi 5, high speed)

802.11ax (Wi-Fi 6, latest with efficiency)

802.11i (sirf security standard → WPA2 introduce kiya)

### Current 802.11i Security Protocol

**English:**
802.11i introduced WPA2 (Wi-Fi Protected Access 2) with AES (Advanced Encryption Standard) for strong encryption.

WPA2-Enterprise → uses RADIUS server for authentication.

WPA2-Personal → uses pre-shared key (PSK).

Now, WPA3 (successor of WPA2) uses SAE (Simultaneous Authentication of Equals) for stronger authentication.

**Urdu:**
802.11i ka matlab hai WPA2 security protocol jisme AES encryption use hota hai.

Enterprise mode → RADIUS server ke through login hota hai.

Personal mode → sirf password/PSK hota hai.

Ab latest WPA3 me SAE use hota hai jo aur strong authentication deta hai.

### RADIUS Server

**English:**
RADIUS (Remote Authentication Dial-In User Service) is used in WPA2/WPA3 Enterprise. It verifies users through username/password or digital certificates before allowing Wi-Fi access.

**Urdu:**
RADIUS server ek authentication server hota hai jo enterprise Wi-Fi me use hota hai. Isme user ko Wi-Fi join karne se pehle username/password ya certificate verify karna padta hai.

### Personal Pre-Shared Key (PSK)

**English:**
In WPA2-Personal, instead of usernames, all users share a single password (Wi-Fi key). It’s easy for home/small office but weaker because if one person leaks the password, everyone is at risk.

**Urdu:**
PSK ka matlab hai Wi-Fi ka ek common password jo sab users use karte hain (jaise ghar ka Wi-Fi password). Ye simple hai lekin risky hai kyunki ek banda leak kare to sab compromised ho jate hain.

### Simultaneous Authentication of Equals (SAE)

**English:**
SAE is the new authentication method in WPA3, replacing PSK. It uses a key exchange mechanism (like Diffie-Hellman) so even if someone captures Wi-Fi traffic, they can’t brute force the password offline.

**Urdu:**
SAE (jo WPA3 me aata hai) ek naya tareeqa hai password authenticate karne ka. Ye PSK se zyada secure hai kyunki attacker Wi-Fi traffic capture karke offline crack nahi kar sakta.

### Perfect Forward Secrecy (PFS)

**English:**
PFS means that session keys are temporary and generated fresh for each connection. Even if a hacker steals the main private key later, they cannot decrypt old captured traffic.

**Urdu:**
Perfect Forward Secrecy ka matlab hai ke har session ka alag key hota hai. Agar kal ko attacker main private key le bhi le, purana traffic decrypt nahi kar sakta.
### Summary (Easy Flow):

**Wireless Networking:** Connecting devices via radio waves (Wi-Fi).

**Configuration:** SSID, encryption, authentication, channels.

**IEEE Standards:** 802.11 family (a, b, g, n, ac, ax), 802.11i = WPA2 security.

**802.11i Protocol:** WPA2 (AES encryption), WPA3 = SAE.

**RADIUS:** Enterprise authentication server.

**PSK:** Common Wi-Fi password (home networks).

**SAE:** WPA3 method, stronger than PSK.

**PFS:** Protects old data even if keys get stolen.

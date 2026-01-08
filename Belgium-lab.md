# SecDojo Lab Writeup: INPT-QUALIF Belguim lab writeup

<img width="1486" height="458" alt="image" src="https://github.com/user-attachments/assets/889797c0-d1bd-48ec-b329-27c2f5503eb1" />


## Executive Summary

This investigation analyzed a simulated cyber attack attributed to the **Kimsuky APT group** (North Korean threat actor). The attack involved spearphishing, malware deployment, cryptocurrency wallet theft, and data exfiltration via an encrypted C2 channel.

---

## Attack Chain Overview

```mermaid
flowchart LR
    A[Phishing Email] --> B[Malicious Link]
    B --> C[ClickFix Page]
    C --> D[babyshark.ps1]
    D --> E[Persistence]
    D --> F[Data Collection]
    F --> G[C2 Exfiltration]
    G --> H[Crypto Wallet Theft]
```

---

## Quiz Answers & Evidence

### Q1: MITRE ATT&CK Sub-technique
**Answer:** `T1566.002` (Spearphishing Link)

The attacker sent a phishing email with a link to a fake "ClickFix Utility" page, not an attachment.

---

### Q2: Phishing Email Sender
**Answer:** `van.dam@kimjongun.dojo`

```
mail from:<van.dam@kimjongun.dojo> size=3304
```

---

### Q3: Social Engineering Trick
**Answer:** `B. Fake Chrome error page` (ClickFix)

The email explicitly mentioned **"ClickFix Utility"** and linked to `http://172.16.92.216:8088/index.html`.

---

### Q4: First Dropped Malware (Before Encryption)
**Answer:** `babyshark.ps1`

Located at: `C:\Users\Administrator\AppData\Local\pipe\babyshark.ps1`

BabyShark is a known Kimsuky malware family.

---

### Q5: Dropped Malware (After Encryption)
**Answer:** `MSO2069.acl`

Evidence from command line:
```powershell
-encryptedFilePath C:\Users\Administrator\AppData\Local\pipe\MSO2069.acl
```

---

### Q6: Encryption Method for Dropped Malware
**Answer:** `B. DPAPI`

Windows DPAPI Activity was logged in the event logs for file encryption.

---

### Q7: AES Encryption Key (C2 Communication)
**Answer:** `e7c4f1b29d5a3c7f8a6e0d391ac1b9ef3c17d9fa45b67291fdc033b64a2a7c58`

```powershell
$hexKey = "e7c4f1b29d5a3c7f8a6e0d391ac1b9ef3c17d9fa45b67291fdc033b64a2a7c58"
$aesKey = Convert-HexToBytes -HexString $hexKey
```

---

### Q8: Persistence Registry Key
**Answer:** `WindowsSecurityCheck`

```powershell
function RegisterTask {
    $execpath = "$localPath\pipe\1.vbs"
    New-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
        -Name "WindowsSecurityCheck" -Value $execpath -PropertyType String -Force
}
```

---

### Q9: Cryptocurrency File Regex Pattern
**Answer:** `wallet|UTC--|blockchain|keystore|privatekey|coin|metamask|phrase|ledger|password|myether`

Used in `CreateFileList` function to identify crypto-related files.

---

### Q10: First C2 Command
**Answer:** 
```
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Users\Administrator\AppData\Local\pipe\update.ps1 -malwareFilePath C:\Users\Administrator\AppData\Local\pipe\babyshark.ps1 -encryptedFilePath C:\Users\Administrator\AppData\Local\pipe\MSO2069.acl
```

---

### Q11: Initial C2 Upload URL
**Answer:** `http://172.16.92.216/upload?id=EC204B6C-F20B-FED1-FF59-BD6B66CB0955`

---

### Q12: MetaMask Password
**Answer:** `SKDHh46kdhdi`

Found as base64-encoded `encryptedPassword`:
```
"encryptedPassword": "U0tESGg0NmtkaGRp"  →  SKDHh46kdhdi
```

---

### Q13: Naver Whale "Work" Profile Wallet Address
**Answer:** `0x30ab6f154879de2c`

From: `C:\Users\Administrator\AppData\Local\Naver\Naver Whale\User Data\Work\Local Extension Settings\nkbihfbeogaeaoehlefnkodbefgpgknn\000003.log`

---

### Q14: Attacker Requested File
**Answer:** `metamask_seed.txt`

The attacker specifically exfiltrated this file containing:
- Seed Phrase: `summer river cloud moon`
- Wallet Address: `0xf1d39578a46ce20b`

---

## Key Malware Capabilities

| Function | Purpose |
|----------|---------|
| `Init` | System reconnaissance |
| `RegisterTask` | Persistence via Run key |
| `CreateFileList` | Crypto wallet file enumeration |
| `GetBrowserData` | Credential theft |
| `Send` | Data exfiltration (init.dat) |
| `Work` | C2 polling loop |
| `DownloadFile` | Receive encrypted payloads |
| `Encrypt-Data/Decrypt-Data` | AES-256 C2 encryption |

---

## IOCs (Indicators of Compromise)

| Type | Value |
|------|-------|
| C2 Server | `172.16.92.216` |
| Upload Endpoint | `/upload` |
| Malware | `babyshark.ps1`, `update.ps1`, `1.vbs` |
| Encrypted Malware | `MSO2069.acl` |
| Exfil Archive | `init.dat` |
| Registry Key | `HKCU:\...\Run\WindowsSecurityCheck` |
| Victim ID | `EC204B6C-F20B-FED1-FF59-BD6B66CB0955` |

---

## Conclusion

This investigation successfully identified a Kimsuky APT operation targeting cryptocurrency wallets through:
1. Spearphishing with ClickFix social engineering
2. BabyShark PowerShell malware deployment
3. DPAPI-encrypted persistence
4. AES-encrypted C2 communication
5. Targeted theft of MetaMask wallet credentials

The attacker successfully exfiltrated seed phrases, wallet addresses, and browser credentials from multiple browsers including Edge and Naver Whale.

**Author: Sphynx (ismail larhrib)**

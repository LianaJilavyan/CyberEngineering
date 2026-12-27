### 1. Cover CIS control 4.4 ( Widnows Server and Lab-Server )

Starting from Windows Server:
checking the initial configs (Get-NetFirewallProfile), then blocking unsolicited inbound traffic and allowing outbound traffic on DC, and finally having this:

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/55be71af-5184-4b73-8767-cea6c0e91f8a" />
also, after this enabling and configuring UFW on lab server
<img width="368" height="50" alt="image" src="https://github.com/user-attachments/assets/20ee6226-fc40-461f-8ca6-895759088792" />

### 2. Cover CIS control 4.5 ( Windows workstation )

Appling the same firewall configuration as in the previous step to WS01,then reviewing the existing firewall rules to identify permitted connections that can be disabled to enhance security based on Default Deny policy. I have disabled firewall rules associated with Remote Assistance։

<img width="392" height="280" alt="image" src="https://github.com/user-attachments/assets/17e0bf38-aac3-4618-8cf7-f271c239f925" />

### 3. Cover CIS control 4.7 ( Widnows Server and Widnows workstation )

Renaming the default Guest and Administrator accounts on DC01 and WS01 using Set-ADUser and Rename-ADObject for domain accounts and Rename-LocalUser for local accounts to reduce username predictability

<img width="235" height="194" alt="image" src="https://github.com/user-attachments/assets/9e501447-c2f6-4a11-9e93-826a476bfcc8" /> , <img width="135" height="194" alt="image" src="https://github.com/user-attachments/assets/1367c37a-c23b-44a0-918e-9ab333ecca70" />

### 4. Cover CIS control 5.2 ( Widnows Server )

with Get-ADDefaultDomainPasswordPolicy checking the current state, then changing minimum password length to 14 characters and limited failed login attempts to 5. Also in defaul version all employee accounts shared the same password. To mitigate this risk, I manually assigned a unique password to each employee account and enforced a mandatory password change at the next login:

<img width="254" height="130" alt="image" src="https://github.com/user-attachments/assets/f50db337-4b9c-4539-804e-99671a2d07b1" />, <img width="459" height="326" alt="image" src="https://github.com/user-attachments/assets/58a2c2c5-b257-4ecf-aa6e-5c5bc3282b66" />

### 5. Cover CIS control 7.3 ( Windows Server )

The automatic update policy was successfully configured; however, due to the isolated internal network and limited external connectivity, actual update downloads and automated patch installation could not be verified:

<img width="250" height="134" alt="image" src="https://github.com/user-attachments/assets/e21964af-9570-4b64-afc4-f611a102252b" />, <img width="430" height="392" alt="image" src="https://github.com/user-attachments/assets/7da130f0-8e66-49f4-a235-6e275e87df3e" />

### 6. Cover CIS control 10.1 ( Windows Workstation )

In my WS the Microsoft Defender was enabled, but its security intelligence was significantly outdated: AntivirusSignatureAge was 2650 days and AntivirusSignatureLastUpdated was 24.09.2019.
From https://www.microsoft.com/en-us/wdsi/defenderupdates I have downloaded the exe file, created shared folder and transferred the file to WS01. Then, I have executed the file locally as administrator to successfully update Microsoft Defender's antivirus signatures without an internet connection, and now:

<img width="239" height="275" alt="image" src="https://github.com/user-attachments/assets/1b024bc6-25c3-4395-a244-28e372192fe3" />

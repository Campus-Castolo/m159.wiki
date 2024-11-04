# MSI with GPO

## GPO Scope
![image](https://github.com/user-attachments/assets/5f167dcc-8f5e-4c4e-84f0-07712c685173)


## GPO Delegation
![image](https://github.com/user-attachments/assets/ba16e0f1-eae7-4e8d-914b-eca4e93f7721)



## GPO Configuration
![image](https://github.com/user-attachments/assets/65d3f2f5-842a-4971-b6a5-9770037acda3)


## Control
result of `gpresult` because EventViewer SnapIn Crashes all the time
![image](https://github.com/user-attachments/assets/fbfd244e-50da-4206-8f6d-7a0460c719d7)

<details>
<summary>CSE-HKEY</summary>
The reason as to why it doesnt work is because of HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\GPExtensions\[GUID]\NoBackgroundPolicy

According to Microsoft this value must be `GWORD=0`
</details>

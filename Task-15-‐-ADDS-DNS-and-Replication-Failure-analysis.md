## 15.1 Replmon
There is no official version to downlod from microsoft anymore, so this step will not be done.

## 15.2 RepAdmin
RepAdmin command:

![grafik](https://github.com/user-attachments/assets/4db2ecbd-a81b-43a7-b542-672bd031fa1c)

15.3 DCDiag
Creation of file:

![grafik](https://github.com/user-attachments/assets/d59fc174-9852-473c-af05-0d9ecc849450)


### Passed Tests

    Connectivity
    FrsEvent
    DFSREvent
    KccEvent
    KnowsOfRoleHolders
    NCSecDesc
    ObjectsReplicated
    Replications
    Services
    SystemLog
    VerifyReferences
    ForestDnsZones - CheckSDRefDom
    ForestDnsZones - CrossRefValidation
    DomainDnsZones - CheckSDRefDom
    DomainDnsZones - CrossRefValidation
    Schema - CheckSDRefDom
    Schema - CrossRefValidation
    Configuration - CheckSDRefDom
    Configuration - CrossRefValidation
    sv - CheckSDRefDom
    sv - CrossRefValidation
    sv.swvt - Intersite

### Failed Tests

    Advertising
    SysVolCheck
    MachineAccount
    NetLogons
    RidManager
    sv.swvt - LocatorCheck

## 15.4

### Correlation ID from start:

![grafik](https://github.com/user-attachments/assets/7964abc7-725c-4075-a421-511ccee9137a)

### Correlation ID from end:

![grafik](https://github.com/user-attachments/assets/ad7b8a1a-8a63-457c-b936-6854bb6de341)

15.5

Amount of Logs after normal restart od DC1:

![grafik](https://github.com/user-attachments/assets/dcf6e47d-b664-44c4-bbc3-505fc8826e48)

Increasing Replication Events:

![grafik](https://github.com/user-attachments/assets/055fd85f-e710-4f12-be2d-ebcd9a19fd89)

Amount of Logs after restart with increased events:

![grafik](https://github.com/user-attachments/assets/4692ebb9-3f2f-409d-9870-368ae81767b0)

Difference: 117 - 17 = 100 Events more


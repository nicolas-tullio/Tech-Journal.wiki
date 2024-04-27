# Deliverables



# Steps

## Set up AD Certificate Authority via Powershell

### Install ADCS

`Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ba8cc077-569f-409e-92ea-ba9a6b740197)

### Create certificate authority

`Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoproviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName "nicolas-local-CA"`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/06fe3e21-0306-4994-9f57-be9fde6f49c3)

### Command breakdown

```
* Install-AdcsCertificationAuthority: This PowerShell cmdlet performs the installation and configuration of the Active Directory Certificate Services (AD CS) Certification Authority (CA) role service1. It sets up a CA that can issue and manage digital certificates.
* -Credential (Get-Credential): This parameter allows you to specify the credentials for the installation process. The Get-Credential cmdlet prompts you to enter a username and password interactively.
* -CAType EnterpriseRootCa: Specifies that you want to install an Enterprise Root CA. An Enterprise Root CA is a trusted authority that issues certificates within an organization.
* -CryptoproviderName “RSA#Microsoft Software Key Storage Provider”: Specifies the cryptographic provider to use. In this case, it’s using RSA with the Microsoft Software Key Storage Provider.
* -KeyLength 2048: Sets the key length for the CA’s private key to 2048 bits.
* -HashAlgorithmName SHA512: Specifies the hash algorithm to use for certificate signing. SHA-512 is a strong and secure hash algorithm.
* -ValidityPeriod Years -ValidityPeriodUnits 5: Sets the validity period for issued certificates to 5 years.
* -CACommonName “nicolas-local-CA”: Specifies the common name (CN) for the CA. In this example, it’s named “nicolas-local-CA.”
```

### Created CA

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9d973558-53b5-4a21-9d37-9d298a45ec56)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3b56f41c-a5c4-4475-9310-f17ff3f555ca)


## 
















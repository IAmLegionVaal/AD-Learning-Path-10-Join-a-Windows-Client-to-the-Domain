# AD Learning Path 10 — Join a Windows Client to the Domain

> **Level:** Beginner  
> **Series:** Activity 10 of 64

## Objective
Join `CL01` to `corp.lab`, then validate the AD computer object, secure channel, DC locator, Kerberos ticketing, and DNS registration.

## Prerequisites
- `DC01` health passed
- `CL01` uses DNS `10.10.10.10`
- Time synchronized
- Authorized join credential

## Procedure
1. Resolve the domain, DC host record, and LDAP SRV record before attempting the join.
2. Test ports 53, 88, and 389 to the DC and compare time.
3. Join with `Add-Computer` using an interactive credential prompt and restart.
4. Sign in with a normal domain user where possible; avoid routine Domain Admin workstation logons.
5. Validate membership, secure channel, DC locator, AD object, Kerberos tickets, and DNS registration.

## Implementation
```powershell
Resolve-DnsName corp.lab
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.lab
w32tm.exe /stripchart /computer:dc01.corp.lab /samples:5 /dataonly

$Credential = Get-Credential -Message 'Authorized CORP join account'
Add-Computer -DomainName 'corp.lab' -Credential $Credential -Restart -Force
```

## Validation
```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
nltest.exe /dsgetdc:corp.lab
nltest.exe /sc_verify:corp.lab
whoami.exe /upn
klist.exe
Resolve-DnsName cl01.corp.lab
```

## Evidence
Capture pre-join DNS/time tests, domain membership output, secure-channel validation, DC locator output, the AD computer object, client DNS record, errors/remediation, and final pass/fail status under `evidence/`.

## Troubleshooting
- Domain not found: fix DNS first.
- Clock skew: repair Windows Time before Kerberos troubleshooting.
- Existing name: inspect and deliberately reset or reuse the AD object.
- Secure-channel failure: check duplicate names, snapshots, DNS, and object state.

## Security notes
Delegate join rights instead of distributing Domain Admin credentials. Keep Firewall, Defender, and SMB signing enabled.

## Rollback
```powershell
Remove-Computer -UnjoinDomainCredential (Get-Credential) `
    -WorkgroupName WORKGROUP -Restart -Force
```
Then disable or delete the stale AD computer object deliberately.

## References
- Microsoft Learn: Join a computer to a domain
- Microsoft Learn: `Test-ComputerSecureChannel`

## Next activity
`AD-Learning-Path-11-Install-RSAT-on-an-Admin-Workstation`

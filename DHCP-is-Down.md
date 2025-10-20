# DHCP is Down

## Prereq information
- DHCP server: your file server (member server)

  - NIC (static): 10.0.5.8/24, GW 10.0.5.2, DNS 10.0.5.6, DNS suffix bran.local

- DNS server: 10.0.5.6 (your DC)

- Default gateway: 10.0.5.2

- Scope (clients): 10.0.5.100 – 10.0.5.199 (/24)

- Client deliverable (workstation): looks like your 2nd screenshot but with bran instead of rubeus:
  IP ≈ 10.0.5.150, Mask 255.255.255.0, GW 10.0.5.2, DHCP Server 10.0.5.8, DNS 10.0.5.6, DNS suffix bran.local.

## installing DHCP role and tools on your FS

Install-WindowsFeature -Name DHCP -IncludeManagementTools

## Authorization 

now we need to authorized the dhcp server on the AD in order for it to work properly on the domain. Run the following commands in the FS cli

$me = "$env:COMPUTERNAME.bran.local"
Add-DhcpServerInDC -DnsName $me -IpAddress 10.0.5.8
Get-DhcpServerInDC

you should see 10.0.5.8  listed in the DHCP console

Now we configure the scope to get our prefered IP.

# Scope
Add-DhcpServerv4Scope -Name "LAN-10.0.5.0/24" -StartRange 10.0.5.100 -EndRange 10.0.5.199 -SubnetMask 255.255.255.0

# Exclusions for infra addresses
Add-DhcpServerv4ExclusionRange -ScopeId 10.0.5.0 -StartRange 10.0.5.1   -EndRange 10.0.5.99
Add-DhcpServerv4ExclusionRange -ScopeId 10.0.5.0 -StartRange 10.0.5.200 -EndRange 10.0.5.254

# Options: router, DNS servers, DNS suffix
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -Router 10.0.5.2 `
  -DnsServer 10.0.5.6 -DnsDomain "bran.local"

# Ensure scope is active
Set-DhcpServerv4Scope -ScopeId 10.0.5.0 -State Active

to test on the workstation run 

ipconfig /release
ipconfig /renew
ipconfig /all



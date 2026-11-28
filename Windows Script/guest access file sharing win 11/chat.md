Get-SmbClientConfiguration | Select EnableInsecureGuestLogons,RequireSecuritySignature


Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $false -Force
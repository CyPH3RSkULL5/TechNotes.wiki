# AD GPO + Software Deploy

Useful commands for creating OUs in PowerShell:

## Make New AD OU

`New-ADOrganizationalUnit -Name "[name here]" -Path "DC=[domain first],DC=[.local]"`

If you have permission issues then you need to get rid of the accidental delete flag

`Set-ADOrganizationalUnit -ProtectredFromAccidentalDeletion:$false`

## Removing an OU

Remove-ADOrganizationalUnit -Name "[name here]" -Path "DC=[domain first],DC=[.local]"`

## Moving Items

Move-ADObject or Move-ADComputer

`Move-ADObject -Identity "OU=[],DC=[],DC=[]" -TargetPath "OU=[],DC=[],DC=[]"`

## Searching Event Logs

`Get-EventLog -LogName System -Message *[text in message box of log]*`
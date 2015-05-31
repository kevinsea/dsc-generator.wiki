To use the generated Desired State Configuration, the target server will require a few modules beyond what's installed with PowerShell 4.0: 

## xWebAdministration  
xWebAdministration is from Microsoft.  The DSC Generator was tested with 1.3.1.  Newer versions should be fine.

## cWebAdministration 
Several fixes were made to cWebAdministration while developing DSC Generator. These improvements can be found in two places:
- Ideally use <https://github.com/PowerShellOrg/cWebAdministration> .  You can only use this if pending pull 21 has been accepted.
- Otherwise use https://github.com/kevinsea/cWebAdministration/tree/release/dsc-generator-compatible 

These additional modules are placed in %programfiles%\WindowsPowerShell\Modules.


To use the generated Desired State Configuration, the target server will require a few modules beyond what's installed with PowerShell 4.0.  **xWebAdministration** should be placed in **%programfiles%\WindowsPowerShell\Modules**:

## xWebAdministration  
xWebAdministration is Microsoft's.

## cWebAdministration

**cWebAdministration is the community fork of xWebAdministration.  In mid-2015 only cWebAdministration had the features needed to make DSC based configuration viable for IIS AppPools and Websites.**

**Since then Microsoft has made great progress with xWebAdministration.  xWebAdministration should be used for new DSC configurations.**

**The DSC Generator has been updated in feature branch 'features/MoveFromCommunityToMS' to use xWebAppPool & xWebsite.**

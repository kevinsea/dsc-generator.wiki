Some notes on the in's and outs of the objects the DSC Generator uses:

## cAppPool

Part of cWebAdministration.  This module is pretty straightforward.  If you are new to DSC, note that the goal is to only update the configuration if a change is required.  I have found that the  "RestartSchedule" is doing a text compare on the time, so use "03:00:00" rather than "3:00:00".  This will prevent unneeded thrash when ensuring the server is still configured properly.

	  cAppPool DefaultAppPool_Pool
	  {
		   Name = "DefaultAppPool"
		   AutoStart = "True"
		   ManagedPipelineMode = "Integrated"
		   ManagedRuntimeVersion = "v2.0"
		   IdentityType = "ApplicationPoolIdentity"
		   Enable32BitAppOnWin64 = "False"
		   RestartSchedule = @("02:00:00")
		   IdleTimeout = "00:00:00"
		   RestartTimeLimit = "00:00:00"
	  }

##cWebsite
Part of cWebAdministration.  Several changes were made to cWebAdministration to get the site DSC to completely work.  **See the modules page for important information about the version of cWebAdministration that's required**.   

cWebsite does not always do a good job of telling you why you are getting an error, e.g. setting a PhysicalPath that does not exist produces a generic error.

	  cWebSite Default.Web.Site_Site
	  {
		   Name = "Default Web Site"
		   Ensure = "Present"
		   State = "Started"
		   ApplicationPool = "DefaultAppPool"
		   PhysicalPath = "%SystemDrive%\inetpub\wwwroot"  # This folder must already exist
		   LogFileDirectory = "D:\IISLogs"
		   DependsOn = "[cAppPool]DefaultAppPool_Pool"
		   BindingInfo = 
				 @(
					PSHOrg_cWebBindingInformation 
					{
						Protocol = "http"
						Port = "80"
						IPAddress = "*"
					}
				 )
	  }

## cWebConfigProp 
A child of cWebsite, so it is also part of cWebAdministration.  Several changes were made to cWebAdministration to get the web property DSC to completely work.  **See the modules page for important information about the version of cWebAdministration that's required**.  

The tricky thing about this one is that server level defaults can change how effective the generated code will be.  In this example, DSC is required at the site level because the server level is set to enabled: 
 
    WebConfigProp = 
	 @(
		  PSHOrg_cWebConfigProp 
		  {
			   Location = "DefaultSite"
			   Filter = "/system.webServer/security/authentication/anonymousAuthentication"
			   Name = "enabled"
			   Value = "false"
			   PSPath = "MACHINE/WEBROOT/APPHOST"
		  }
	 )

For the sites that follow the server default there is no site level configuration of that property, so having consistent server level settings is important.  So there are two options: never change the server level defaults or put all server level changes into DSC as well.  You may be able you set server level defaults with cWebConfigProp if you leave location blank (I have not tried it), but keep in mind that those cWebConfigProp's will have to go under one of your active sites which is a bit weird.  Hopefully a later version of DSC will better address this.

What I did was use WinMerge to compare the IIS server config of my 'golden image' to a new server to look for  customized server level settings.  The files are located %windir%\System32\inetsrv\config, here is an example of a server level setting:

    <configuration>
        <system.webServer>
            <directoryBrowse enabled="false" />

## WindowsFeature
These are pretty straightforward.  They uses PowerShell cmdlet Get-WindowsFeature (Windows Server 2008+) or Get-WindowsOptionalFeature (Windows 8).

The DSC Generator filters the list down to web related features.  You can edit that filtering code to better meet your needs.




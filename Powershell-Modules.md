To use the generated Desired State Configuration, the target server will require a few modules beyond what's installed with PowerShell 4.0.  **xWebAdministration** and **cWebAdministration** should be placed in **%programfiles%\WindowsPowerShell\Modules**:

## xWebAdministration  
xWebAdministration is from Microsoft.  It is used to create Virtual Directories and Web Applications
(xWebVirtualDirectory & xWebApplication).

The DSC Generator was tested with 1.3.1.

## cWebAdministration 
cWebAdministration is the community fork of xWebAdministration (forked well before Microsoft open sourced xWebAdministration).  xWebAdministration really does not offer enough control at the time of writing to really use it to set up an app pool.

          xAppPool MyPool
          {
               Name = "MyPool"
               Ensure = "Present"

          }

While this is a fraction of what cAppPool can do:

          cAppPool MyPool
          {
               Name = "MyPool"
               Ensure = "Present"
               AutoStart = "True"
               ManagedPipelineMode = "Integrated"
               ManagedRuntimeVersion = "v4.0"
               IdentityType = "NetworkService"
               Enable32BitAppOnWin64 = "False"
               RestartSchedule = @("02:00:00")
               IdleTimeout = "00:00:00"
               RestartTimeLimit = "00:00:00"
          }

Several bugs were fixed in [cWebAdministration](https://github.com/PowerShellOrg/cWebAdministration) while developing DSC Generator, but the 15-Jul-2015 commit of cWebAdministration has everything you need.

Note though that with the open sourcing of xWebAdministration, cWebAdministration is no longer being maintained.  However,  since xWebAdministration has not caught up yet I would recommend using xAppPool over cAppPool and xWebSite over cWebsite if you can set your sites up with the x versions (things like the default recycle policy seem like deal breakers to me).  xAppPool and xWebSite evolve are being actively worked on, hopefully at some point soon they can truly replace cAppPool and cWebsite.
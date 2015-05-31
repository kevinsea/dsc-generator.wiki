# Desired State Generator

If you are interested in using PowerShell Desired State Configuration to manage your web server configuration, the DSC Generator can help you get started.  You can run the DSC Generator on an existing server and it will generate DSC configuration code for your IIS App Pools, Sites, and Virtual Directories.  For example, an App Pool can be defined like this:

          cAppPool Test3_Pool
          {
               Name = "Test3"
               AutoStart = "True"
               ManagedPipelineMode = "Integrated"
               ManagedRuntimeVersion = "v4.0"
               IdentityType = "ApplicationPoolIdentity"
               Enable32BitAppOnWin64 = "False"
               RestartSchedule = @("02:00:00")
               IdleTimeout = "00:00:00"
               RestartTimeLimit = "00:00:00"
          }

And the DSC Generator will also generate Desired State Configuration for the Windows features your IIS site needs, e.g.:

          WindowsFeature IIS-HttpLogging_Feature
          {
               Name = "IIS-HttpLogging"
               Ensure = "Present"
          }

          WindowsFeature IIS-FTPServer_Feature
          {
               Name = "IIS-FTPServer"
               Ensure = "Absent"
          }

The DSC Generated focuses on generating commonly use parameters. But its easy to add additional parameters to the DSC Generator or just modify the generated DSC by hand if you only have a few sites.

To add:
- Information on the DSC modules needed to use the generate DSC
- Some link to helpful DSC articles and books


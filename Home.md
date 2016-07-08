## Desired State Generator

If you are interested in using PowerShell Desired State Configuration to manage your web server configuration, the DSC Generator can help you get started.  You can run the DSC Generator on an existing server and it will generate DSC configuration code for your IIS App Pools, Sites, and Virtual Directories.  For example, it will generate the definition of your App Pools, e.g.:

          #================== 'Default.Web.Site_Site' site definition ==================
          xWebAppPool DefaultAppPool_Pool
          {
               Name = 'DefaultAppPool'
               AutoStart = $true
               ManagedPipelineMode = 'Integrated'
               ManagedRuntimeVersion = 'v2.0'
               IdentityType = 'ApplicationPoolIdentity'
               Enable32BitAppOnWin64 = $false
               RestartSchedule = @('02:00:00')
               IdleTimeout = '00:00:00'
               RestartTimeLimit = '00:00:00'
          }

          xWebSite Default.Web.Site_Site
          {
               Name = 'Default Web Site'
               Ensure = 'Present'
               State = 'Started'
               ApplicationPool = 'DefaultAppPool'
               PhysicalPath = '%SystemDrive%\inetpub\wwwroot'  # This folder must already exist
               LogPath = 'D:\IISLogs'  # overriding '%SystemDrive%\inetpub\logs\LogFiles'
               DependsOn = '[xWebAppPool]DefaultAppPool_Pool'
               BindingInfo = 
                         @(
                              MSFT_xWebBindingInformation 
                              {
                                   Protocol = 'http'
                                   Port = '80'
                                   IPAddress = '*'
                              }
                         )
          }

And the DSC Generator will also generate Desired State Configuration for the Windows features your IIS site needs, e.g.:

          WindowsFeature IIS-HttpLogging_Feature
          {
               Name = 'IIS-HttpLogging'
               Ensure = 'Present'
          }

          WindowsFeature IIS-FTPServer_Feature
          {
               Name = 'IIS-FTPServer'
               Ensure = 'Absent'
          }

The DSC Generated focuses on generating commonly used parameters. But its easy to add additional parameters to the DSC Generator or just modify the generated DSC by hand if you only have a few sites.

Modules you'll need to run the generated DSC can be found [here](/kevinsea/dsc-generator/wiki/Powershell-Modules)

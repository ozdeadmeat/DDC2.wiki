### Release v2.0c

__System Requirements__
- Added Powershell 7.x as a pre-requisite for DDC2. (pwsh.exe)

__DDC2 Commands__
- Removed Report Command (split into new commands to remove the 2000 character limit issue for Discord messages)
- Added !help Command (displays syntax and examples for each command, this bypasses the server ID element so it is recommended to only have 1 server in your fleet of servers acting as your help server or you will get multiple responses to !help command requests)
- Added Radio Discord Message Text To Speech (Requires yet to be released SRS External-Audio executable and DLL's, can be sent on request)
- Added granularity to the stop command (you can now stop DCS, SRS independantly as well as update processes, default operation of this command has been changed from stopping DCS, SRS and Update processes to just stopping DCS and SRS [Game] processes)
- Added !version command (Displays versions of DCS related applications as well as DDC2 version)
- Changed !info command to only display connection information (also includes DCS, LotATC, SRS & TACView Versions)
- Added !support command to show methods of getting server support including contact information if server admins wish to add it in.
- Added !ports command, displays all ports configured in configuration files for quick consistency checks
- Added !config command, displays configuration options for the server and supporting applications

__Node-Red Flow__
- Complete re-write Node-Red DDC2 flow
- Added ability to change bot command prefix from ! for compatibility with other bots (requested by WirtsLegs)
- All configuration removed from flow except for the powershell execution node which needs to be pointed to the DDC2 scripts folder
- Added Template responses using mustache for easier modification by users for all commands
- Re-factored node message data flows
- Introduction of flow based scripted functions
- Added the ability to refresh the configuration of the server from the configuration files without the need to disrupt the game server

__Powershell__
- DDC2 now requires PowerShell 7.x to be installed and used to execute ddc2.ps1
- Added ddc2_config.ps1 for all DDC2 configuration information for your server / server instance
- Added descriptions for each configuration item in ddc2_config.ps1
- Added Multi-Instance Support (requested by Pene)
- Added setup-ports function for rapid server port configuration for DCS, SRS, TACView, LotATC etc. Uses a specific schema, 
- Added ability to randomize server passwords on each dcs server restart (Check #DDC2 SERVER PASSWORD RANDOMIZER in ddc2_config.ps1
- Added granularity on which passwords to show depending on the channel the data is requested from(Check #DDC2 CONFIGURATION SECTION in ddc2_config.ps1
- Added seperate options for which updates to download for each appliation. (Beta or Stable) Check #DDC2 CONFIGURATION SECTION  in ddc2_config.ps1
- Added SRS Radio default configuration in the event that some options are not provided during !radio command. Check #SRS TEXT TO SPEECH CONFIGURATION SECTION in ddc2_config.ps1
- Added Discord Group and Channel ID configuration Check #DISCORD CHANNEL.ID CONFIGURATION SECTION in ddc2_config.ps1
- Added PasswordGenerator Function to ddc2.ps1
- Added PwdRandomizer Function to ddc2.ps1
- Added Set-Pwd Function to ddc2.ps1
- Added Set-Port Function to ddc2.ps1
- Added StringOutPorts Function to ddc2.ps1
- Added Do-Update Function to ddc2.ps1
- Added Stop Function to ddc2.ps1
- Updated Stop-DCS Function to ddc2.ps1
- Updated Check-DDC2 Function to ddc2.ps1 (Outputs to console all config in ddc2_config.ps1)
- Added Check-Ports Function to ddc2.ps1 (Outputs to console all ports in all config files that ddc2_config.ps1 is looking at)
- Added Stop-SRS Function to ddc2.ps1
- Added Stop-Update Function to ddc2.ps1
- Added Radio Function to ddc2.ps1
- Added Powershell 7.x check to ddc2.ps1 (will error out of you are using the incorrect version into the ddc2.log file)


### Release v1.172f

- Added VNC Remote Connection Support (note your VNC Server must use TCP connections for !access to detect connection correctly)
- Added VNC Server EXE Path check for Check-DDC2-PS function
- Modified Node-Red workflow to now support VNC Server connections
##Note##
A number of Server admins have requested the link between AutoStart and delay 1s has been removed and can be added when you implement the new version.


### Release v1.163d
DDC2.json
- Updated Version #

Modified DDC2.ps1
- Changed on line 38 to say UserNameGoesHere as to avoid script error on initial run


### Release v1.163b
Modified DDC2.ps1

- Splitting out Report to multiple Functions
- Added New-Firewall-RDPPort Function to assist in installation when changing RDP Ports from Default
- Added Check-DDC2-PS Function to check variables that are set in DDC2.ps1 File
- Fixed Bug where SRS Server Install does not generate an entry.lua, Version data collection now done via SRS Executable instead.

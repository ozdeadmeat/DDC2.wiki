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

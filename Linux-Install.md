# Lutris

Video instructions: https://youtu.be/-XkK5I2TSjg

1. Download [Stalker Anomaly](https://www.moddb.com/mods/stalker-anomaly)
2. Download GAMMA RC3 from [Stalker Gamma discord](https://discord.com/invite/stalker-gamma)
3. Download latest [stalker gamma clone](https://github.com/FaithBeam/stalker-gamma-launcher-clone/releases)
4. Extract archives
5. Copy and merge stalker-gamma-gui contents into GAMMA RC3/.Grok's Modpack Installer
6. Run stalker-gamma-gui.exe in lutris to create wineprefix 
7. Configure game to:
    - Executable: stalker-gamma-gui.exe
    - disable lutris runtime
    - (optional) increase DPI to make GUI larger
8. winetricks:
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
9. Install GAMMA
    - Downgrade ModOrganizer
    - First Install Initialization
    - Full Install
10. Play

## Notes

If using 7z cli to extract any archive, use `7z x`. Do **NOT** use `7z e`.

# Steam

Video Instructions: https://youtu.be/v66hTjVfqpE

**Prerequisites**

1. Download [Stalker Anomaly](https://www.moddb.com/mods/stalker-anomaly)
2. Download GAMMA RC3 from [Stalker Gamma discord](https://discord.com/invite/stalker-gamma)
3. Download latest [stalker gamma clone](https://github.com/FaithBeam/stalker-gamma-launcher-clone/releases)
4. Install Steam
5. Install [Protontricks](https://github.com/Matoking/protontricks)
6. Extract archives. Should look like this:
    - Anomaly-1.5.3-Full.2
    - GAMMA RC3
    - stalker-gamma-gui.*

**Install**

1. Copy and merge stalker-gamma-gui contents into GAMMA RC3/.Grok's Modpack Installer
2. Add stalker-gamma-gui.exe in GAMMA RC3/.Grok's Modpack Installer as a non-steam game
3. Set the compatibility mode for it as Proton 9-0.4
4. Run stalker-gamma-gui.exe in Steam to create wineprefix 
5. Use Protontricks to install these dependencies to the stalker-gamma-gui.exe prefix:
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
6. Install GAMMA
    - Downgrade ModOrganizer
    - First Install Initialization (Select Anomaly folder)
    - Full Install
7. Play
8. In the Anomaly Launcher, reset the graphics settings and set it to Borderless Windowed

## Notes

If using 7z cli to extract any archive, use `7z x`. Do **NOT** use `7z e`.

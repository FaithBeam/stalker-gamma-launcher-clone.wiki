Video instructions: https://youtu.be/jkBK1HTKzlk

**Crossover is not supported because it is not easy to use Winetricks with its bottles**

**PreRequisites**
1. Download [Stalker Anomaly](https://www.moddb.com/mods/stalker-anomaly)
2. Download GAMMA RC3 from [Stalker Gamma discord](https://discord.com/invite/stalker-gamma)
3. Download latest [stalker gamma clone](https://github.com/FaithBeam/stalker-gamma-launcher-clone/releases)
4. Extract anomaly, gamma, and stalker-gamma-gui archives anywhere
5. Install [homebrew](https://brew.sh/)
6. Install [Sikarugir](https://github.com/Sikarugir-App/Sikarugir)

**Installation**
1. Copy and merge stalker-gamma-gui contents into GAMMA RC3/.Grok's Modpack Installer
    - .Grok's Modpack Installer is a hidden folder, press CMD+Shift+. to see it
2. Create a bottle with Sikarugir
3. Configure the bottle target to stalker-gamma-gui.exe
4. Choose DXVK
    - Do NOT use D3DMetal, you will not see reticles on 3d scopes
5. Winetricks:
    - d3dcompiler_43
    - d3dcompiler_47
    - d3dx10
    - d3dx11_43
    - d3dx9
    - vcrun2022
6. Install GAMMA:
    - Downgrade ModOrganizer
    - First Install Initialization (Select Anomaly folder)
    - Full Install
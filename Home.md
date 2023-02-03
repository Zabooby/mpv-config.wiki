Welcome to the mpv-config wiki!

## File Structure (on Windows)

```
mpv
|
├── doc
│   ├── manual.pdf                          
│   └── mpbindings.png                        # Default keybings if your input.conf is empty
│
├── installer
│   ├── configure-opengl-hq.bat
│   ├── mpv-icon.ico
│   ├── mpv-install.bat                       # Run with administrator priviledges to install mpv
│   ├── mpv-uninstall.bat                     # Run with administrator priviledges to uninstall mpv
│   └── updater.ps1
│
├── portable_config                           # This is where this repository goes
│   ├── fonts
│   │   ├── Ubuntu-Medium.ttf
|   |   ├── uosc-icons.otf
|   |   └── uosc-textures.ttf
│   │
│   ├── script-opts                           # Contains configuration files for scripts
│   │   ├── thumbfast.conf                    
│   │   ├── uosc.conf                         # Set desired default directory for gui menu here
│   │   └── webtorrent.conf                   # Choose where to save donwloaded videos here
│   │
│   ├── scripts      
│   │   ├── uosc_shared                       # Contains ui elements for the uosc gui
│   │       ├── elements 
|   |           ├── BufferingIndicator.lua
|   |           ├── Button.lua
|   |           ├── Controls.lua
|   |           ├── Curtain.lua
|   |           ├── CycleButton.lua
|   |           ├── Element.lua
|   |           ├── Elements.lua
|   |           ├── Menu.lua
|   |           ├── PauseIndicator.lua
|   |           ├── Speed.lua
|   |           ├── Timeline.lua
|   |           ├── TopBar.lua
|   |           ├── Volume.lua
|   |           └── WindowBorder.lua
│   │
|   |       ├── lib
|   |           ├── ass.lua
|   |           ├── menus.lua
|   |           ├── std.lua
|   |           ├── text.lua
|   |           └── utils.lua
│   │
|   |       └── main.lua
│   │
│   │   ├── autodeint.lua
│   │   ├── autoload.lua                    
|   |   ├── cycle-denoise.lua                 # Change key binding here, not input.conf
|   |   ├── sview.lua
│   │   ├── thumbfast.lua                     
│   │   ├── uosc.lua
│   │   └── webtorrent.js                     # Created here when setting up webtorrent script
│   │
│   ├── shaders                               # Contains external shaders
│   │   ├── adasharp.glsl                     
│   │   ├── adasharpA.glsl                    # Adjusted for anime
│   │   ├── add Anime 4k shaders here                                   
│   │   ├──
│   │   ├── CAS.glsl
│   │   ├── F8.glsl
│   │   ├── F16.glsl
│   │   ├── krigbl.glsl
│   │   ├── NVSharpen.glsl
│   │   ├── ssimds.glsl
│   │   └── ssimsr.glsl
│   │
|   ├── watch_later                           # Video positions saved here (created automatically)
|   ├── fonts.conf
│   ├── input.conf
│   ├── mpv.conf                              # Adjust most settings here 
|   └── profiles.conf                         # Up/downscale profiles here, anime profile in mpv.conf
|   
├── d3dcompiler_43.dll
├── mpv.com
├── mpv.exe                                   # The mpv executable file
└── updater.bat                               # Run this with administrator priviledges to update mpv
```

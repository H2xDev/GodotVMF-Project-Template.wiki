## Preparing Godot
To be able to test your map directly from Hammer++ you should be able to launch Godot Engine via CMD. How? There're a two ways:
1. Add the engine into the environment variable PATH
2. Install Godot Engine via `Scoop package manager` in case you use Windows or `Homebrew` for MacOS

### Installation Godot via package manager
#### Windows
Open PowerShell and run these commands
```powershell
scoop bucket add extras
scoop install extras/godot
```

#### MacOS
```
brew install godot
```

## Project Preparation
Clone this repo and open the project in Godot to precache all imports. You also can open the project via terminal:
```sh
cd <your-project-path>
godot -e # launch godot in editor mode
```
### The demo assets license notes
- All sounds of the demo map are from [Splice](https://splice.com/). If you want to use sounds from this demo (except music) you should buy them first there.
- The materials used in the demo map created by Eduard "MyCbEH" Rostovtsev and used under [CC-BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) and measure texures by [Kenney](https://kenney.nl/).
- Music from the demo map created by Radik Khamatdinov under license [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Setting Hammer++ up
The project template provides ready-to-use a source engine project in `hammer_project` folder that you'll use for map creation. It is already has measure textures by [Kenney](https://kenney.nl/).

Open Hammer++ and open `Game Configuration` (Tools -> Options):
1. Click `Edit` near the `Configuration` field and create a new project.

<p align="center">
<img src="https://github.com/user-attachments/assets/57749ba1-c52b-4f37-8f7b-30c65c25de9c" /> <br />
<img src="https://github.com/user-attachments/assets/903b558c-869d-4ef0-8da0-2ac924013bd7" />
</p>

2. Set Game Executable Directory - `<your-project-path>`
3. Set Game Directory - `<your-project-path>\hammer_project`
4. Set Hammer VMF Directory - `\<your-project-path>\hammer_project\mapsrc`
5. Set Prefab Directory - `\<your-project-path>\hammer_project\mapsrc\prefabs`
6. Add required FGD - base.fgd and halflife2.fgd (and your custom fgd as well)

<p align="center">
<img src="https://github.com/user-attachments/assets/e3c9f7e2-3bb8-49d3-86b3-d6581bcbb73b" />
</p>

Restart Hammer++

## Test a map
During map creation you'll be able to test it as you would test it on Source Engine by click `Run map` button. But first you need to add a configuration. Open `Run map` window in Expert mode and do following steps:
1. Create a new build configuration by click `Edit` and give it a name ("GodotVMF" for example)  

![image](https://github.com/user-attachments/assets/7d1399e1-010a-427c-9beb-b97a5628f153)  
![image](https://github.com/user-attachments/assets/d7076ca3-e39a-4c95-978e-30ea03ed85b1)

2. Add a command by click `New`
3. In Command field type `godot`
4. In Parameters field type `scenes/map.tscn --path $exedir --vmf $file -v`  
  4.1. In case you want to build the map into a `Scene` add `--build` flag. It will create a ready scene in `scenes` folder.

![image](https://github.com/user-attachments/assets/52777505-ba9a-4d68-a562-493200630c99)

5. That's it! Now you can run your map by pressing F9 and selecting the created build configuration.

## Build a map
In case you finished your map you'll need to finalize it by baking lightmaps and so on. Since `LightmapGI` doesn't have [exposed method for baking lightsmaps](https://github.com/godotengine/godot-proposals/issues/8656) in runtime you should do it manually:
1. Build a map with `--build` parameter. It'll create a scene with imported map and `LightmapGI` node in the tree.
2. Open the built scene, click on `LightmapGI` and click `Bake Lightmap`.
3. That's it!


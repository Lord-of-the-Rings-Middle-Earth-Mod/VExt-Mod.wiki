In order to get started helping develop the mod, a few things need to be set up depending on how you wish to help. Following tutorials should help you during the process. 
| Table of Contents |
|-------------------|
| [Running the Mod](#Running-the-Mod) |
| [Textures, Models and Animations](#textures-models-and-animations) |
| [Sounds](#Sounds) |
| [Development Enviroment](#development-enviroment) |

## Running the Mod
If you want to play the Mod on a server, you need to have it installed on your PC and the Server needs to have the Mod installed as well.
You can always download all version of the Mod on our [GitHub](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/releases).
The latest is marked as latest version.

### How to install the Mod on your PC
In order to install the Mod on your PC you need to have fabric installed.
If you don´t have fabric installed you can download it [here](https://fabricmc.net/use/installer/) and follow these steps:
1. Start the fabric launcher
2. Select the Minecraft Version you want to install fabric for and click install
3. Start the Minecraft Launcher, select the fabric profile and start the game
4. Close the game and navigate to the `.minecraft` folder
5. In the `.minecraft` folder you will find a `mods` folder, place the downloaded Mod and the [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) in the folder.
6. Start the game again and the Mod should be installed

If you got fabric already installed or followed the fabric [installation guide](https://docs.fabricmc.net/players/installing-fabric) following steps 4-6 should be enough.
The above steps are for the standard Minecraft Launcher, if you use a different launcher, fabric has instructions for those [here](https://fabricmc.net/use/installer/).

### How to install the Mod on a Server
In order to run the Mod on a Server, the server needs to be a fabric server. You can download the fabric server jar [here](https://fabricmc.net/use/server/).
After you have downloaded the server jar you can follow the following steps to install a local server on your PC with the mod:
1. Create a new folder and place the server jar in it
2. Start the server jar with the following command: `java -Xmx2G -jar fabric-server-mc.1.20.2-loader.0.16.7-launcher.1.0.1.jar nogui`
3. The server will create some files and folders than shut down again.
4. Open the `eula.txt` file and change `eula=false` to `eula=true`
5. Place the mod and the [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) in the `mods` folder
6. Start the server again with the same command as before
7. The server should start, and you can connect to it with your Minecraft Client, to stop the server type `stop` in the console

The above steps are only for a local server, if you use a server host, you need to follow their instructions on how to install fabric mods.

## Textures, Models and Animations
> [!Note]
> We will be updating this guide over time to be a proper step-by-step guide on how to get started but since blockbench has those guides already, the priority is low.

In order to create textures, models and animations for the minecraft it is usually advised to use [blockbench](https://www.blockbench.net/). You can download blockbench for windows, linux and macOS on the [Blockbench Download Page](https://www.blockbench.net/downloads). If you haven´t worked with blockbench yet, we advise reading the [wiki](https://www.blockbench.net/wiki/guides/blockbench-overview-tips/). 

If you are looking for tutorials or other information on creating a model for minecraft java edition, the blockbench [quickstart-guide](https://www.blockbench.net/quickstart) is a good place to start. When working with blockbench, make sure to follow our [texture-guidelines](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Texture-Guidelines).

If you require further assistance don´t hesitate to check out the [support-channel](https://discord.com/channels/1237739289689985138/1283297154076639232) on our discord.

## Sounds
> [!Note]
> Sadly we are not yet able to provide a proper guide on how to get started creating sounds. We will be adding a guide as soon as we can provide one.

## Development Enviroment
> [!Note]
> This guide is meant to explain how you get the mod set up in IntelliJ, it´s based on you already having intelliJ and some average knowledge on how to work with IntelliJ. We are working on an extended guide, that doesn´t require any previous knowledge, but due to the plentyful tutorials on the internet we don´t see it as high priority task.

<!-- https://www.minecraftforum.net/forums/archive/tutorials/931691-minecraft-modding-with-jetbrains-intellij-idea -->
<!-- https://mcreator.net/wiki/working-mcreator-workspaces-intellij-idea -->
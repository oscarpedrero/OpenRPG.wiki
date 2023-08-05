# How to install OpenRPG
> To use the OpenRPG mod on your server, you first need to download the following three mods:

- [BepInExPack V Rising](https://v-rising.thunderstore.io/package/BepInEx/BepInExPack_V_Rising/)
> BepInEx is a general-purpose framework for Unity modding.
> BepInEx is the primary modding interface for all mods from the [V Rising Mod Community](https://discord.gg/vrisingmods).
> For help and support, please visit [here](https://discord.gg/vrisingmods).
- [BloodStone](https://v-rising.thunderstore.io/package/deca/Bloodstone/)
> Bloodstone is a modding library for both client and server mods for V Rising. By itself, it does not do much except allow
> you to reload plugins you've put in the Bloodstone plugins folder.
- [VampireCommandFramework](https://v-rising.thunderstore.io/package/deca/VampireCommandFramework/)
> This is the Command Framework from the [V Rising Mod Community](https://discord.gg/vrisingmods)
> and is required to implement Chat Commands.

### Installation of BepInEx
> Once you have downloaded BepInEx, extract the BepInEx-BepInExPack_V_Rising.zip file.
> You should now have a folder named **"BepInExPack_V_Rising"**.
> Open the folder and copy all the files inside it. Now, add them to your server via FTP.
> Start your server and wait for a moment until everything necessary is installed on your server.

### Installation of BloodStone and VampireCommandFramework
> Once you have downloaded BloodStone and VampireCommandFramework, follow these steps:

1. Extract the contents of both .zip files.
2. Copy the **"VampireCommandFramework.dll"** and **"Bloodstone.dll"** files.
3. Open your FTP software and navigate to the **"BepInEx"** folder.
4. Inside the **"BepInEx"** folder, locate the **"plugins"** subfolder.
5. Paste the two copied .dll files into the **"plugins"** folder.
6. Start your server to allow the necessary installations to take place.
```
Note:
Please note that these instructions assume that you have already completed the [installation of BepInEx]() as mentioned in the previous section. Ensure that you have the required permissions to modify files on your server before proceeding with the installation process.
```


# How to configure OpenRPG

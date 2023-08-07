# How to install OpenRPG

To use the OpenRPG mod on your server, you need to download and install the following three mods:

1. [BepInExPack V Rising](https://v-rising.thunderstore.io/package/BepInEx/BepInExPack_V_Rising/)
> BepInEx is a general-purpose framework for Unity modding.
> BepInEx is the primary modding interface for all mods from the [V Rising Mod Community](https://discord.gg/vrisingmods).
> For help and support, please visit [here](https://discord.gg/vrisingmods).

2. [BloodStone](https://v-rising.thunderstore.io/package/deca/Bloodstone/)
> Bloodstone is a modding library for both client and server mods for V Rising. By itself, it does not do much except allow
> you to reload plugins you've put in the Bloodstone plugins folder.

3. [VampireCommandFramework](https://v-rising.thunderstore.io/package/deca/VampireCommandFramework/)
> This is the Command Framework from the [V Rising Mod Community](https://discord.gg/vrisingmods)
> and is required to implement Chat Commands.

4. OpenRPGAPI
> This is the heart of the [OpenRPG Mod](https://github.com/oscarpedrero/OpenRPG). An API and database that forms the foundation of all OpenRPG mods and Add on's!

### Installation of BepInEx

1. Once you have downloaded BepInEx, extract the contents of the BepInEx-BepInExPack_V_Rising.zip file.
2. You should now have a folder named **"BepInExPack_V_Rising"**.
3. Open the folder and copy all the files inside it.
4. Add these files to your server using FTP (File Transfer Protocol).   *E.g. [FileZilla](https://filezilla-project.org/download.php?type=client)*
5. Start your server and wait for a moment until everything necessary is installed.

### Installation of BloodStone and VampireCommandFramework

1. After downloading BloodStone and VampireCommandFramework, extract the contents of both .zip files.
2. Copy the **"VampireCommandFramework.dll"** and **"Bloodstone.dll"** files from the extracted folders.
3. Open your FTP software and navigate to the **"BepInEx"** folder on your server.
4. Inside the **"BepInEx"** folder, find the **"plugins"** subfolder.
5. Paste the two copied .dll files into the **"plugins"** folder.
6. Start your server to allow the necessary installations to take place.

> Note:
> Please make sure you have already completed the [installation of BepInEx](https://github.com/oscarpedrero/OpenRPG/wiki/Tutorial-and-Help#how-to-install-openrpg) as mentioned in the previous section.
> Ensure that you have the required permissions to modify files on your server before proceeding with the installation process.

```
Great, you have now fulfilled all prerequisites for the OpenRPG mod! *Thumbs Up*
```

### Installation of OpenRPG

1. Now, download the OpenRPG mod and extract the .zip file.
2. Copy the **"OpenRPG.dll"** file that you obtained after extracting the files.
3. Open your FTP software and navigate back to the **"BepInEx"** folder on your server.
4. Inside the **"BepInEx"** folder, locate the **"plugins"** subfolder.
5. Paste the **"OpenRPG.dll"** file into the **"plugins"** folder.
6. Start your server again and wait for all the necessary data to be created.
7. Stop the server and navigate to the **"BepInEx"** folder, then go to **"config"**.
8. Here, you can now customize all your mods individually.

```
Congratulations, you have now done everything to use the OpenRPG mod! *Thumbs Up*
```

# How to configure OpenRPG

Configuration steps may vary depending on the mod and the specific server setup. It is recommended to refer to the official documentation or support channels for OpenRPG to find detailed instructions on how to configure the mod for your server.

For further assistance and help with OpenRPG configuration, you can visit the [OpenRPG wiki](https://github.com/oscarpedrero/OpenRPG/wiki) or join the [V Rising Mod Community Discord](https://discord.gg/vrisingmods) for support and discussions.
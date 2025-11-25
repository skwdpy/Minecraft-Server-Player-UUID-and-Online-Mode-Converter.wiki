A basic `Info.json` contains the following parameters:

`{
    "root_dir":"D:/MCServer",
    "changeUUID_folder_name":
    [
        {
            "name":"world/advancements",
             "change_content":false
        }
    ],
  "player":
        [
        {
            "name": "Example_name",
            "Online_UUID":"00000000-0000-0000-0000-000000000000",
            "Offline_UUID":"11111111-1111-1111-1111-111111111111"
        }
]`


* `root_dir` is the root directory of the server. In the example above, the server files are located in the directory `D:/MCServer`.

* `changeUUID_folder_name` is a list of directories where player UUIDs need to be modified. Here:

   > `name` specifies the folder name and its location within the server directory for the files whose names need to be changed. In the example, the files to be renamed are located in `world/advancements` within the server. The full path is `D:/MCServer/world/advancements`.

   **Special Note: The file path must use forward slashes "/" instead of backslashes "\\", otherwise the program cannot recognize it!**

   > `change_content` indicates whether the contents of these files to be renamed also contain player UUID-related strings that need modification. If set to `true`, the program will additionally read the file data to find information related to the player UUID and modify it according to the information listed under `player`.


* `player` contains player information. Here:

   >`name` is the player's nickname. In the example, the player's nickname is `Example_name`.

   >`Online_UUID` is the player's UUID when the server has `online-mode=true` (authentication enabled). `Offline_UUID` is the player's UUID when the server has `online-mode=false` (authentication disabled).
   > > **Note:**
   > > * **This must be for the same server and the player must be operating from the same client machine; otherwise, the offline UUID might differ.**
   > > * **If the player does not have a Minecraft account, you can manually create an `Online_UUID` and fill it in above. If there are multiple players without Minecraft accounts, different `Online_UUID`s must be created for each. Otherwise, the program will malfunction.**
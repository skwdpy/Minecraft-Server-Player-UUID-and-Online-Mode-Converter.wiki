一个基本的Info.json内参数如下所示：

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

* `root_dir`是服务器的根目录，上述示例中服务器文件位于目录`D:/MCServer`内

   > **需要将目录参数改为实际服务器的目录**

* `changeUUID_folder_name`是需要修改玩家UUID的目录清单，其中

   > `name`是需要填写要改的文件所在的文件夹名和其在服务器目录中的位置，示例中需要修改文件名的文件位于服务器中`world/advancements`内，完整地址是`D:/MCServer/world/advancements`

   **特别注意：以上文件路径必须用“/”而不是“\”，否则程序无法识别！**
   
   > `change_content`是指这些要改名的文件内部是否也有玩家UUID相关字符要修改，如果为`ture`，程序会额外读取文件内的数据查找有关玩家UUID的信息，并根据下方`player`的信息对照修改


* `player`为玩家信息，其中

   >`name`是玩家昵称，示例中玩家昵称为`Example_name`

   >`Online_UUID`是玩家在服务器online-mode=true（开启正版验证）时的UUID，`Offline_UUID`是玩家在服务器online-mode=false（关闭正版验证）时的UUID
   > > **注意:**
   > > * **必须是同一服务器，并且玩家在同一客户机上操作，否则离线UUID有可能不同**
   > > * **如果玩家没有正版MC账号，可以人工编写一个`Online_UUID`填充在上面，如果存在多个没有正版MC账号的玩家，需要编写不同的`Online_UUID`。否则程序会故障**
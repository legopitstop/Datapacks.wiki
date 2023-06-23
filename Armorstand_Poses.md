This datapack adds poses to armor stands like bedrock edition. Redstone is the same as bedrock. (if Redstone doesn't work like bedrock let me know.)

## Features
- Redstone compatible
- Armor stands now have arms
- API to add your own poses (Read more below)

## Builtin Poses 
| Power | Desc      |
| ----- | --------- |
| 01    | default   |
| 02    | none      |
| 03    | solemn    |
| 04    | Athena    |
| 05    | brandish  |
| 06    | honor     |
| 07    | entertain |
| 08    | salute    |
| 09    | riposte   |
| 10    | zombie    |
| 11    | can_can_1 |
| 12    | can_can_2 |
| 13    | hero      |
| 14    | default   |
| 15    | default   |

## Create your own poses
1. First you must create the function tag `data/armor_stand/tags/functions/register_poses.json` in your datapack. This should link to your MCFUNCTION file that will contain all the armor stand poses that should be registered. In this example, we will name it "example:armor_stand_poses"
```json
{
    "values": [
        "example:armor_stand_poses"
    ]
}
```

2. Now in the created MCFUNCTION file that you just created you can add your armor stand poses.
```mcfunction
data modify storage armor_stand:poses poses append value {power: 1, id: "example", display_name: '{"text": "Example Pose"}', Pose:{Body:[0f,0f,0f],Head:[0f,0f,0f],LeftArm:[-10f,0f,-10f],LeftLeg:[-1f,0f,-1f],RightArm:[-15f,0f,10f],RightLeg:[1f,0f,1f]}}
```
- `id` - ID of the pose. Saved and used to locate the next pose in the list.
- `display_name` - The user-friendly name of the pose. Supports [Raw JSON text](https://minecraft.fandom.com/wiki/Raw_JSON_text_format).
- `power` - (NOT IMPLEMENTED) Will determine the Redstone power level to trigger this pose.
- `Pose` - Rotation values of the armor stand pose data. [Armor Stand Generator](https://haselkern.com/Minecraft-ArmorStand/)

3. After you've added all your poses save the MCFUNCTION file and run `/reload` in-game to update the file. Now run `/function armor_stand:reload` to reload all poses.

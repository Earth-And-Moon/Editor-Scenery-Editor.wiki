A global node that defines settings. Only one of this node should exist. ESE takes whichever settings node it finds first if multiple exist. This is untested behavior.

A **EDITORSCENERYEDITOR_SETTINGS** node can contain these values:

| Name                                 | Type                                 | Explanation                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| defaultSceneryVAB                    | string                               | Name of default scenery when entering VAB. |
| defaultScenerySPH                    | string                               | Name of default scenery when entering SPH. |
| iconPath                             | path relative to GameData            | Path to mod toolbar button icon. |
| debug                                | boolean (true or false)              | Whether Log output is enabled or not. |

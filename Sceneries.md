Sceneries are presets that a user can choose from in the scenery selector opened by clicking the toolbar icon in the VAB or SPH.


An unlimited number of **EDITORSCENERY** nodes can contain these values:

| Name                                 | Type                                 | Explanation                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| name                                 | string                               | A **unique** internal name for this scenery. |
| title                                | string                               | A localizable visible title for the user. |
| editor                               | string (vab, sph or any)             | Which editor this scenery can be selected in. |
| hideStockEditor                      | boolean (true or false)              | Whether to hide the stock VAB or SPH building. |
| hideStockScenery                     | boolean (true or false)              | Whether to hide the stock VAB or SPH scenery (outside of the building). |
| GAMEOBJECT                           | node (unlimited)                     | Defines individual objects to spawn into the scenery. See below. |
| SETTINGS                             | node (one)                           | Defines additional settings related to camera and construction limits. See below. |

An unlimited number of **GAMEOBJECT** subnodes inside **EDITORSCENERY** can contain these values:

| Name                                 | Type                                 | Explanation                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| name                                 | string                               | A name for this GameObject, recommended when using this as a parent. |
| parent                               | string                               | A name of (any) another GameObject to use as parent. If not defined, reparents to a shared game object located at the origin of the scene. Does not have to be a game object defined by this scenery, so this can be added to the camera or whatever (**VAB camera pivot** and **SPH camera pivot**). |
| requireParentActive                  | boolean (true or false)              | Whether **parent** game object must be active to reparent. If it is not, then this game object will be not be spawned. |
| model                                | path relative to GameData            | Path to a model to use for this game object, similar to PART definitions. |
| position                             | Vector3 (x, y, z) of floats          | Local position. |
| rotationEuler                        | Vector3 (x, y, z) of floats (deg)    | Local rotation as Euler angles. |
| rotation                             | Quaternion (x, y, z, w) of floats    | Local rotation. If this and Euler angles are defined, this enjoys higher priority. |
| scale                                | Vector3 (x, y, z) of floats          | Local scale for this game object. |

One **SETTINGS** subnode inside **EDITORSCENERY** can contain these values:

| Name                                 | Type                                 | Explanation                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| cameraMinHeight                      | float                                | Minimum vertical height of the camera in the editor. |
| cameraMaxHeight                      | float                                | Maximum vertical height of the camera in the editor. |
| cameraMinDistance                    | float                                | Minimum zoom distance of the camera. |
| cameraMaxDistance                    | float                                | Maximum zoom distance of the camera. |
| cameraMinPitch                       | float (radians)                      | Minimum camera pitch angle. |
| cameraMaxPitch                       | float (radians)                      | Maximum camera pitch angle. |
| constructionBoundsCenter             | Vector3 (x, y, z) of floats          | Center of the construction bounds. Together with the value below, these create a Bounds object. |
| constructionBoundsExtents            | Vector3 (x, y, z) of floats          | Extents of the construction bounds. |
| rootPartSpawnPoint                   | Vector3 (x, y, z) of floats          | Spawn position of the root part. |
| vesselRotationEuler                  | Vector3 (x, y, z) of floats (deg)    | Spawn orientation of newly spawned parts. This is used in stock to orient the ships in the SPH differently than in the VAB. |
| vesselRotation                       | Quaternion (x, y, z, w) of floats    | Same as above, but as quaternion. Takes priority if Euler angles are specified too, consistenly with GAMEOBJECTs. |
| cameraMaxDisplaceX                   | float                                | **ONLY RELEVANT IN SPH, IGNORED IN VAB**. Maximum sideway movement of camera in X direction. |
| cameraMaxDisplaceZ                   | float                                | **ONLY RELEVANT IN SPH, IGNORED IN VAB**. Maximum sideway movement of camera in Z direction. |

If multiple SETTINGS nodes exist, whichever is first found by the parser takes effect.
# Tutorial 1 Assets

> 📥 
> 
> [Tutorial 1 Assets](https://github.com/FUSEEProjectTeam/Fusee/wiki/Files/Tutorial_1_Assets/Tut1_Assets.zip)


## Requirement: FUSEE Blender Add-on for Blender

To use the FUSEE Blender Add-on you need to install and enable it for instructions click on the following link [Install FUSEE Blender Add-on](http://fusee3d.org/getting-started/install-fusee.html#installenable-the-fusee-export-add-on-within-blender)

### Features of the FUSEE exporter

With the FUSEE Blender Add-on for Blender, some features that are possible in Blender can be exported as FUSEE content. What exactly these are is described in the [FUSEE Exporter Blender Add on](FUSEE-Exporter-Blender-Add-on.html) - here is a short summary:
  - Parent-child relationships of Blender objects as hierarchies of [SceneNode](https://fusee3d.org/api/Fusee.Engine.Core.Scene.SceneNode.html) instances.
  - The names of the Blender objects as the `Name` property of the respective [SceneNode](https://fusee3d.org/api/Fusee.Engine.Core.Scene.SceneNode.html) object
  - 3D geometries as `mesh`
    - corner positions (`vertices`)
    - Normals (`Normals`) depending on the" Smooth / Flat "setting
    - Texture coordinates (`UVs`)
    - Areas divided into triangles (`Triangles`)
  - Position, rotation and scaling relative to the parent settings and
    to the coordinate origin (pivot point) as [Transform](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Transform.html)
  - Colors from the Blender material settings for Principled BSDF or Diffuse BSDF Nodes

## Models as assets

Content that was not created by programming is usually called _Assets_ in 3D real-time environments (game engines). In a FUSEE application, assets in the form of Blender 3D scenes exported as .fus files can be integrated as follows.

- Creates a scene in Blender 
- Exports the scene as a .fus file
- Copy the .fus file into the "Assets" subfolder of your FUSEE project

Assets added in this way can then be accessed in a FUSEE application using the method [AssetStorage.Get<>()](https://fusee3d.org/api/Fusee.Base.Core.AssetStorage.html#Fusee_Base_Core_AssetStorage_GetAsset__1_System_String_). The method must be written in angle brackets (`<>`), the type and the name must be passed in the method parameter list (`()`).

In our case, a .fus file always contains an object of the type [SceneContainer](https://fusee3d.org/api/Fusee.Engine.Core.Scene.SceneContainer.html).
The name of the asset corresponds to the file name (WITH file name extension).

> 👨‍🔧 **TODO**
> - Replaces the call in the [Init()](https://fusee3d.org/api/Fusee.Engine.Core.RenderCanvas.html#Fusee_Engine_Core_RenderCanvas_Init) method
>   ``` C #
>   _scene = CreateScene();
>   ```
> - through
>   ``` C #
>   _scene = AssetStorage.Get<SceneContainer>("CubeCar.fus");
>   ```
> - If necessary, replace the name "CubeCar.fus" with the name of your own file.
>
> - Since `CreateScene ()` is no longer called, `_baseTransform` is not called either more initialized. Comment on the line for now
> 
>   ``` C #
>   // _baseTransform.Rotation = new float3(0, M.MinAngle (TimeSinceStart), 0);
>   ```
> - simply from (prefix `//`).

The scene now consists of the content of the `.fus` file created in Blender.

![Blender next to FUSEE](Images/Create-Assets-with-Blender/BlenderFusee.png)

To better understand how the FUSEE Blender Add-on creates the scene,
let's look at the contents of the .fus file after loading it in the application.

![Blender next to FUSEE](Images/Create-Assets-with-Blender/Hierarchies.png)

Here can you see the hierarchies of Fusee and Blender. As you can see they are the same.


In order to change our object interactively, e.g. colors, positions, rotations, we want to be able to access individual components.

Since we no longer create the scene in the code itself, we have to define the components to which the we want to access. We can do that by take advantage of the hierarchy, for example, access the third grandchildren object in the first child of the fifth Object in the scene.

However, it is easier to identify the objects by their names and after loading them The scene simply looks for the components in the objects whose names we know.

#### Change position / rotation / orientation
For example, to find transform component of the right rear wheel in the above example scene, it can be searched for in the scene using the following call in the [Init()](https://fusee3d.org/api/Fusee.Engine.Core.RenderCanvas.html#Fusee_Engine_Core_RenderCanvas_Init) method and saved in the `_rightRearTransform` field:

``` C #
  private Transform _rightRearTransform;
...
  _rightRearTransform = _scene.Children.FindNodes(node => node.Name == "RightRearWheel")?.FirstOrDefault()?.GetTransform();
```

The statement put together in one line says something like:

- Comb through the hierarchy of all objects in the scene [_scene.Children.FindNodes](https://fusee3d.org/api/Fusee.Xene.SceneFinderExtensions.html#Fusee_Xene_SceneFinderExtensions_FindNodes__1___0_System_Predicate___0__).
- Search for nodes whose name is "RightRearWheel" (`node => node.Name ==" RightRearWheel "`)
- Of the nodes found in this way, take the first one, if one exists (`.FirstOrDefault ()`).
- Deliver the transform component contained there ([.GetTransform ()](https://fusee3d.org/api/Fusee.Engine.Core.Scene.SceneExtensions.html#Fusee_Engine_Core_Scene_SceneExtensions_GetTransform_Fusee_Engine_Core_Scene_SceneNode_System_Int32_))

The strange-looking "`? .` "operators are called _Elvis-Operator_. And mean
that only the object returned in the preceding call should be accessed,
if one actually exists, otherwise `null` should be returned.
So if no object was found, that has the name you are looking for OR an object was found but doesn't have a transform component, the entire call results in `_rightRearTransform` being assigned the value` null`
and not in a crash because an attempt was made to look for a
Transform component.

#### Change colors

If a material has been assigned to an object in Blender, it has a [SurfaceEffect](https://fusee3d.org/api/Fusee.Engine.Core.Effects.SurfaceEffect.html) component when it is exported via the FUS exporter when imported into FUSEE. These can be used to change the coloring parameters such as the diffuse color:

``` C #
  private SurfaceEffect _rightRearEffect;
...
  _rightRearEffect = _scene.Children.FindNodes(node => node.Name == "RightRearWheel")?.FirstOrDefault()?.GetComponent<SurfaceEffect>();
  _rightRearEffect.SurfaceInput.Albedo = (float4)ColorUint.OrangeRed;
```

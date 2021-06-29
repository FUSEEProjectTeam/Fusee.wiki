# Light

## Types

In FUSEE we are capable to place various light sources in the scene by using [LightComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html). They can be of the following  [LightTypes](https://fusee3d.org/api/Fusee.Base.Common.LightType.html):

### Universal properties

Other useful properties of the [LightComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html) are [Active](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html#Fusee_Engine_Core_Scene_Light_Active), [Color](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html#Fusee_Engine_Core_Scene_Light_Color) and [Strength](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html#Fusee_Engine_Core_Scene_Light_Strength).

## Position and Direction

As described above, some light types need a position and/or a direction to light the scene in the intended way. Those are not properties of the [LightComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html) itself, but calculated based on the [TransformComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Transform.html), associated with the light. This enables us to use one [LightComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html) multiple times in the scene graph. 

The position of the light in world space -- if used in a Scene Graph, also relative to the parent node -- is simply set by the translation property of the [TransformComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Transform.html).

The default direction of a light is the positive z-axis of the world space. To change it, we need to add a rotation to the [TransformComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Transform.html). For example: if we set a rotation of 90 degree around the positive x-axis, the lights direction will become equal to the negative y axis.

Exemplary setup of a spot light:

```C#
var blueSpotLightComponent = new LightComponent() 
{ 
    Type = LightType.Spot, 
    Active = true, 
    Color = new float4(0, 0, 1, 1), 
    MaxDistance = 100, 
    OuterConeAngle = 25, 
    InnerConeAngle = 5
};

var blueSpotLight = new SceneNodeContainer()
{
    Name = "blueLight",
    Components = new List<SceneComponentContainer>()
    {
        new TransformComponent()
        { 
            Translation = new float3(-5, 10, 0),
            Rotation = new float3(M.DegreesToRadians(90), 0, 0)
        },
        blueSpotLightComponent,
    }
},
```

## Differences between forward and deferred rendering

> 💡 **Note:** The **forward** rendering pipeline supports **eight** light sources at the most!  
 Further lights will simply not be rendered.   

In the deferred pipeline the number of lights is only limited by our hardware.

## Shadow

> 💡 **Note:** Shadow casting is only available in the **deferred** pipeline!  
See the [Deferred Rendering Page](Deferred-Rendering) on how to use it.

FUSEE is able to render shadows for every light in the scene. For this the engine uses _Shadow Mapping_. In short this done as follows:

For every light source  

1. render a depth map (= shadow map) of the scene from the light's position. For spot and point lights this will be the position given in the [TransformComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Transform.html). For parallel lights it is calculated internally.

In the lighting pass  

2. transform the position into light space.
3. Check whether the position's z value is lesser or greater than the associated texel of the shadow map. If it is greater, this fragment lies in shadow.

For further information and OpenGL implementation details refer to this [tutorial](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping) on learnopengl.com.  

To enable shadow casting for a specific light, we need to set the property [IsCastingShadows](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html#Fusee_Engine_Core_Scene_Light_IsCastingShadows) of the [Light](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html) to ``true``. Furthermore it may be possible to adjust the [Bias](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html#Fusee_Engine_Core_Scene_Light_Bias) of the [LightComponent](https://fusee3d.org/api/Fusee.Engine.Core.Scene.Light.html).

### Bias

The bias can have a massive impact on the quality of the shadow. 

If it is too small it can lead to incorrect self shadowing or shadow acne.  
If it is to big, peter panning (the shadow isn't attached to associated object anymore) or light leaking can occur.

In the event that we do not see a shadow, but are sure that we have set all parameters of the light correctly, this may also be due to a incorrect bias. Try playing around with it to get the best results in terms of shadow quality.

### Shadow Map resolution

We can choose the resolution of the shadow maps in the [SceneRendererDeferred](https://fusee3d.org/api/Fusee.Engine.Core.SceneRendererDeferred.html) by setting the value of [ShadowMapRes](https://fusee3d.org/api/Fusee.Engine.Core.SceneRendererDeferred.html#Fusee_Engine_Core_SceneRendererDeferred_ShadowMapRes).  
The higher the resolution we choose the clearer the shadow will appear, because we have a better texel to fragment assignment (step three of the short description above).  
Keep in mind, that a higher resolution may have an impact on the performance of the application.

### Cascades Shadow Mapping - shadows for parallel lights

If we encounter bad quality shadows coming from parallel lights (like those seen in the picture below), it may help to increase the [numberOfCascades](https://fusee3d.org/api/Fusee.Engine.Core.SceneRendererDeferred.html#Fusee_Engine_Core_SceneRendererDeferred_NumberOfCascades) in the [SceneRendererDeferred](https://fusee3d.org/api/Fusee.Engine.Core.SceneRendererDeferred.html). This will increase the number of shadow maps that are created for each parallel light. A number to great may result in performance loss. 

### [TLDR] Background

As described above, parallel lights light the whole scene. In the basic shadow mapping algorithm we would have one shadow map with (in a worst case scenario) 512 x 512 pixel that needs to cover a big scene, maybe spanning several kilometers in world space - or at least the part of it, that is inside the viewing frustum, which can also have a big volume. This leads to shadows with a very bad quality as seen in the picture below.

![Un-cascaded shadow](https://raw.githubusercontent.com/wiki/FUSEEProjectTeam/Fusee/Images/Light-and-Shadow/noCascade.jpg)

We can also see, that the farther away a point is from our point of view, the less noticeable the bad quality gets. This leads to the idea of Cascaded Shadow Mapping.  

With this, the viewing frustum is split into _n_ cascades, here given by the [numberOfCascades](https://fusee3d.org/api/Fusee.Engine.Core.SceneRendererDeferred.html#Fusee_Engine_Core_SceneRendererDeferred_NumberOfCascades). The algorithm used to split the frustum is [Parallel-Split Shadow Maps](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch10.html). 

For each cascade the algorithm calculates the axis aligned bounding box, which encloses the cascade. This bounding box is used as the (orthographic) viewing frustum for rendering the shadow map for this cascade. This results in shadow maps with a better texel to fragment assignment, because each shadow map only displays a subset of the scene. 

The picture below shows the cascades (C0 - C2) and the bounding boxes (green).

![Frustum and Cascades](https://raw.githubusercontent.com/wiki/FUSEEProjectTeam/Fusee/Images/Light-and-Shadow/cascades.png)

In the lighting pass, the shader determines the correct cascade for each fragment and calculates the shadow according to the shadow map associated with this cascade. Note that it is okay if the bounding boxes intersect, as long as the shader chooses one of the shadow maps.

In the case shown above the quality is improved significantly by using three cascades:

![Three cascades](https://raw.githubusercontent.com/wiki/FUSEEProjectTeam/Fusee/Images/Light-and-Shadow/threeCascades.jpg)



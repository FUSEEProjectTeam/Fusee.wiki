#WARNING
This page is outdated. Currently only a single light is supported. Multipass lighting is on the way. The render context support for muliple lights is deprecated.

***


RenderContext contains some methods to define up to 8 lights, which are used by some shaders.
The Lights are represented by index 0 - 7 and have the following setable properties.

Description: Set the light status of the specific light

`RC.SetLightActive(lightIndex, float status);`
* For Use of a diretional light, set status to 1
* For Use of a point light, set status to 2
* For Use of a spot light, set status to 3
* To turn off the light, set status to 0


Description: Sets the diffuse color of the specific light

`RC.SetLightDiffuse(lightIndex, float4 DiffuseColor);`


Description: Sets the ambient color of the specific light

`RC.SetLightAmbient(lightIndex, float4 AmbientColor);`


Description: Sets the specular color of the specific light

`RC.SetLightSpecular(lightIndex, float4 SpecularColor);`


Description: Sets the position of the specific light in view coordinates

`RC.SetLightPosition(lightIndex, float3 position);`


Description: Sets the direction of the specific light in view coordinates

`RC.SetLightDirection(lightIndex, float3 direction);`


Description: Sets the opening angle of the specific light in degree (only for spot light)

`RC.SetLightSpotAngle(lightIndex, float angle);`



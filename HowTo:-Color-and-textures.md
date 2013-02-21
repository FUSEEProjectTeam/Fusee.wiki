Set a variable from type IShaderParam for each color respectively texture. And set variables for each of your objects from type ImageData and ITexture. Load the Image data for each ImageData variable. Create the Images in the ITexture Variable. Now you can map it on objects and render the meshs.

> Samplecode:
> protected IShaderParam VColorParam;
>
> protected IShaderParam texture_planet;
> protected ImageData erde, mars, venus, sun, mercury;
> protected ITexture tex_erde, tex_mars, tex_sun, tex_venus, tex_mercury;
> VColorParam = sp.GetShaderParam("vColor");
>
> texture_planet = sp.GetShaderParam("texture_planet");
>
> //load the texture
> sun = RC.LoadImage("Assets/sun_tex.png");
> mercury = RC.LoadImage("Assets/mercury.jpg");
> venus =  RC.LoadImage("Assets/venus.jpg");
> erde = RC.LoadImage("Assets/earth.jpg");
> mars = RC.LoadImage("Assets/mars.jpg");
>
> //mapping
> tex_erde = RC.CreateTexture(erde);
> tex_mars = RC.CreateTexture(mars);
> tex_sun = RC.CreateTexture(sun);
> tex_mercury = RC.CreateTexture(mercury);
> tex_venus = RC.CreateTexture(venus);
>
> RC.ClearColor = new float4(1, 1, 1, 1);
>
> //set the texture on model
> RC.SetShaderParamTexture(texture_planet, tex_sun);
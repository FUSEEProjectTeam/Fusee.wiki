**Preparation**

Before you start Fusee, you need the following software:

* Microsoft Visual Studio
* 3D modeling software (Blender, Cinema 4D)
* Git / Github / Smart Git (optional)
* C# experience


**Download**

**Download it with Git**

Use your Git Software and download Fusee with the following Link:

     https://github.com/FUSEEProjectTeam/Fusee.git

***

**Download it without Git**

Download Fusee as a zip-file with the following Link:

    https://github.com/FUSEEProjectTeam/Fusee/archive/develop.zip

**Start the engine**

Open your Fusee directory and open the path src/Engine. By starting Engine.sln, you will start the engine.

**Insert the template in Visual Studio**

Switch to this path: Fusee\GitProjectHelp\Project Templates. There is a folder named “FuseeExamplesApp”. Zip the content in the template folder (e.g. FuseeExamplesApp) and name it as the folder. Copy the zip file to C:\Users\[user name]\My Documents\Visual Studio [Version]\Templates\ProjectTemplates\Visual C#\FUSEE\. Open Visual Studio and load the FUSEE engine. You can now use the template to add w projea nect via the "Add -> New Project" dialog.

Start a new project
Click on File -> New -> New Project.
![new project](http://webuser.hs-furtwangen.de/~meierinh/Fusee_Bilder/NewProject.png)

Then choose a name for your project and click ok.

![new Fusee project](http://webuser.hs-furtwangen.de/~meierinh/Fusee_Bilder/NewFuseeProject.png)

        public override void Init()
       {
           // is called on startup
       }
In the init function, you will initialize what starts, when you compile the programm.

        public override void RenderAFrame()
       {
           // is called once a frame
       }
The RenderAFrame function changes the current image and variable change during the term.

        public override void Resize()
       {
           // is called when the window is resized
           RC.Viewport(0, 0, Width, Height);

           var aspectRatio = Width / (float)Height;
           RC.Projection = float4x4.CreatePerspectiveFieldOfView(MathHelper.PiOver4, aspectRatio, 1, 10000);
       }
The resize function changes the image, when you change the window size.



       public static void Main()
       {
           var app = new FuseeExampleApp1();
           app.Run();
       }
The main function will start the programm.

**Objects in Fusee**
Create a model in a 3D modeling program of your choice. Export it as a Wavefront and rename it so that the ending looks like this. NAME.obj.model.
![Export to Wavefront](http://webuser.hs-furtwangen.de/~meierinh/Fusee_Bilder/wavefront.png)

Then go in your Project directory, into the Assets Folder and insert the file. Then open your project in Visual Studio. Open the Assets Folder in Visual Studio, too. Select the file. In the properties box are the properties of the selected file. Change in output_directory from “not copy” to “if new copy”.
![copy](http://webuser.hs-furtwangen.de/~meierinh/Fusee_Bilder/kpierenwennneuer.png)

**Shader**

Write 2 globle shader. They will be used in the hole class. A vertex shader and a pixel shader.

       protected string Vs = @"
            #version 120

           /* Copies incoming vertex color without change.
            * Applies the transformation matrix to vertex position.
            */

           attribute vec2 fuUV;

           attribute vec4 fuColor;
           attribute vec3 fuVertex;
           attribute vec3 fuNormal;
           
           

           varying vec4 vColor;
           varying vec3 vNormal;
           varying vec2 vUV;
       
           uniform mat4 FUSEE_MVP;
           uniform mat4 FUSEE_ITMV;

           void main()
           {
               vUV = fuUV;
               gl_Position = FUSEE_MVP * vec4(fuVertex, 1.0);
               // vColor = vec4(fuNormal * 0.5 + 0.5, 1.0);
               // vec4 norm4 = FUSEE_MVP * vec4(fuNormal, 0.0);
               // vNormal = norm4.xyz;
               vNormal = mat3(FUSEE_ITMV) * fuNormal;
           }";

       protected string Ps = @"
            #version 120

           /* Copies incoming fragment color without change. */
           #ifdef GL_ES
               precision highp float;
           #endif
       
           uniform vec4 vColor;
           varying vec3 vNormal;

           //Variablen für Texturen im Pixelshader
           uniform sampler2D texture_planet;
           varying vec2 vUV;
                       


           void main()
           {
               

               gl_FragColor = texture2D(texture_planet, vUV) ; //vColor * dot(vNormal, vec3(0, 0, 1));
           }";

**Meshs in Fusee (Code)**

Now you have to set the globale variables to get to the methods from all the models and anglevariable.

//Variables for the angles
       private static float _angleHorz = 0.0f, _angleVert = 0.0f, _angleVelHorz = 0, _angleVelVert = 0, _rotationSpeed = 10.0f, _damping = 0.95f;
       //Variables for the models
       protected Mesh Mesh, MeshFace;
       protected ImageData Mesh_ID, Face_ID;
       //Variable for a color.
       protected IShaderParam VColorParam;


The variables, models and shades going to be initialized. This happens in the init method.

         _angleHorz = 0;
           _rotationSpeed = 10.0f;
           ShaderProgram sp = RC.CreateShader(Vs, Ps);
           RC.SetShader(sp);
           VColorParam = sp.GetShaderParam("vColor");
           RC.ClearColor = new float4(1, 1, 1, 1);

In this method you write how the model reacts then you move the mouse and in which angle you can see it.


RC.Clear(ClearFlags.Color| ClearFlags.Depth);

           
           if (In.IsButtonDown(MouseButtons.Left))
           {
               _angleVelHorz = _rotationSpeed * In.GetAxis(InputAxis.MouseX) * (float) DeltaTime;
               _angleVelVert = _rotationSpeed * In.GetAxis(InputAxis.MouseY) * (float) DeltaTime;
           }
           else
           {
               _angleVelHorz *= _damping;
               _angleVelVert *= _damping;
           }
           _angleHorz += _angleVelHorz;
           _angleVert += _angleVelVert;

The same you do with the keyboard. To the key codes are used.
There you need the key codes .

           if (Input.Instance.IsKeyDown(KeyCodes.Left))
           {
               _angleHorz -= _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Right))
           {
               _angleHorz += _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Up))
           {
               _angleVert -= _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Down))
           {
               _angleVert += _rotationSpeed * (float)Time.Instance.DeltaTime;
           }

Now this should affect the hole model.
The local coordinates of your model going to be changed by muliply the rotationmatrix and the time of tapping the key.  
The colors of the model going to be set as a Shader with RGB parameter.
Finally the model going to render.

           RC.ModelView = mtxRot * float4x4.CreateTranslation(-100, 0, 0) * mtxCam;
           //colordecloration
           RC.SetShaderParam(VColorParam, new float4(0.5f, 0.8f, 0, 1));
           RC.Render(Mesh);

           RC.ModelView = mtxRot * float4x4.CreateTranslation(100, 0, 0) * mtxCam;
           //colordecloration
           RC.SetShaderParam(VColorParam, new float4(0.8f, 0.5f, 0, 1));
           RC.Render(MeshFace);
           Present();

**Textures**

To create the textures you need the shader to manage the variables.

        //Pixel and Vertex Shader
       protected string Vs = @"
            #ifndef GL_ES
              #version 120
           #endif

           /* Copies incoming vertex color without change.
            * Applies the transformation matrix to vertex position.
            */

           attribute vec4 fuColor;
           attribute vec3 fuVertex;
           attribute vec3 fuNormal;
           attribute vec2 fuUV; //for texture
       
           varying vec4 vColor;
           varying vec3 vNormal;
           varying vec2 vUV; //for texture
       
           uniform mat4 FUSEE_MVP;
           uniform mat4 FUSEE_ITMV;

           void main()
           {
               gl_Position = FUSEE_MVP * vec4(fuVertex, 1.0);
               // vColor = vec4(fuNormal * 0.5 + 0.5, 1.0);
               // vec4 norm4 = FUSEE_MVP * vec4(fuNormal, 0.0);
               // vNormal = norm4.xyz;
               vNormal = mat3(FUSEE_ITMV) * fuNormal;
               vUV = fuUV; //for texture
           }";

       protected string Ps = @"
            #ifndef GL_ES
              #version 120
           #endif

           /* Copies incoming fragment color without change. */
           #ifdef GL_ES
               precision highp float;
           #endif
       
           uniform sampler2D texture1; //for texture
           uniform vec4 vColor;
           varying vec3 vNormal; //for texture
           varying vec2 vUV;

           void main()
           {
               gl_FragColor = texture2D(texture1, vUV); //for texture
           }";

To set the data from the textures to map the meshes you’ll going to need variables from type IShaderParam, ImageData and ITexture. In the following examples you use 2 different variables. To do that you need to set a new variable.

       protected IShaderParam VColorParam;
       protected IShaderParam _vTextureParam;
       protected ImageData _imgData1;
       protected ImageData _imgData2;
       protected ITexture _iTex1;
       protected ITexture _iTex2;



The new created variables get the textures, shaders and the function to create the textures. Next the textures get mapped to the mesh with the RenderAFrame-function.

           _vTextureParam = sp.GetShaderParam("texture1");

           _imgData1 = RC.LoadImage("Assets/world_map.jpg");
           _imgData2 = RC.LoadImage("Assets/cube_tex.jpg");

           _iTex1 = RC.CreateTexture(_imgData1);
           _iTex2 = RC.CreateTexture(_imgData2);

        //RenderAFrame
        //mapping
           RC.SetShaderParamTexture(_vTextureParam, _iTex1);
           RC.Render(Mesh);

           RC.ModelView = mtxRot * float4x4.CreateTranslation(100, 0, 0) * mtxCam;
          
           //mapping
           RC.SetShaderParamTexture(_vTextureParam, _iTex2);

**Code**

    The whole Code.

    using System.IO;
    using Fusee.Engine;
    using Fusee.Math;

    namespace Examples.Simple
    {
    public class Simple : RenderCanvas
    {
       //Pixel and Vertex Shader
       protected string Vs = @"
            #ifndef GL_ES
              #version 120
           #endif

           /* Copies incoming vertex color without change.
            * Applies the transformation matrix to vertex position.
            */

           attribute vec4 fuColor;
           attribute vec3 fuVertex;
           attribute vec3 fuNormal;
           attribute vec2 fuUV; //for texture
       
           varying vec4 vColor;
           varying vec3 vNormal;
           varying vec2 vUV; //for texture
       
           uniform mat4 FUSEE_MVP;
           uniform mat4 FUSEE_ITMV;

           void main()
           {
               gl_Position = FUSEE_MVP * vec4(fuVertex, 1.0);
              
               vNormal = mat3(FUSEE_ITMV) * fuNormal;
               vUV = fuUV; //for texture
           }";

       protected string Ps = @"
            #ifndef GL_ES
              #version 120
           #endif

           /* Copies incoming fragment color without change. */
           #ifdef GL_ES
               precision highp float;
           #endif
       
           uniform sampler2D texture1; //for texture
           uniform vec4 vColor;
           varying vec3 vNormal; //for texture
           varying vec2 vUV;

           void main()
           {
               gl_FragColor = texture2D(texture1, vUV); //for texture
           }";
       //angle variable
       private static float _angleHorz = 0.0f, _angleVert = 0.0f, _angleVelHorz = 0, _angleVelVert = 0, _rotationSpeed = 10.0f, _damping = 0.95f;
       //modell variable
       protected Mesh Mesh, MeshFace;
       //variable for color
       protected IShaderParam VColorParam;
       protected IShaderParam _vTextureParam;
       protected ImageData _imgData1;
       protected ImageData _imgData2;
       protected ITexture _iTex1;
       protected ITexture _iTex2;

       public override void Init()
       {
           //initialize the variable
           Geometry geo = MeshReader.ReadWavefrontObj(new StreamReader(@"Assets/Teapot.obj.model"));
           Mesh = geo.ToMesh();

           Geometry geo2 = MeshReader.ReadWavefrontObj(new StreamReader(@"Assets/Face.obj.model"));
           MeshFace = geo2.ToMesh();

           _angleHorz = 0;
           _rotationSpeed = 10.0f;
           ShaderProgram sp = RC.CreateShader(Vs, Ps);
           RC.SetShader(sp);
           VColorParam = sp.GetShaderParam("vColor");
           _vTextureParam = sp.GetShaderParam("texture1");

           _imgData1 = RC.LoadImage("Assets/world_map.jpg");
           _imgData2 = RC.LoadImage("Assets/cube_tex.jpg");

           _iTex1 = RC.CreateTexture(_imgData1);
           _iTex2 = RC.CreateTexture(_imgData2);


           RC.ClearColor = new float4(1, 1, 1, 1);
       }

       public override void RenderAFrame()
       {
           RC.Clear(ClearFlags.Color | ClearFlags.Depth);

           //move per mouse
           if (Input.Instance.IsButtonDown(MouseButtons.Left))
           {
               _angleVelHorz = _rotationSpeed * Input.Instance.GetAxis(InputAxis.MouseX) * (float)Time.Instance.DeltaTime;
               _angleVelVert = _rotationSpeed * Input.Instance.GetAxis(InputAxis.MouseY) * (float)Time.Instance.DeltaTime;
           }
           else
           {
               _angleVelHorz *= _damping;
               _angleVelVert *= _damping;
           }
           _angleHorz += _angleVelHorz;
           _angleVert += _angleVelVert;

           //move per keyboard
           if (Input.Instance.IsKeyDown(KeyCodes.Left))
           {
               _angleHorz -= _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Right))
           {
               _angleHorz += _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Up))
           {
               _angleVert -= _rotationSpeed * (float)Time.Instance.DeltaTime;
           }
           if (Input.Instance.IsKeyDown(KeyCodes.Down))
           {
               _angleVert += _rotationSpeed * (float)Time.Instance.DeltaTime;
           }

           float4x4 mtxRot = float4x4.CreateRotationY(_angleHorz) * float4x4.CreateRotationX(_angleVert);
           float4x4 mtxCam = float4x4.LookAt(0, 200, 400, 0, 50, 0, 0, 1, 0);

           RC.ModelView = mtxRot * float4x4.CreateTranslation(-100, 0, 0) * mtxCam;
           //colordecloration
           //RC.SetShaderParam(VColorParam, new float4(0.5f, 0.8f, 0, 1));
           
           //mapping
           RC.SetShaderParamTexture(_vTextureParam, _iTex1);
           RC.Render(Mesh);

           RC.ModelView = mtxRot * float4x4.CreateTranslation(100, 0, 0) * mtxCam;
           //colordecloration
           //RC.SetShaderParam(VColorParam, new float4(0.8f, 0.5f, 0, 1));

           //mapping
           RC.SetShaderParamTexture(_vTextureParam, _iTex2);
           RC.Render(MeshFace);
           Present();
       }

       public override void Resize()
       {
           RC.Viewport(0, 0, Width, Height);

           float aspectRatio = Width / (float)Height;
           RC.Projection = float4x4.CreatePerspectiveFieldOfView(MathHelper.PiOver4, aspectRatio, 1, 5000);
       }

       public static void Main()
       {
           
           Simple app = new Simple();
           app.Run();
       }

    }
    }

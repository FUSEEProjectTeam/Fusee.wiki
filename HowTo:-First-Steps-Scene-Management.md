Before you read the SceneEntity HowTo you should understand the FirstSteps of Fusee.

* You will learn how to manage the SceneManagement in example of a rotation. To do that you need a Meshobject in the assets folder and a texture.

First a global camaraobject is added to the scene. The SceneManagement function have to be called in the Init-Methode

    SceneManager.RC = RC;

Now you will created two geometryobjects for the SceneManagement. In this example it will be three.

But before that happens, a class of the material must be created. In these methods for textures and shaders are applied.


       public IShaderParam Textureparam;

       public ITexture Tex;

       public Material(ShaderProgram shaderProgram)

       {

           sp = shaderProgram;

       }

       public Material(ShaderProgram shaderProgram, string texturepath)

       {

           sp = shaderProgram;

           Textureparam = sp.GetShaderParam("texture1");

           ImageData Image = SceneManager.RC.LoadImage(texturepath);

           Tex = SceneManager.RC.CreateTexture(Image);

       }

       public override void Update(RenderContext renderContext)

       {

           renderContext.SetShader(sp);

           renderContext.SetShaderParamTexture(Textureparam, Tex);

       }

Now mesh objects are created

    Geometry object1 = MeshReader.ReadWavefrontObj(new StreamReader(@"Assets/Teapot.obj.model"));

    //The object that holds the whole thing together is called Sceneentity

           SceneEntity teapot = new SceneEntity("teapot", new Material(MoreShaders.GetShader("diffuse2",RC),"Assets/world_map.jpg"),new Renderer(object1));

           SceneEntity teapot2 = new SceneEntity("teapot", new Material(MoreShaders.GetShader("diffuse2", RC), "Assets/jupiter.jpg"), new Renderer(object1));

           SceneEntity teapot3 = new SceneEntity("teapot", new Material(MoreShaders.GetShader("diffuse2", RC), "Assets/world_map.jpg"), new Renderer(object1));

Objects from type SceneEntity contain all properties of scene management.

In this example, a class is created, which can rotate the mesh objects.



       public override void Update()

       {

           transform.LocalEulerAngles += new float3(0, 20 * (float)Time.Instance.DeltaTime, 0);
       }

Next, the objects are attached to the objects of which they are to be dependent. And also, the position is determined.

    teapot.AddChild(teapot2);

           teapot2.transform.GlobalPosition = new float3(-300,0,0); stehen.

    //the second Teapot got an offset of 500 pixels to the first Teapot. So the Teapot is on the left side.

           teapot2.AddChild(teapot3);

           teapot3.transform.GlobalPosition = new float3(-500, 0, 0);

    //the third Teapot got an offset of 500 pixels to the second Teapot. So the Teapot is on the left side.

Now we need to determine where the camera is in the picture and for that we write a class with a variable in there the informations inside.

    transform.LocalPosition = new float3(0,0,1000);

    //the camara is now on the backside


A variable for the camera properties is created. It is of type SceneEntyty and gets the newly created camera control as a constructor parameter.

    SceneEntity camera= new SceneEntity("Camera",new cameracontrol());

The properties are set to the global camera.
    camera.AddComponent(SceneCam);

Afterwards, the camera is placed in the scene and you will be given a light shader.

    DirectionalLight directionallight= new DirectionalLight(0);

           kamera.AddComponent(directionallight);
           SceneManager.Manager.AddSceneEntity(camera );

Finally, the applied rotation of the scene in which it is assigned an object is created with the rotational properties and is appended and started by SceneManement.

           teapot.AddComponent(teeaktion);

           teapot2.AddComponent(teeaktion2);

           teeaktion.Init(teapot);

           teeaktion2.Init(teapot2);

           SceneManager.Manager.AddSceneEntity(teapot);//teapot is added

           SceneManager.Manager.StartActionCode();

           RC.ClearColor = new float4(0.1f, 0.1f, 0.5f, 1);

Now the scene management must of course still in the RenderAFrame method.

    SceneManager.Manager.Traverse(this);

And also be clarified in the Resize method must change the camera even when the window size is not distorted.

    SceneCam.Resize(Width , Height);
# Fusee's Dear ImGui implementation

## Introduction

Fusee implements `Dear ImGui.NET` via NuGet.

> :warning: Currently only `Desktop` is supported. 

## Usage

i) Generate a new `Desktop` project. Replace the `RenderCanvasImp` and `InputDriverImp` with the `ImGui` flavored onces:

```csharp
app.CanvasImplementor = new Fusee.ImGuiDesktop.ImGuiRenderCanvasImp(icon);
app.ContextImplementor = new Fusee.Engine.Imp.Graphics.Desktop.RenderContextImp(app.CanvasImplementor); // careful RCI stays the desktop variant
Input.AddDriverImp(new Fusee.ImGuiDesktop.ImGuiInputImp(app.CanvasImplementor));
```

ii) Generate a `Core` file and a `FuseeControl`

Generate a new `RenderCanvas` `ImGuiCore` file. This is our main render loop. Within this class the `ImGui` is being rendered. The `Fusee` window however, is being rendered to a `WritableTexture` and displayed as an image inside an `ImGui.Image()`. This is achieved by generating another class which inherits from `ImGuiDesktop.Templates.FuseeControlToTexture` and implements a render loop that renders to a texture and returns the `IntPtr` from this texture for usage with `ImGui.Image()`. The render loop inside this `FuseeControl` is triggered from the `ImGuiCore` file (see diagram and example code below). __Attention:__ one must override the `Resize()` method in `ImGuiCore` and pass the changed width and height values to the `FuseeControl`. Otherwise the window isn't resized properly after rendering everything inside `FuseeControl`!

```mermaid
graph TD;
    A[RenderCanvas];
    C[ImGuiDesktop.Templates.FuseeControlToTexture];
    D[FuseeControl - Renders Fusee to Texture] -->|Returns IntPtr to Texture| B;
    A -->|Parent of| B;
    C -->|Parent of| D;
    B[ImGuiCore - Renders ImGui] -->|Updates methods of| D;
```

### Example code

#### ImGuiCore

```csharp
[FuseeApplication(Name = "FUSEE ImGui Example",
        Description = "A very simple example how to use ImGui within a Fusee application.")]
    public class ImGuiCore : RenderCanvas
    {
        // check if mouse is inside FuseeControl, if not -> prevent input
        private static bool _isMouseInsideFuControl;
        private FuseeControl _fuControl;

        private async void Load()
        {
            // generate FuseeControl instance which renders to texture
            _fuControl = new FuseeControl(RC);
            _fuControl.Init();        
        }

        public override async Task InitAsync()
        {
            Load();
            await base.InitAsync();

        }

        public override void Update()
        {
            // update FuseeControl 
            _fuControl.Update(_isMouseInsideFuControl);
        }

        public override void Resize(ResizeEventArgs e)
        {
            // Resize event, must be set!
            _fuControl.UpdateOriginalGameWindowDimensions(e.Width, e.Height);
        }

        public override async void RenderAFrame()
        {            
            // new window
            ImGui.Begin("FuseeWindow");

            // get size of current window
            var fuseeViewportSize = ImGui.GetWindowSize();

            // get IntPtr to texture
            var textureWithFuseeContent = _fuControl.RenderToTexture((int)size.X, (int)size.Y);
            
            // draw image with size of current window, adapt uv coordinates to fit Fusee's OpenGL viewport            
            ImGui.Image(textureWithFuseeContent, fuseeViewportSize,
                new Vector2(0, 1),
                new Vector2(1, 0));

            // check if mouse is inside window, if true, accept update() inputs
            _isMouseInsideFuControl = ImGui.IsItemHovered();

            ImGui.End();
        }
    }
```

#### FuseeControl

This looks and feels like an "usual" `Fusee` application with the exception, that we do render inside a `RenderTexture` via a `Camera` and return the `IntPtr` to the `WritableTexture` in the `RenderAFrame()` method.

```csharp
 internal class FuseeControl : ImGuiDesktop.Templates.FuseeControlToTexture, IDisposable
    {
        private SceneContainer _rocketScene;
        private SceneRendererForward _renderer;
        private WritableTexture _renderTexture;

        private Transform _camPivotTransform;

        public int Width;
        public int Height;

        private const float RotationSpeed = 7;
        private const float Damping = 0.8f;

        // angle variables
        private static float _angleHorz, _angleVert, _angleVelHorz, _angleVelVert;

        private const float ZNear = 1f;
        private const float ZFar = 1000;
        private readonly float _fovy = M.PiOver4;

        private Camera _cam;
        private bool disposedValue;


        public CoreControl(RenderContext ctx) : base(ctx)
        {
            _rc = ctx;
        }
        public override void Init()
        {
            _rocketScene = AssetStorage.Get<SceneContainer>("RocketFus.fus");
            _camPivotTransform = new Transform();
            _cam = new Camera(ProjectionMethod.Perspective, ZNear, ZFar, _fovy) { BackgroundColor = new float4(0, 0, 0, 0) };

            var camNode = new SceneNode()
            {
                Name = "CamPivoteNode",
                Children = new ChildList()
                {
                    new SceneNode()
                    {
                        Name = "MainCam",
                        Components = new List<SceneComponent>()
                        {
                            new Transform() { Translation = new float3(0, 2, -10) },
                            _cam
                        }
                    }
                },
                Components = new List<SceneComponent>()
                {
                    _camPivotTransform
                }
            };

            _rocketScene.Children.Add(camNode);

            _renderer = new SceneRendererForward(_rocketScene);
        }

        // check if mouse is inside FuseeControl (done and passed by ImGuiControl), if not, prevent any input
        public override void Update(bool allowInput)
        {
            if (!allowInput)
            {
                _angleVelHorz = 0;
                _angleVelVert = 0;
                return;
            }

            if (Input.Mouse.LeftButton)
            {
                _angleVelHorz = RotationSpeed * Input.Mouse.XVel * Time.DeltaTimeUpdate * 0.0005f;
                _angleVelVert = RotationSpeed * Input.Mouse.YVel * Time.DeltaTimeUpdate * 0.0005f;
            }

            else
            {
                var curDamp = (float)System.Math.Exp(-Damping * Time.DeltaTimeUpdate);
                _angleVelHorz *= curDamp;
                _angleVelVert *= curDamp;
            }

            _angleHorz += _angleVelHorz;
            _angleVert += _angleVelVert;
        }

        // render to RenderTexture and return the `TextureHandle`
        protected override ITextureHandle RenderAFrame()
        {
            _camPivotTransform.RotationQuaternion = QuaternionF.FromEuler(_angleVert, _angleHorz, 0);
            _renderer.Render(_rc);

            return _renderTexture.TextureHandle;
        }

        // re-create RenderTexture on each resize
        protected override void Resize(int width, int height)
        {
            if (width <= 0 || height <= 0)
                return;

            Width = width;
            Height = height;

            _renderTexture?.Dispose();
            _renderTexture = WritableTexture.CreateAlbedoTex(_rc, Width, Height);

            // attach RenderTexture to camera, everything the camera sees goes into this texture
            // which is being returned as an IntPtr to the data inside the RenderAFrame() method
            _cam.RenderTexture = _renderTexture;
        }

        protected virtual void Dispose(bool disposing)
        {
            if (!disposedValue)
            {
                if (disposing)
                {
                    _renderTexture.Dispose();
                }


                disposedValue = true;
            }
        }

        public void Dispose()
        {
            // Do not change this code. Put cleanup code in 'Dispose(bool disposing)' method
            Dispose(disposing: true);
            GC.SuppressFinalize(this);
        }
    }
```

### `MultisampleTexture` for smooth borders

Besides the usual `WritableTexture` a user can utilize the class `WritableMultisampleTexture` which enables anti aliasing for the texture rendering and generates smooth edges.
Just change the following lines inside the example above:

```csharp
WritableMultisampleTexture _renderTexture;
_renderTexture = WritableMultisampleTexture.CreateAlbedoTex(_rc, Width, Height, 8); // pass samplingFactor [1, 8]
```

### Multiple cameras/viewport

For multiple cameras define them as usually, however, set each `Camera`'s `RenderTarget` to the same `RenderTexture` which renders multiple times inside the same texture.

```csharp

_cam1.Viewport(0, 0, 50, 50);
_cam2.Viewport(0, 50, 25, 25);
_cam3.Viewport(12, 1, 60, 24);

// _renderTexture is always as big as the whole window, therefore viewport works as expected
_cam1.RenderTexture = _renderTexture;
_cam2.RenderTexture = _renderTexture;
_cam3.RenderTexture = _renderTexture;

```

### Image rendering

Unfortunately `Fusee`'s `ImGui` implementation is unable to work directly with our internal `IImageData` but only with `IntPtr`s to already bound and uploaded (to the GPU) textures. Therefore one needs to use the wrapper `ExposedTexture`. This wrapper exposes the internal handle to the bound texture. Hence the name. Use as any `Texture`, however, do not forget to call `RC.RegisterTexture()` after loading, which registers the `ExposedTexture` to the `RenderContext`. This is necessary as we do not render this `Texture` via our usual `SceneRenderer` procedure.

```csharp

// Inside ImGuiControl.cs

private ExposedTexture _imageTexture;

public async void Load()
{
    var img = await AssetStorage.GetAsync<ImageData>("FuseeIconTop32.png");
    _imageTexture = new ExposedTexture(img);
    
    // register texture to the RenderContext, do not neglect, otherwise no image :) 
    RC.RegisterTexture(_imageTexture);
}

public void RenderAFrame()
{
    ImGui.Begin("WindowWithImage");
                
    var hndl = ((TextureHandle)_imageTexture.TextureHandle).TexHandle;
    ImGui.Image(new IntPtr(hndl), new Vector2(_imageTexture.Width, _imageTexture.Height));

    ImGui.End();
}            
```

## 👷 Engine Developer

### Short implementation overview

`Dear ImGui.NET` is implemented inside the `Fusee.ImGuiDesktop` project. It utilizes an `ImGuiController` class which in itself has a render loop with custom `OpenGL` commands. All we get from the `Dear ImGui.NET` implementation are `DrawData` arrays with vertices and triangles representing the current state of the `2D GUI`. All the rendering, state-setting, shader binding, etc. needs to be done by hand. On the one hand we use the `RenderContext` to present all our states and settings, on the other hand we have this low level implementation which sets state, too. Be very careful when changing anything inside the `ImGuiController` as it quickly destroys states or assumptions inside the `RenderContext`. This leads directly to the next chapter.

### On the usage of `[assembly: InternalsVisibleTo("OtherAssembly")]`

Inside the `ImGuiController` a shader is set for rendering `ImGui`. As this isn't done via our `RenderContext` the dirty flag for a new shader isn't being set, and the `RenderContext` thinks the old `ShaderProgram` is still bound and ready to go. As this isn't the case, the `ImGuiController` needs to notify the `RenderContext` that the `ShaderProgram` has been changed from the outside. However, all the logic is encapsulated in `internal` values. Therefore, we use the `friend`-pattern (`InternalsVisibleTo`) and let the `ImGuiController` set the `CurrentShaderProgram` of the `RenderContext`. For this to work, the `ImGuiDesktop` namespace needs to have access to the `CurrentShaderProgram` variable inside `RenderContext` as well as the `Handle` itself inside `Desktop.ShaderHandleImp`. 

#### Changes inside FuseeControlToTexture.cs

Tell the `RenderContext` that our current shader program has changed.

```csharp
if (prgmHndl == null)
    prgmHndl = new ShaderHandleImp() { Handle = ImGuiController.ShaderProgram };
    _rc.CurrentShaderProgram = prgmHndl;
```

see: https://github.com/FUSEEProjectTeam/Fusee/blob/f5549d5d0242a6907393a65a702e6cd4f998d5c3/src/ImGui/Desktop/Fusee.ImGui.Desktop/Templates/FuseeControlToTexture.cs#L114

#### Added `[assembly: InternalsVisibleTo("Fusee.ImGuiDesktop")]` at these places

- https://github.com/FUSEEProjectTeam/Fusee/blob/f5549d5d0242a6907393a65a702e6cd4f998d5c3/src/Engine/Core/RenderContext.cs#L12
- https://github.com/FUSEEProjectTeam/Fusee/blob/f5549d5d0242a6907393a65a702e6cd4f998d5c3/src/Engine/Imp/Graphics/Shared/ShaderHandleImp.cs#L5
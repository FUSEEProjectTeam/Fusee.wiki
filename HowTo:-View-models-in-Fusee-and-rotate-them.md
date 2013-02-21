For the movement, you need variables for the angles of your Object. You need one for save the speed and the damping. And one for the rotationspeed. Set variables from type mesh for each object. Manupalate the variable for the anglespeed and add it to the angle. Call this Values in a matrix for the coordinates. It’s a variable with float4x4 as type. Create an object variable as float4x4 and fill it with a multiply by a rotation matrix and the transalition matrix. Manupulate the angles with mousemovement.



> Samplecode:
> //Variables for angles
> private static float _angleHorz = 0.0f, _angleVert = 0.0f, _angleVelHorz = 0, _angleVelVert = 0,  _rotationSpeed = 10.0f, _damping = 0.95f;
>
> protected Mesh Mesh, MeshMars, MeshEarth, MeshMercury, MeshVenus;
>
> //Rotationmatrix
> float4x4 mtxRot = float4x4.CreateRotationY(_angleHorz)*float4x4.CreateRotationX(_angleVert);
> //Cameraposition
> float4x4 mtxCam = float4x4.LookAt(0, 200, 400, 0, 50, 0, 0, 1, 0);
>
> //Mousmovement
> if (In.IsButtonDown(MouseButtons.Left))
> {
> _angleVelHorz = _rotationSpeed * In.GetAxis(InputAxis.MouseX) * (float) DeltaTime;
> _angleVelVert = _rotationSpeed * In.GetAxis(InputAxis.MouseY) * (float) DeltaTime;
> }
> else
> {
> _angleVelHorz *= _damping;
> _angleVelVert *= _damping;
> }
> _angleHorz += _angleVelHorz;
> _angleVert += _angleVelVert;
>
> if (In.IsKeyDown(KeyCodes.Left))
> {
> _angleHorz -= _rotationSpeed * (float)DeltaTime;
> }
> if (In.IsKeyDown(KeyCodes.Right))
> {
> _angleHorz += _rotationSpeed * (float)DeltaTime;
> }
> if (In.IsKeyDown(KeyCodes.Up))
> {
> _angleVert -= _rotationSpeed * (float)DeltaTime;
> }
> if (In.IsKeyDown(KeyCodes.Down))
> {
> _angleVert += _rotationSpeed * (float)DeltaTime;
>  }
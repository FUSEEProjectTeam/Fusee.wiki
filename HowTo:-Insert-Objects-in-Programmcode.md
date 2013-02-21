Set a variable from type Geometry.

> Samplecode:
> Geometry geo = MeshReader.ReadWavefrontObj(new StreamReader(@"Assets/Sun.obj.model"));
>            Mesh = geo.ToMesh();
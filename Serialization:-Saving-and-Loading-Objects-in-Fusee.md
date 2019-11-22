## Introduction ##
Saving and loading objects from memory to disk and vice versa is handled in Fusee by using a modified version of "protobuf-net (CoreOnly) by Marc Gavell under Apache licence 2.0". The modifications of protobuf-net were necessary in order to make the serialization process work on all platforms that Fusee is supporting and might support in future releases. Please visit [http://code.google.com/p/protobuf-net/](http://code.google.com/p/protobuf-net/) for further details on the protobuf-net project. 

## What's special about Serialization in Fusee? ##
Fusee's serialization implementation is truly cross-platform as it has been tested and working on Native Builds (Windows), Android and HTML5. Any object that has public fields can be saved/loaded to/from disk with few preparations. By using the full power of protobuf-net the serialization process is very fast and complex 3D Models can be loaded in milliseconds. The files are encrypted to binary code and are not readable without efforts which improves the security of data.

## How does it work? ##
![Serialization Process](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/SerializationHowTo.png)

1. Write a class or just modify an existing class by using/referencing the protobuf-net.dll from Fusee\ExternalBinaries\protobuf\ inside your project/class and adding annotations to the class as described in the screenshot. **Important:** The class definition needs to be marked as [ProtoContract] and all fields need to be marked with a ProtoMember("**unique Number**"). It is not allowed to use the same Number inside ProtoMember annotations twice. The count always **starts from [ProtoMember(1)]**. Fields need to be public or at least have an public accessor (see [ProtoMember(3)] inside first screenshot).

2. Build your project where the class with the Proto annotations is. Start the commandline dialog and navigate to the path of the precompile tool, Fusee\ExternalBinaries\protobuf\PrecompileTool\.
In order to use the precompile tool 3 informations are required. The path of your .dll which contains the class with the proto annotations, an output file-name that you can define yourself and a name for the Serializer class that you can define by yourself. A possible command for the precompile tool might look like this:<br /><br />precompile D:\Fusee\Bin\Debug\Person.dll -o:PersonSerializer.dll -t:PersonSerializer<br />
**-o defines the output file name, it is created inside the precompile tools folder.**<br />
**-t defines the name of the class that you want your serialization handler.**<br /><br />**Note:** The PersonSerializer.dll now contains a class with the name PersonSerializer. In order to save/load files that contain person objects the PersonSerializer.dll needs to be referenced by the project that needs to load files that contain "Person" data.<br /><br />Example of commandline:<br /><br />![Precompile Example](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/precompile.png)<br />
3. The precompile tool has generated a Serializer.dll. You are ready to use serialization in your projects by just referencing the Serializer.dll. Now you can simply save any object of type person from memory to disk and load it back again whenever needed. 

**Loading object from disk:**
```C#
MySerializer _ser = new MySerializer();
using (var file = File.OpenRead(@"Assets/Teapot.protobuf.model")) {
    _currentMesh = _ser.Deserialize(file, null, typeof(Mesh)) as Mesh;
}
```
After execution a Mesh object is returned to the variable _currentMesh.

**Saving object to disk:**
```C#
 // This is the object that will be saved
Mesh temp = MeshReader.LoadMesh(@"Assets/Teapot.obj.model");

using (var file = File.Create(@"Assets/Teapot2.protobuf.model"))
{
    _ser.Serialize(file, temp);
}
```

### Additional Information ###
The modified protobuf-net project is available [here](https://github.com/FUSEEProjectTeam/FuseeProtobuf) and does contain executable solution files for different versions of visual studio. An example for the serialization process is added to Fusee's Examples folder. The example demonstrates how fast a 3D model can be loaded with protobuf-net in comparison to an text based MeshReader. The serialization process does take inheritance of classes into consideration when baseclass and derivate do contain the [ProtoContract] annotation.
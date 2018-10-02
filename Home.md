The XML Mesh Repository defines a useful mesh format to use in 3D applications. It contains two things:
* An exporter for the 3D editing program [blender](https://www.blender.org/)
* An import library for [C++](http://www.cplusplus.com/) to use with [OpenGL](https://www.opengl.org/)

## Blender
This wiki does not explain how to work with Blender. But good tutorials can be found at: [https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro](https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro)

## Supported Features
When you use the exporter in Blender, only the currently selected mesh is exported. (or the mesh tied to the currently selected armature)
The exporter exports the following features from the mesh:
* All vertices and faces.
* UV texture coordinates, set using the [UV image editor](https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro/Image_Editor) in Blender
* If materials have been assigned to faces in blender, then each material will be exported as a subset. This subset links to all the faces that have the material.
* If an armature has been added to the mesh as modifier, then the bones in this armature will be exported as well. (in mesh space) Vertices have to be linked to bones as vertex groups.
* Skeletal animations with key frames are exported as well. However, only bone rotations and translations are exported. If an animation contains scale key frames, then the exporter will fail.

## Installing the Exporter (Blender)
Run blender and open a "user preferences" window. Go to Add-ons > Install Add-on from file. Then select the file and enable it. Click "Save user settings" to save.

## Exporting a Mesh (Blender)
Simply select a mesh and go to: File > export > xml mesh(.xml)

## Importing a Mesh (C++)
The Parser reads the XML Mesh from a C++ istream object:
```
#include <iostream>
#include <fstream>

#include "xml-mesh/mesh.h"

using namespace XMLMesh;
using namespace std;


ifstream meshFile;
meshFile.open("/path/to/mesh.xml");
if (!meshFile.good())
{
  cerr << "Error opening mesh file" << endl;
}

MeshData *pMeshData = ParseMeshData(meshFile);

meshFile.close();  // The parser doesn't close, you close!
```

## Rendering Mesh Data
The import library doesn't have any functions to render mesh data, because there are so many ways to do this. It's up to the user of this library to implement rendering. The object does offer posibilities to iterate over the data. Example:
```
vec3 position, normal;
vec2 texCoords;
for (const auto &pair : pMeshData->IterSubsets())
{
  for (const MeshFace *pFace : pSubset->IterFaces())
  {
    if (pFace->CountCorners() == 4)
    {
      // Treat as a quad
    }
    else if (pFace->CountCorners() == 3)
    {
      // Treat as a triangle
    }

    if (!pFace->smooth)
      normal = CalculateFaceNormal(pFace);

    size_t i;
    for (i = 0; i < pFace->CountCorners(); i++)
    {
      position = pFace->GetCorners()[i].GetVertex()->GetPosition();  // position of the vertex in 3D
      texCoords = pFace->GetCorners()[i].GetTexCoords();  // UV coordinates

      if (pFace->smooth)
        normal = CalculateVertexNormal(pFace->mCorners[i].pVertex);

      // Do something with the position, normal and texCoords here ..
    }
  }
}
```
The corners in a face are listed in the same order as in blender. So if you configure OpenGL to show only counter clockwise sides of faces, then it will look the same as in blender. Unless you iterate in opposite direction of coarse.

You can iterate over all subsets within a mesh.
You can also handle different subsets separately, if you know their id string:
```
const MeshSubset *pSubsetSkin = pMeshData.GetSubset("skin");

for (const MeshFace *pFace : pSubsetSkin->Iterfaces())
{
  for (const MeshCorner &corner : pFace->IterCorners())
  {
    // Use render function 1 ..
  }
}

const MeshSubset *pSubsetHair = pMeshData.GetSubset("hair");

for (const MeshFace *pFace : pSubsetHair->IterFaces())
{
  for (const MeshCorner &corner : pFace->IterCorners())
  {
    // Use render function 2 ..
  }
}
```

## Skeletal Animation

### Deriving a Mesh State
Though the MeshData object does contain all the bones and animations, it can only be used to render still meshes. To render animated 3D objects, you need to derive a mesh state that holds the current state of the animation:

```
MeshState *pMeshState = DeriveMeshState(pMeshData);
```

### Transforming Bones
To place the mesh state at a certain animation time point. You must first fill a [C++ unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/) with all transformations per bone:
```
float framesPerSecond = 25.0f;
milliseconds msSinceStart = 1500;
bool loop = true;
std::string animationName = "run";

unordered_map<std::string, MeshBoneTransformation> boneTransformations;
GetBoneTransformationsAt(pMeshData, animationName, msSinceStart, framesPerSecond, loop, boneTransformations);
```
Bone ids that are missing in the bone transformations map are considered to be in their rest position.

Bone transformations don't necessarily have to come from an animation. You can also manipulate bones from inside the application, if you know the id of the bones:
```
vec3 axis = {0.0f, 1.0f, 0.0f};
GLfloat angle = 180.0f; 
boneTransformations["right-arm"].rotation = angleAxis(angle, axis);
```
_Note that bone transformations are considered in mesh space._

### Applying to the Mesh State
Once you have all your bone transformations ready, you can apply them on to the mesh state:
```
ApplyBoneTransformations(pMeshData, boneTransformations, pMeshState);
```

That's it! The mesh state is now transformed. You can iterate over a transformed mesh state's subsets, just like with the mesh data object:

```
const MeshSubset *pSubset;
for (const MeshSubset *pSubset : pMeshState->IterSubsets())
{
  // Do something with the subset here ..
}
```

_Remember not to mix up the mesh data and mesh states from different mesh files. This can lead to undefined behaviour!_

## Destroying the Objects

When you're done with the mesh objects, simply call the destroy functions on the pointers:

```
DestroyMeshData(pMeshData);
DestroyMeshState(pMeshState);
```

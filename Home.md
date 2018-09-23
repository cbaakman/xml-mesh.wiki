The XML Mesh Repository defines a useful mesh format to use in 3D applications. It contains two things:
* An exporter for the 3D editing program [blender](https://www.blender.org/)
* An import library for [C++](http://www.cplusplus.com/) to use with [OpenGL](https://www.opengl.org/)

## Blender
This wiki does not explain how to work with Blender. But good tutorials can be found at: [https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro](https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro)

## Supported Features
When you use the exporter in Blender, only the currently selected mesh is exported. (or the currently selected armature)
The exporter exports the following features from the mesh:
* All vertices and faces.
* UV texture coordinates, set using the [UV image editor](https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro/Image_Editor) in Blender
* If materials have been assigned to faces in blender, then each material will be exported as a subset. This subset links to all the faces in the mesh.
* If an armature has been added to the mesh as modifier, then the bones in this armature will be exported as well. (in mesh space) Vertices have to be linked to bones as vertex groups.
* Skeletal animations with key frames are exported as well. However, only bone rotations and translations are exported. If an animation contains scale key frames, then the exporter will fail.

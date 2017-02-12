# Table of Contents
* [Level Name](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#level-name)
* [Level Shaders](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#level-shaders)
* [Level Shapes](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#level-shapes)
* [Level Materials](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#level-materials)
* [Characters](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#characters)
* [Static Objects](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#static-objects)
* [Dynamic Objects](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#dynamic-objects)
* [Top Level Example](https://github.com/joncatanio/GrannyGauntlet/wiki/_new#top-level-example)

# General File Layout
## Level Name
The level name isn't required but strongly encouraged.
```
{
   ...
   "level-name": "Granny's Revenge"
   ...
}
```
## Level Shaders
Any level shaders defined in this section of the JSON may be used by anything else defined in the JSON file that uses shaders. There is no guarantee that a shader not defined in the JSON file will be properly used.
The `file-prefix` will be expanded to something like (using the example below) `phong_vert.glsl` and `phong_frag.glsl` since most shader types will come with at least vertex and fragment shaders.
```
{
   ...
   "level-shaders": [
      {
         "name": "Phong",
         "file-prefix": "phong"
      },
      {
         "name": "BlinnPhong",
         "file-prefix": "blinn-phong"
      }
   ]
   ...
}
```
## Level Shapes
Any shape defined in the JSON file will be available for use by all characters and objects (both static and dynamic). The `filename` should not be a path. It should simply be the name of the file with the proper extension, the `ResourceManager` will handle resolving the path to the shape files.
```
{
   ...
   "level-shapes": [
      {
         "name": "Cube",
         "filename": "cube.obj"
      }
   ]
   ...
}
```
## Level Materials
For now we are not loading material files to go with shape files, therefore each material must be explicitly specified. **Any missing parts of the material object specified below will not load the level.**
```
{
   ...
   "level-materials": [
      {
         "name": "SomeMaterial",
         "ambient": {
            "r": 0.25,
            "g": 0.25,
            "b": 0.25
         },
         "diffuse": {
            "r": 0.5,
            "g": 0.5,
            "b": 0.5
         },
         "specular": {
            "r": 0.75,
            "g": 0.75,
            "b": 0.75
         },
         "shininess": 1.0
      }
   ]
   ...
}
```
## Characters
Characters are the user playable character list, they are not NPCs in the game.
For each component, the `name` field refers to the class name of each component, this will be used in the LevelLoader to determine which classes to instantiate for each component of the `GameObject`.
The `shape`, `shader`, and `material` fields in the `render-component` object refer to the `name` fields defined in `level-shapes`, `level-shaders`, and `level-materials` respectively.
The `yAxis-rotation-deg` and `orient-angle-deg` specify the initial orientation of the character. More often than not a character is aligned incorrectly with initial axis, these fields allow for input of rotations in degrees to adjust for that.
The `deliverable` is explained in more depth in other sections. Generally for characters this should be set to `false`.
```
{
   ...
   "characters": [
      {
         "object-name": "Granny",
         "pos": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
         },
         "dir": {
            "x": 1.0,
            "y": 0.0,
            "z": 0.0
         },
         "vel": 10.0,
         "scale": {
            "x": 1.0,
            "y": 1.0,
            "z": 1.0
         },
         "input-component": {
            "name": "CharacterInputComponent"
         },
         "physics-component": {
            "name": "CharacterPhysicsComponent"
         },
         "render-component": {
            "name": "CharacterRenderComponent",
            "shape": "Cube",
            "shader": "Phong",
            "material": "SomeMaterial"
         },
         "action-component": {
            "name": "CharacterActionComponent"
         },
         "yAxis-rotation-deg": 45.0,
         "orient-angle-deg": 45.0,
         "deliverable": false
      }
   ]
   ...
}
```
## Static Objects
Static objects are objects that will not be moving throughout the level. They can have any or all components but are optional. Any components that aren't necessary should be omitted. The `deliverable` field specifies the ability to interact. This is represented by the `action-component` piece of the characters, this allows the static objects to be interactable with the action of the character. 
```
{
   ...
   "static-objects": [
      {
         "object-name": "ground plane",
         "pos": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
         },
         "dir": {
            "x": 0.0,
            "y": 1.0,
            "z": 0.0
         },
         "vel": 0.0,
         "scale": {
            "x": 1000.0,
            "y": 0.01,
            "z": 1000.0
         },
         "render-component": {
            "name": "StaticObjectRenderComponent",
            "shape": "Cube",
            "shader": "Phong",
            "material": "SomeMaterial"
         },
         "deliverable": false
      },
      {
         "object-name": "ground plane",
         "pos": {
            "x": 25.0,
            "y": 5.0,
            "z": 23.0
         },
         "dir": {
            "x": 0.0,
            "y": 1.0,
            "z": 0.0
         },
         "vel": 0.0,
         "scale": {
            "x": 5.0,
            "y": 5.0,
            "z": 5.0
         },
         "physics-component": {
            "name": "RandomPhysicsComponent",
         },
         "render-component": {
            "name": "RandomRenderComponent",
            "shape": "Cube",
            "shader": "Phong",
            "material": "SomeMaterial"
         },
         "deliverable": true
      }
   ]
   ...
}
```
## Dynamic Objects
Not ported right now.
# Top Level Example
```
{
   "level-name": "Granny's Revenge",
   "level-shaders": [
      ...
   ],
   "level-shapes": [
      ...
   ]
   "level-materials": [
      ...
   ],
   "characters": [
      ...
   ],
   "static-objects": [
      ...
   ],
   "dynamic-objects": [
      ...
   ]
}
```
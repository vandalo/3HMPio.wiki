### Main Camera
* Camera > Projection > **Orthographic**
* Camera > Projection > **Size: 5**


### Each Imported Image
* Image > Import Setting > Texture Type: **Sprite(2D and UI)**
* Image > Import Setting > Pixels per Unit: **108**
* Image > Import Setting > Filter Mode: **Point(no filter)**
* Image > Import Setting > Compression: **None**

### Each modular sprite or anything that has to follow the **GRID** (almost everything that will not move)
* Image > Import Setting > Pivot: **Bottom Left**

### Each Sprite that will move, have physics or will not follow the **GRID** (Chickens, falling obj...) 
* Image > Import Setting > Pivot: **Center**
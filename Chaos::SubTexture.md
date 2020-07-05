# Chaos::SubTexture

***
## About
Largely the same as a regular [Chaos::Texture](https://github.com/JJRWalker/ChaosEngine/wiki/Chaos::Texture) however this is used to specify areas on a sprite sheet, it does not currently support the Load and Unload functions or tiling however it is more efficient than using multiple single texture files.
## Public functions
| Return Type | Function  | Description |
|---|---|---|
|const char*|GetFilePath()|returns the file path of the image currently loaded into the texture|
|Vec2*| GetTexCoords()| returns a pointer to the texture coordinates for the texture (cell on a sprite sheet)|
|Ref<Texture>| GetMainTexture() | returns a ref (shared pointer) to the texture that the sub-texture is sampling from|
|static Ref<SubTexture>|Create(const char* filePath, Vec2 coordinates, Vec2 size)|Returns a Ref (shared pointer) to a sub-texture using the file path specified, the cell/sprite sheet coordinates and the size of each individual sprite on the spreadsheet (currently assumes uniform size|
|static Ref<SubTexture>|Create(Ref<Texture> mainTexture, Vec2 coordinates, Vec2 size)|Returns a Ref (shared pointer) to a sub-texture using the main texture specified to sample from, the cell/sprite sheet coordinates and the size of each individual sprite on the spreadsheet (currently assumes uniform size)|

## Notes
* Doesn't follow the convention of adding the 'I' prefix to interfaces as I believe this will be counter-intuitive to the end-user
* Currently only returns type Ref<Texture> may make it just return a pointer in future as I don't want to create the problem of forcing people to learn an API for things that they should be able to do in standard C++
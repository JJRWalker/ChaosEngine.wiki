# Chaos::Texture

***
## About
Platform agnostic interface for storing texture data. Currently only supports Vulkan however this API will not change from a user perspective when/if new APIs are added. Currently allows you to load/unload a texture in code, however, I am looking to make this into something that happens via the level editor when that is up and running. This functionality will not be removed from the public API however as I believe it is important to allow anything that you can do in editor to be done in code in a user-friendly(ish) way.
## Public functions
| Return Type | Function  | Description |
|---|---|---|
|void|Load(const char* filePath)| Loads a new image into the texture using the specified file path, checks if it needs to unload before loading|
|void|Unload|clears the texture, unmaps all data that it contained. Does not perform this function on destruction as there is a chance the renderer it was created on does not exist and therefore the user is responsible for unloading their textures if they are loaded on a per-frame basis|
|const char*|GetFilePath()|returns the file path of the image currently loaded into the texture|
|uint32_t|GetWidth()|returns the pixel width of the image currently loaded into the texture|
|uint32_t|GetHeight()|returns the pixel height of the image currently loaded into the texture|
|uint32_t|GetSize()|returns the size in bytes of the texture currently loaded|
|static Ref<Texture>|Create(const char* filePath)|Returns a Ref (shared pointer) to a new texture of the specified image file path|
|static Ref<Texture>|Create()|Returns a Ref (shared pointer) to a new blank texture (one white pixel)|
|static Ref<Texture>|GetBlank()|Returns a Ref to the static blank texture stored by the engine on the texture class, to be used instead of creating a lot of different blank textures to save on memory|

## Notes
* Doesn't follow the convention of adding the 'I' prefix to interfaces as I believe this will be counter-intuitive to the end-user
* Currently only returns type Ref<Texture> may make it just return a pointer in future as I don't want to create the problem of forcing people to learn an API for things that they should be able to do in standard C++
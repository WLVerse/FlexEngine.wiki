This wiki page lists every single type, function, module, system, and tool available in FlexEngine.

***

# Asset Manager

## Types
AssetKey (`std::string`) - File path to the asset, hardcoded to be relative to the default directory. Used to find assets.

AssetVariant (`std::variant<Asset::Texture, Asset::Shader, Asset::Model>`) - This is just a C++ RAII version of the C-style union. Stores 3 different types at the same memory location.

## Macros

`FLX_ASSET_GET(TYPE, KEY)` - Get an asset object from the asset manager. Example usage: `FLX_ASSET_GET(Asset::Texture, R"(/images/flexengine/flexengine-256.png)")`

## Static Functions

`AssetKey AddTexture(const std::string& assetkey, const Asset::Texture& texture)` - Add a custom program generated texture to an /internal root path. This is for adding textures to the asset manager programmatically instead of through a file in the asset folder.
`void Load()` - Loads all assets in the directory.
`void Unload()` - Unloads all assets.
`AssetVariant* Get(AssetKey key)` - Use the macro to get instead.
`Path DefaultDirectory()` - The hardcoded default directory which is /assets.
`void Dump()` - Dump the entire asset manager into the logs for debugging.

***

# Core - Application

## 

# Core - Window

# Core - Entrypoint

# Core - Framerate Controller

# Core - ImGui Wrapper

# Core - Layer Stack

# Data Structures

# FlexECS

# FlexMath

# Reflection

# Renderer

# State Manager

# Wrappers

# FlexFormatter

# FlexID

# FlexLogger

# FlexPrefs

# Input

# Timer

# UUID
This wiki page lists every single type, function, module, system, and tool available in FlexEngine.

***

# Core - Entry Point

## Extern Functions
`extern FlexEngine::Application* FlexEngine::CreateApplication()` - Use this to create a new application.

***

# Core - Application
The application manages GLFW. `glfwPollEvents()` happens at the start of the loop. LEFT_CONTROL && Q is hardcoded to force quit the application.

## Flags
`bool IsRunning()`
`bool IsMinimized()`

## Static Functions
`std::shared_ptr<Window> OpenWindow(const WindowProps& props = {})` - Open a new window with properties if specified.
`void CloseWindow(const std::string& window_title)` - Close a window by its title. Useful for closing a secondary window.
`void CloseWindow(std::shared_ptr<Window> window)` - Close a window by its pointer. Useful for closing the current window.
`Window* GetCurrentWindow()` - Get the current context.
`const std::vector<std::shared_ptr<Window>>& GetWindows()` - Get a list of all open windows.

## Internal Functions
`void Internal_SetCurrentWindow(Window* window)` - Set the current window context. This is done automatically.

***

# Core - Window
Manages its own instance of the framerate controller and layer stack. Cannot move or copy the window object, forced to be handled by the window manager.

## Types

### WindowProps
- `std::string title`
- `int width`
- `int height`
- `const std::vector<std::pair<int, int>> window_hints`
- `const char* opengl_version_text`

## Macros
`FLX_DEFAULT_WINDOW_HINTS` - Default window hints.

## Functions

### Properties
`std::string GetTitle() const`
`unsigned int GetWidth() const`
`unsigned int GetHeight() const`
`WindowProps GetProps() const` - Alias of `Props()`
`WindowProps Props() const`

`void SetTitle(std::string const& title)`
`void SetWidth(unsigned int const& width)`
`void SetHeight(unsigned int const& height)`

### Window Management
`void Update()`
`void Close()`
`void CenterWindow()` - Center the window in the current active monitor.

### Passthrough Functions for GLFW
`void GetWindowPosition(int* out_x, int* out_y) const`
`void SetWindowPosition(int x, int y) const`
`bool IsFocused() const`
`void SetIcon(const Asset::Texture& icon) const` - Set the window's icon in the taskbar.
`void SetVSync(bool enabled = 0) const`

### Passthrough Functions for framerate controller
`float GetDeltaTime() const`
`unsigned int GetFPS() const`
`void SetTargetFPS(unsigned int fps = 0)`

### Passthrough Functions for the layer stack
`void PushLayer(std::shared_ptr<Layer> layer)`
`void PushOverlay(std::shared_ptr<Layer> layer)`
`void PopLayer()`
`void PopOverlay()`

### Functions to expose wrapped data
`GLFWwindow* GetGLFWWindow() const`
`ImGuiContext* GetImGuiContext() const`

***

# Core - Framerate Controller

## 

***

# Core - Layer Stack

## 

***

# Core - ImGui Wrapper

## 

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
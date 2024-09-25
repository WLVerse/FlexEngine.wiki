This wiki page lists every single type, function, module, system, and tool available in FlexEngine.

***

# Core - Entry Point

## Extern Functions
- `extern FlexEngine::Application* FlexEngine::CreateApplication()` - Use this to create a new application.

***

# Core - Application
The application manages GLFW. `glfwPollEvents()` happens at the start of the loop. LEFT_CONTROL && Q is hardcoded to force quit the application.

## Flags
- `bool IsRunning()`
- `bool IsMinimized()`

## Functions

### Static Functions
- `std::shared_ptr<Window> OpenWindow(const WindowProps& props = {})` - Open a new window with properties if specified.
- `void CloseWindow(const std::string& window_title)` - Close a window by its title. Useful for closing a secondary window.
- `void CloseWindow(std::shared_ptr<Window> window)` - Close a window by its pointer. Useful for closing the current window.
- `Window* GetCurrentWindow()` - Get the current context.
- `const std::vector<std::shared_ptr<Window>>& GetWindows()` - Get a list of all open windows.

### Internal Functions
- `void Internal_SetCurrentWindow(Window* window)` - Set the current window context. This is done automatically.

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
- `FLX_DEFAULT_WINDOW_HINTS` - Default window hints.

## Functions

### Properties
- `std::string GetTitle() const`
- `unsigned int GetWidth() const`
- `unsigned int GetHeight() const`
- `WindowProps GetProps() const` - Alias of `Props()`
- `WindowProps Props() const`

- `void SetTitle(std::string const& title)`
- `void SetWidth(unsigned int const& width)`
- `void SetHeight(unsigned int const& height)`

### Window Management
- `void Update()`
- `void Close()`
- `void CenterWindow()` - Center the window in the current active monitor.

### Passthrough Functions for GLFW
- `void GetWindowPosition(int* out_x, int* out_y) const`
- `void SetWindowPosition(int x, int y) const`
- `bool IsFocused() const`
- `void SetIcon(const Asset::Texture& icon) const` - Set the window's icon in the taskbar.
- `void SetVSync(bool enabled = 0) const`

### Passthrough Functions for framerate controller
- `float GetDeltaTime() const`
- `unsigned int GetFPS() const`
- `void SetTargetFPS(unsigned int fps = 0)`

### Passthrough Functions for the layer stack
- `void PushLayer(std::shared_ptr<Layer> layer)`
- `void PushOverlay(std::shared_ptr<Layer> layer)`
- `void PopLayer()`
- `void PopOverlay()`

### Functions to expose wrapped data
- `GLFWwindow* GetGLFWWindow() const`
- `ImGuiContext* GetImGuiContext() const`

***

# Core - Framerate Controller
This implementation is not well tested. I do not know if it works.

## Functions
- `void BeginFrame()`
- `void EndFrame()`
- `float GetDeltaTime() const`
- `unsigned int GetFPS() const`
- `void SetTargetFPS(unsigned int fps = 0)` - 0 is uncapped

***

# Core - Layer Stack
All managed automatically by the window update loop.

## Functions
- `void Clear()` - Empty the stack.

- `void PushLayer(std::shared_ptr<Layer> layer)`
- `void PopLayer()`

- `void PushOverlay(std::shared_ptr<Layer> overlay)`
- `void PopOverlay()`

- `void InsertLayer(std::shared_ptr<Layer> layer, size_t index)`
- `void RemoveLayer(size_t index)`

- `void InsertOverlay(std::shared_ptr<Layer> overlay, size_t index)`
- `void RemoveOverlay(size_t index)`

- `void Update()`

- `void Dump()` - Dump the entire asset manager into the logs for debugging.

***

# Core - ImGui Wrapper
Wraps the init and shutdown processes of ImGui. Style ImGui through this wrapper, an interface is not provided for that, just hard code it in `CustomImGuiStyle()`.

## Macros
- `AlignImGuiContext(window)` - Set the ImGui context for the current window.

## Static Functions
- `static ImGuiContext* Init(Window* window)`
- `static void Shutdown(ImGuiContext* imgui_context)`

- `static void BeginFrame()`
- `static void EndFrame()`

- `static unsigned int GetActiveWidgetID()` - Unused

***

# State Manager
This is a tool allowing the developer to create a class-based state manager anywhere. Expand the macro to read how it's implemented.

## Inherited Interface
### State
- `~State()` - Implement a destructor to clean up any resources used by the state.
- `void OnEnter()`- Runs once when a new state is set.
- `void Update()` - Update loop.
- `void OnExit()`- Runs once before a new state is set.

## Macros
- `FLX_STATEMANAGER_REGISTER_DECL(NAME)` - Declaration in header file.
- `FLX_STATEMANAGER_REGISTER_IMPL(NAME)` - Implementation in source file.

## Functions
- `void SetState<T>()` - Sets a new state. Usage example: `ApplicationStateManager::SetState<GameState>();`
- `void SetState(std::unique_ptr<State> state)` - Use the templated function instead.
- `void Restart()` - Calls `OnExit()` then `OnEnter()`. Do not rely on `Restart()` to fully reset the state because it keeps everything in scope.
- `void Update()` - Update loop.
- `void Exit()` - Fully removes the scope of the state class.

***

# Wrappers - FlexAssert
Doesn't actually handle like a standard c-style assert. It fatally ends the application with an error code.

## Macros
- `FLX_INTERNAL_ASSERT(EXPRESSION, MESSAGE)` - Asserts before the application is functional. Ensures expression is true.
- `FLX_CORE_ASSERT(EXPRESSION, MESSAGE)` - Asserts for the application core. Ensures expression is true.
- `FLX_ASSERT(EXPRESSION, MESSAGE)` - Asserts for regular use. Ensures expression is true.
- `FLX_NULLPTR_ASSERT(POINTER, MESSAGE)` - Asserts specifically for checking pointers. Ensures pointer is not nullptr.

***

# Wrappers - FlexBase64
Encodes a list of bytes into base64 and vice versa.

## Global Functions
- `std::string Encode(const std::vector<BYTE>& data)`
- `std::vector<BYTE> Decode(const std::string& data)`

***

# Wrappers - DateTime
Ease of use wrapper class that provides date and time functionality.

## Types

### Date
- `int year`
- `int month`
- `int day`
#### Month (enum)
- January = 1
- ...
- December

## Static Functions
- `std::tm GetDateTime()` - Gets the date in std::tm format.
- `std::string GetFormattedDateTime(const char* fmt = "%Y-%m-%d %X")` - Gets the formatted date in the string.

***

# Wrappers - Path
Wraps `std::filesystem::path` to make sure that the path is always an absolute valid path to a file. This means that something like `\images\test.png` is not a valid path, it would look like `C:\Users\username\AppData\Roaming\YourGame\assets\images\test.png`. Also contains all the safe and supported extensions. Unsupported extensions log a warning and will not be run. Use `Path::current` to get or append the path relative to the game’s exe.

## Macros
- `FLX_EXTENSIONS(CATEGORY)` - Helper macro to get the safe extensions for a category. Categories: "flx", "flb", "data", "shader", "image", "video", "audio", "model". Usage: `FLX_EXTENSIONS("shader")`.
- `FLX_EXTENSIONS_CHECK_SAFETY(CATEGORY, EXTENSION)` - Helper macro to check if an extension is safe. Categories: "flx", "flb", "data", "shader", "image", "video", "audio", "model". Usage: `if (FLX_EXTENSIONS_CHECK_SAFETY("image", ".png"))`.

## constexpr Variables
- `char separator`

## Member Functions
- `std::filesystem::path get() const noexcept`
- `bool is_file() const noexcept`
- `bool is_directory() const noexcept`
- `bool exists() noexcept`

### Passthrough Functions
- `Path append(const std::string& _path) const`
- `Path& operator/=(const std::string& _path)`

- `void clear() noexcept`
- `void swap(Path& other) noexcept`

- `const std::filesystem::path::value_type* c_str() const noexcept`;`
- `std::string string() const noexcept`
- `std::wstring wstring() const noexcept`

- `std::filesystem::path root_name() const`
- `std::filesystem::path root_directory() const`
- `std::filesystem::path root_path() const`
- `std::filesystem::path relative_path() const`
- `std::filesystem::path parent_path() const`
- `std::filesystem::path filename() const`
- `std::filesystem::path stem() const`
- `std::filesystem::path extension() const`

- `bool empty() const noexcept`
- `bool has_extension() const`

## Static Functions
- `bool exists(const Path& _path) noexcept`
- `Path current(const std::string& path_to_append)`

***

# Wrappers - File
Rough implementation of a filesystem. Contains the file registry where files are tracked. Doesn't support binary, use the base64 encoder instead.

## Macros
- `FILE_REGISTRY` - Raw access to the file registry.

## Static Functions
- `File& Open(const Path& path)` - Adds a file to the registry if it doesn't exist. Otherwise, returns the existing file. Usage: `File& file_txt = File::Open("path/to/file.txt");`
- `void Close(const Path& path)` - Removes a file from the registry. This doesn't have to be called at all.

## Functions
- `std::string Read()` - Read to a file.
- `void Write(const std::string& _data)` - Write to a file.

- `Path Create(const Path& path, const std::string& filename)` - Use Open() to get the file.
- `void Delete()` - No support for deleting directories because it's dangerous.

***

# Wrappers - FileList
Works like `std::vector`. Helper class to manage lists of files.

## Functions
- `void each(std::function<void(File&)> func)` - Apply a function to each file in the list. This function does NOT read or write to the files, that functionality is left to the function passed in.
- `FileList find_if(std::function<bool(const Path&)> predicate)` - Find all the files that satisfies the predicate. Best used to find files with a certain extension or name. Use `each()` to find files with a certain content within the file.

## Static Functions
- `FileList GetAllFilesInDirectory(const Path& directory)` - Gets all the files in the directory. Not recursive.
- `FileList GetAllFilesInDirectoryRecursively(const Path& directory)` - This recursively finds all the files in a directory, including all the files in subdirectories.
- `FileList Browse(...)`- Browse for a file using the file explorer. Parameters are not listed here.

***

# Wrappers - Assimp
For loading 3D models and mesh data.

## Static Functions
- `Asset::Model LoadModel(const Path& path)`

***

# Wrappers - ansi colors
Wrapper for all the ansi codes. This is for logging colors to the console.

## Macros
See `FlexEgnine/src/FlexEngine/Wrapper/ansi_color.h`.

***

# Wrappers - simd
Wrapper for SIMD operations.

## Macros
See `FlexEgnine/src/FlexEngine/Wrapper/simd.h`.

***

# Input

## Macros
See [GLFW key codes](https://www.glfw.org/docs/3.3/group__keys.html).

## Static Functions
- `void Cleanup()` - Cleans the input state, automatically called once per frame at the end.

- `bool GetKeyDown(int key)`
- `bool GetKeyUp(int key)`
- `bool GetKey(int key)`
- `bool AnyKeyDown()`
- `bool AnyKeyUp()`
- `bool AnyKey()`

- `Vector2 GetCursorPosition()`
- `Vector2 GetCursorPositionDelta()`
- `Vector2 GetMousePosition()` - Alias of `GetCursorPosition()`
- `Vector2 GetMousePositionDelta()` - Alias of `GetCursorPositionDelta()`

- `bool GetMouseButtonDown(int button)`
- `bool GetMouseButtonUp(int button)`
- `bool GetMouseButton(int button)`
- `bool AnyMouseButtonDown()`
- `bool AnyMouseButtonUp()`
- `bool AnyMouseButton()`

***

# Timer
Logs the duration automatically when it goes out of scope. Automatically disabled in release mode.

## Macros
- `FLX_SCOPED_TIMER(TEXT)`
- `FLX_SCOPED_FUNCTION_TIMER(TEXT)` - Overload to display the function signature.

***

# Data Structures - FunctionQueue
Acts like a `std::vector`. You can use stuff like [] to get an object at that index, iterate with iterators, etc.

## Types

### FunctionQueueData
- `std::function<void()> function`
- `std::string id` - Used to identify. Not required.
- `int priority` - Used to sort. Not required.

## Functions
- `void Insert(FunctionQueueData data)` - Add a function to the queue. Lowest priority will be run first. Bind Usage: `FunctionQueue::Insert({ std::bind(&GameObject::Draw, gameobject), gameobject.GetZIndex() });` Lambda Usage: `FunctionQueue::Insert({ [&gameobject]() { gameobject.Draw(); }, 0 });`
- `void Remove(const std::string& id)` - Removes a function from the queue based on its id.
- `void RemoveAndExecute(const std::string& id)` - Specialization of `Remove()`. It also runs the function immediately after removing it from the queue.
- `void Flush()` - Functions will be run in order of priority from lowest to highest. Functions with the same priority will be run in the order they were added.
- `void Sort()` - Sorts the queue based on priority. The list should always be sorted, however this is just a safety measure. This is called automatically by Flush().
- `void Dump()` - Dump the entire asset manager into the logs for debugging.

### Passthrough Functions
See `std::vector`.

***

# Data Structures - FreeQueue
See `FunctionQueue`. This is designed for objects that should be freed before the program ends to prevent memory leaks.

## Static Functions
- `void Push(const std::function<void()>& function, const std::string& id = "")` - See `Insert()`, doesn't allow sorting and creates the `FunctionQueueData` object automatically. Usage: `FreeQueue::Push([&obj]() { delete obj; }, "Object");`
- `void Remove(const std::string& id)`
- `void RemoveAndExecute(const std::string& id)`
- `void Free()` - See `Flush()`.
- `void Dump()` - Dump the entire asset manager into the logs for debugging.

***

# Data Structures - Range
Use Get() to generate random values within the range. Can also be used to store a range of values.

## Functions
- `T Range<T>::Get() const` - Generate a random number from the range. The number that is generated is inclusive of the min and max values.

***

# FlexLogger
A `.log` file is saved at the end of the program. A temporary `~$flex.log` file is created which saves log data.

The logger is not very safe. If there are too many logs, the log file may become too big for the filesystem to handle. DO NOT LOG ANYTHING IN THE UPDATE LOOP FOR EXTENDED PERIODS OF TIME.

## Macros
- `FLX_FLOW_FUNCTION()` - These macros are used to track the flow of the application.
- `FLX_FLOW_BEGINSCOPE()` - Adds an indent if you expect them to be called in pairs. Useful for tracking lifetimes and flow within code.
- `FLX_FLOW_ENDSCOPE()` - Removes an indent.

## Static Functions
- `void Debug(std::string message)` - User-defined debug messages.
- `void Flow(std::string message)` - Messages for debugging the flow of the application. Use the FLX_FLOW_FUNCTION() macro instead.
- `void Info(std::string message)` - Informational messages.
- `void Warning(std::string message)` - Warn if it could cause issues when not addressed.
- `void Error(std::string message)` - Warn about potentially damaging errors, systems can recover if dealt with.
- `void Fatal(std::string message)` - Kills the application asap to prevent it from damaging the system.

- `void DumpLogs(void)` - Dumps the logs to a file.
- `bool IsFatal(void)` - This flag is set to true when a fatal error is logged.
- `void UpdateFlowScope(int indent)` - Adds indentations to the flow to make it easier to read. Use the FLX_FLOW_BEGINSCOPE() and FLX_FLOW_ENDSCOPE() macros. This is not meant to be used directly.

***

# FlexFormatter
Uses RapidJSON to format data. Read a file, parse it, access the metadata if needed, then edit the data, before saving, and finally writing it to file. Read and write operations are done using the custom File wrapper.

## Types
- `using Version = unsigned int`

### FlxFmtMetadata
- `std::string format`
- `Version format_version`
- `Date created`
- `Date last_edited`
- `Version save_version`
- `FlxFmtFileType file_type`

### FlxFmtFile
- `FlxFmtMetadata metadata` - Metadata.
- `std::string data` - Raw data stored in the file. Serialize any binary to base64.
- `std::string Save()` - Increments the save version and updates the last edited date. Usage: `File.Write(FlxFmtFile.Save());`

## Static Functions
- `FlxFmtFile Create(const std::string& data, bool save_version_enabled)` - Creates a new FlxFmtFile wrapper.
- `FlxFmtFile Parse(FlexEngine::File& file, FlxFmtFileType expected_file_type)` - Parses the format into a FlxFmtFile using RapidJSON. If there is a parse error, an empty FlxFmtFile is returned. Usage: `FlxFmtFile flxfmtfile_scene = FlexFormatter::Parse(file_scene, FlxFmtFileType::Scene);`

***

# FlexPrefs
Not implemented yet. Will replace the old PlayerPrefs. Easy interface to store data into a config file. This is for storing settings like fullscreen or volume, not meant to store any actual gameplay data.

## Static Functions
- `void Load()` - Automatically creates a new save if it doesn't exist.
- `void Save(bool prettify)` - Prettify parameter determines whether to output the json file with indentation and spacing. Automatically creates a file if it doesn't exist.

- `void DeleteAll()` - Removes all keys and values from the preferences. Use with caution.
- `bool HasKey(const std::string& key)`
- `void DeleteKey(const std::string& key)`

- `float GetFloat(const std::string& key, float default_value)`
- `int GetInt(const std::string& key, int default_value)`
- `std::string GetString(const std::string& key, const std::string& default_value)`
- `bool GetBool(const std::string& key, bool default_value)`

- `void SetFloat(const std::string& key, float value)`
- `void SetInt(const std::string& key, int value)`
- `void SetString(const std::string& key, const std::string& value)`
- `void SetBool(const std::string& key, bool value)`

***

# FlexMath
A fully featured math library that functions like glm. Supports implicit conversion between types and swizzling through a function.

## Supported
- Vector1, Vector2, Vector3, Vector4
- Matrix1x1, Matrix4x4
- Quaternion

## constexpr Macros
- `PI`
- `PIf`
- `EPSILON`
- `EPSILONf`

## Standard Functions
- Various shorthands like `Zero`, `One`, `Up`, `Identity`, etc.

- `Vector2 Swizzle(const std::string& swizzle = "xy") const` - Pass in a vector like `[3, 4, 5]`, swizzle "xzx" to get `[3, 5, 3]`.
- `void Swizzle(Vector2& other, const std::string& swizzle = "xy")` - Same as above.

- `std::string ToString()`
- `void Dump()` - Dump the entire asset manager into the logs for debugging.

## Helper Functions

### Math Conversions
- `float radians(float degrees)`
- `double radians(double degrees)`

- `float degrees(float degrees)`
- `double degrees(double degrees)`

### Math Functions
- `T Clamp(T value, T min, T max)`

***

# Reflection
A reflection system (also called a property system) is a coding methodology or language feature which allows exposing certain information about your code to other systems at runtime. This is often used in serialization, GUIs, and other systems.

Alternatively called black magic.

## Type Descriptor
This is the method to find all TypeDescriptors.
- Usage: `FlexEngine::Reflection::TypeDescriptor* type_desc = FlexEngine::Reflection::TypeResolver<int>::Get();`

## Macros
- `FLX_REFL_SERIALIZABLE` - Enables reflection for a custom type (struct/class). Place at the top of the class definition in the .h file.
- `FLX_REFL_REGISTER_START(TYPE)` - Starts the registration of member variables for reflection. Remember to end with `FLX_REFL_REGISTER_END`. Place inside any .cpp file that includes the declaration of the custom type.
- `FLX_REFL_REGISTER_PROPERTY(VARIABLE)` - Registers a member variable for reflection. Place inside the `FLX_REFL_REGISTER_START` block. Use the name of the member variable as the argument. It's best practice to indent the block for readability.
- `FLX_REFL_REGISTER_END` - Ends the reflection registration. Pair this with `FLX_REFL_REGISTER_START`.

- `TYPE_DESCRIPTOR_LOOKUP` - This is used to deserialize the TypeDescriptor from its name. Usage: `TYPE_DESCRIPTOR_LOOKUP["int"]`.

## Base Class Functions
- `std::string ToString() const`
- `void Dump(const void* obj, std::ostream& os = std::cout, int indent_level = 0) const`
- `void Serialize(const void* obj, std::ostream& out) const`
- `void SerializeJson(const void* obj, rapidjson::Document& out)`
- `void Deserialize(void* obj, const json& value) const`

***

# UUID
Not a proper UUID implementation. Uses uniform int distribution through mt19937 to get an id. The chance of id clashing is extremely low.

## Null
- `UUID::Null`

## Static Functions
- `UUID Generate()`

## Functions
- `unsigned long long Get() const`
- `void Set(unsigned long long value)`

***

# FlexID
A loaded unique identifier management system. The first 32 bits are the ID, the next 28 bits are the generation, and the last 4 bits are the flags. The ID is used to identify the entity, the generation is used to check if the entity is still valid, and the flags are used to store additional information.

## Macros
- `FLX_ID_SETUP` - Set up the ID system locally in a class.

## Functions
- `uint64_t Create(const uint8_t flags, uint64_t& next_id, std::vector<uint64_t>& unused_ids)` - Also supports passing in flags as 4 boolean values.
- `void Destroy(uint64_t& id, std::vector<uint64_t>& unused_ids)`
- `void Decompose(const uint64_t id, uint32_t* out_id, uint32_t* out_generation, uint8_t* out_flags)` - Decomposes an id into its constituent parts.

- `uint32_t GetID(const uint64_t id)`
- `uint32_t GetGeneration(const uint64_t id)`
- `uint8_t GetFlags(const uint64_t id)`

- `void SetFlags(uint64_t& id, const uint8_t value)` - Also supports passing in flags as 4 boolean values.

***

# FlexECS
FlexECS is implemented as an archetype-based entity component system inspired by flecs. This uses the archetype pattern to store entities and components in a way that is cache friendly and allows for efficient queries.

The ECS is stored in a scene which contains the main data structure and two lookup tables.

Make sure that the correct scene is set as the active scene before running any functions. Also note that some functions are scene specific and others are static functions that work on the active scene.

## Scene Reference
- [static] `Scene::Null` → Prefer this over `nullptr` or `NULL`

- [static] `CreateScene()` → Create a new scene, automatically sets it as the new active scene
- [static] `GetActiveScene()` → Returns the active scene as a `std::shared_ptr`
- [static] `SetActiveScene()` → Sets a scene as the active scene, can pass in a `std::shared_ptr` or a `Scene` object, which will be converted into a shared pointer

- [static] `CreateEntity()` → Creates a new entity and gives it the default archetype which is for storing the entity's name. Entities are registered this way. Creating an `Entity` through other methods will not register it with the ECS.
- [static] `DestroyEntity()` → Removes and unregisters an entity.

- [static] `CloneEntity()` → Clones an entity in the current scene.
- [static] `SaveEntityAsPrefab()` → Saves an entity in the current scene to a .flxprefab file. By default under assets/prefab

- `Save()` → Saves the scene to a file
- [static] `Load()` → Loads a scene from a file and returns a `Scene` object. It does not replace the current active scene, that is handled by the developer.
- [static] `SaveActiveScene()` → Helper function to save the active scene to a file.

- `View()` → Create a system view (*list of entities with the specified components*)
  - Example use case
      
    ```cpp
    // Pattern for an ECS system.
    
    // The View() template function will return all the entities that
    // has the specified components.
    // Add more components to get 
    for (auto& entity : FlexECS::Scene::GetActiveScene()->View<Rotation>())
    {
      // Any component guards to reject certain entities.
      // This is not ideal, usually this can be solved by reworking
      // the components. Plan better!
      if (entity.HasComponent<Camera>()) continue;
      
      // Get all the components, make sure to get by reference if
      // it is being edited.
      // Use const or copy small values if it is meant to be read-only.
      // Alternatively, get the shared pointer.
      //ComponentData<Rotation> rotation = entity.GetComponent<Rotation>();
      auto& rotation = entity.GetComponent<Rotation>()->rotation;
      
      // Edit the component data however you wish.
      // In this case, it rotates the entity.
      rotation.y += 0.5f;
      if (rotation.y > 360.0f) rotation.y -= 360.0f;
    }
    ```

## Entity Reference
- [static] `Entity::Null` → Prefer this over `nullptr` or `NULL`

- `HasComponent()` → Checks if that entity has a component
- `GetComponent()` → Gets the component or returns `nullptr` if it doesn’t exist
- `TryGetComponent()` → Specialization that returns `true` or `false` if the get operation was successful. This is a non-destructive way to get the component.
- `AddComponent()` → Adds a new component and allows data to be passed in to the constructor. Works very similarly to `std::make_shared`.
- `RemoveComponent()` → Removes a component

## Prefabs.h
- `SpawnEntityFromPrefab()` → Returns an entity created from the prefab of that name which was passed in

## Data Structure Reference

📌 **Macros**

These are typically never used outside of internal functions, but it’s good to know that you can quickly access the current scene’s data structure with a macro.

- `ARCHETYPE_INDEX` — Find an archetype by its list of component ids
- `ENTITY_INDEX` — Find the archetype for an entity
- `COMPONENT_INDEX` — Find the column for a component in an archetype

---

- **Archetype Index** [`std::unordered_map<ComponentIDList, Archetype>`]
    - **`ComponentIDList`** [`std::vector<ComponentID>`] → *Key*
    - **`Archetype`** [`struct`] → *Value*
        - `ArchetypeID` [`std::size_t`] (id)
        - `ComponentIDList` [`std::vector<ComponentID>`] (type)
        - `ArchetypeTable` [`std::vector<Column>`] (archetype_table)
            - `Column` [`std::vector<ComponentData<void>>`]
                - `ComponentData` [`std::shared_ptr<T>`]
        - `std::vector<EntityID>` (entities)
        - `std::unordered_map<ComponentID, ArchetypeEdge>` (edges)
            - `ComponentID` → *Key*
            - `ArchetypeEdge` [`struct`] → *Value*
                - `Archetype*` (add)
                - `Archetype*` (remove)
- **Entity Index** [`std::unordered_map<EntityID, EntityRecord>`]
    - **`EntityID` [**`std::size_t`] → *Key*
    - **`EntityRecord`** [`struct`] → *Value*
        - `Archetype*` (archetype)
        - `ArchetypeID` [`std::size_t`] (archetype_id)
- **Component Index** [`std::unordered_map<ComponentID, ArchetypeMap>`]
    - **`ComponentID` [**`std::string`] → *Key*
    - **`ArchetypeMap`** [`std::unordered_map<ArchetypeID, ArchetypeRecord>`] → *Value*
        - `ArchetypeID` [`std::size_t`] → *Key*
        - `ArchetypeRecord` [`struct`] → *Value*
            - `std::size_t` (column)

---

- **`EntityID` [**`std::size_t`]
    - Represents an entity
    - Not done yet
- **`ComponentID` [**`std::string`]
    - Stores the string representation of a TypeDescriptor
    - Deserialize this manually using the `TYPE_DESCRIPTOR_LOOKUP` macro
- **`ArchetypeID`** [`std::size_t`]
    - Unique identifier for archetypes
    - Used to match up archetype pointers to their original archetype when deserializing
- **`ComponentIDList`** [`std::vector<ComponentID>`]
    - List of component ids
    - Serialize this to use as the archetype’s key
- **`ComponentData`** [`std::shared_ptr<T>`]
    - Stores the actual component data
    - It’s a shared pointer so other systems can operate on it
- **`Column`** [`std::vector<ComponentData<void>>`]
    - Each column is a type of component
    - The index of columns are aligned, so column1[0] and column2[0] are both owned by the same entity
- **`Row`** [`std::vector<Column>`]
    - Many columns form an archetype
    - The columns of components are sorted lexographically
- **`ArchetypeTable`** [`Row`]
    - Just an alias

***

# Asset Manager
AssetManager does not have any safety checks if it's loaded or not. Store more data types by adding a new type in the variant, then implementing a serializer/deserializer in the manager. Remember to update the filesystem with the new supported file endings.

## Types
- AssetKey (`std::string`) - File path to the asset, hardcoded to be relative to the default directory. Used to find assets.
- AssetVariant (`std::variant<Asset::Texture, Asset::Shader, Asset::Model>`) - This is just a C++ RAII version of the C-style union. Stores 3 different types at the same memory location.

## Macros
- `FLX_ASSET_GET(TYPE, KEY)` - Get an asset object from the asset manager. Example usage: `FLX_ASSET_GET(Asset::Texture, R"(/images/flexengine/flexengine-256.png)")`.

## Static Functions
- `AssetKey AddTexture(const std::string& assetkey, const Asset::Texture& texture)` - Add a custom program generated texture to an /internal root path. This is for adding textures to the asset manager programmatically instead of through a file in the asset folder.
- `void Load()` - Loads all assets from the default directory.
- `void Unload()` - Unloads all assets.
- `AssetVariant* Get(AssetKey key)` - Use the macro to get instead.
- `Path DefaultDirectory()` - The hardcoded default directory which is /assets.
- `void Dump()` - Dump the entire asset manager into the logs for debugging.

***

# Renderer

## Renderer2DProps
- `std::string shader`
- `std::string texture`
- `Vector3 color`
- `Vector3 color_to_add`
- `Vector3 color_to_multiply`
- `Vector2 position`
- `Vector2 scale`
- `Vector2 window_size`
- `Alignment alignment`

### Alignment
- `Alignment_Center = 0`
- `Alignment_TopLeft = 1`

## Functions
- `uint32_t GetDrawCalls()`
- `static uint32_t GetDrawCallsLastFrame()`

- `bool IsDepthTestEnabled()`
- `void EnableDepthTest()`
- `void DisableDepthTest()`

- `bool IsBlendingEnabled()`
- `void EnableBlending()`
- `void DisableBlending()`

- `void ClearFrameBuffer()`
- `void ClearColor(const Vector4& color)`

- `void Draw(GLsizei size)`

- `void DrawTexture2D(const Renderer2DProps& props)` - Standalone helper function to draw a texture. Uses an internal unit square mesh to draw the texture. Pass in a shader that supports the texture and color uniforms.

***

# Renderer - Texture
Texture class to load and unload textures. Wraps around OpenGL texture functions and uses stb_image.h to load images. Can be used to load textures from files or create textures from memory. Can be used to bind and unbind textures for OpenGL.

## Macros
- `IMGUI_IMAGE(TEXTURE)` - Helper macro to display a texture for ImGui using the ImGui::Image function. Example usage: `ImGui::Image(IMGUI_IMAGE(texture_variable));`

## Functions
- `void Load()` - Load the default texture.
- `void Load(const Path& path_to_texture)` - Load a texture from a path.
- `void Unload()`

- `void Bind(const Shader& shader, const char* name, unsigned int texture_unit) const` - Bind to OpenGL.
- `void Unbind() const`

- `unsigned int GetTexture() const` - OpenGL texture index.
- `unsigned char* GetTextureData() const` - The raw texture data itself.
- `int GetWidth() const`
- `int GetHeight() const`
- `float GetWidthF() const`
- `float GetHeightF() const`
- `void* GetTextureImGui() const` - Helper function for ImGui.

***

# Renderer - Shader

## Functions
- `void Create(const Path& path_to_vertex_shader, const Path& path_to_fragment_shader)`
- `void Destroy()`

- `void Use() const`
- `unsigned int Get() const`

- `void SetUniform_bool(const char* name, bool value)`
- `void SetUniform_int(const char* name, int value)`
- `void SetUniform_float(const char* name, float value)`
- `void SetUniform_vec2(const char* name, const Vector2& vector)`
- `void SetUniform_vec3(const char* name, const Vector3& vector)`
- `void SetUniform_mat4(const char* name, const Matrix4x4& matrix)`

***

# Renderer - Buffer

## VertexArray
- `void Bind() const`
- `void Unbind() const`

- `VertexArray* Create(unsigned int binding_point)` - Best practice to store the pointer in a unique_ptr or shared_ptr. Usage: `std::unique_ptr<VertexArray> vertex_array; vertex_array.reset(VertexArray::Create());`

## VertexBuffer
- `void Bind() const`
- `void Unbind() const`

- `VertexBuffer* Create(Vertex* vertices, std::size_t size, unsigned int binding_point)` - Best practice to store the pointer in a unique_ptr or shared_ptr. Usage: `std::unique_ptr<VertexBuffer> vertex_buffer; vertex_buffer.reset(VertexBuffer::Create(vertices.data(), sizeof(vertices));`

## IndexBuffer
- `void Bind() const`
- `void Unbind() const`

- `GLsizei GetCount() const`

- `IndexBuffer* Create(unsigned int* indices, GLsizei count, unsigned int binding_point)` - Best practice to store the pointer in a unique_ptr or shared_ptr. Usage: `std::unique_ptr<IndexBuffer> index_buffer; index_buffer.reset(IndexBuffer::Create(indices, sizeof(indices) / sizeof(unsigned int)));`

***
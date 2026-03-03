
# Overview

**Handles** are the core building blocks for Fragment. They bind logic to specific UI instances and manage the rendering lifecycle, the state, and the side effects for your component.

A **Handle** is an object that:
1. Resolves a path to a UI instance in the PlayerGui's hierarchy (e.g., `ScreenGui -> Frame -> TextButton`)
2. Renders by executing an internal renderer function whenever the state changes
3. Manages local state, effects, connections, actions, and child instances
4. Cleans up resources automatically on re-render or destruction

Handles are only created once and can be reused throughout your app. They are directly registered in Fragment's internal registry and can be retrieved by their name.

<br />

# Type Definitions

```luau
export type Data = { [string]: any }

export type Renderer = (element: Instance, data: Data) -> ()

export type EffectFn = () -> (() -> ())?

export type ActionFn = (...any) -> any

export type Handle = {
    -- Creation
    newHandle: (name: string, path: { string }) -> Handle,
    
    -- Renderer
    __call: (self: Handle, renderer: Renderer) -> Handle,
    
    -- State & Hooks
    bind: (self: Handle, initialValue: any) -> (() -> any, (any) -> ()),
    derive: (self: Handle, fn: () -> any, deps: { any }) -> () -> any,
    hold: (self: Handle, fn: (...any) -> any, deps: { any }) -> (...any) -> any,
    await: (self: Handle, fn: () -> any, deps: { any }?) -> { status: string, value: any, error: any },
    pull: (self: Handle, ctx: any) -> any,
    useState: (self: Handle, initialValue: any) -> (() -> any, (any) -> ()),
    
    -- Lifecycle
    Effect: (self: Handle, fn: EffectFn) -> (),
    Once: (self: Handle, fn: () -> ()) -> (),
    
    -- Events
    Connect: (self: Handle, name: string, signal: RBXScriptSignal, callback: (...any) -> ()) -> (),
    Disconnect: (self: Handle, connName: string) -> (),
    
    -- Children
    RegisterContainer: (self: Handle, frame: Instance) -> Container,
    
    -- Subscriptions
    watch: (self: Handle, ...: string) -> Handle,
    
    -- Internal
    Render: (self: Handle) -> (),
    _Resolve: (self: Handle) -> boolean,
    _IsVisible: (self: Handle) -> boolean,
}

export type Container = {
    UpsertChild: (keyOrChild: any, child: Instance?) -> Instance,
    InsertChild: (key: string, child: Instance) -> Instance,
    GetChild: (key: string) -> Instance?,
    GetAllChildren: () -> { [string]: Instance },
    UpdateChild: (key: string, fn: (Instance) -> ()) -> (),
    DeleteChild: (key: string) -> (),
    ClearChildren: () -> (),
}
```

<br />

# Creating a Handle

`Fragment.newHandle(name: string, path: { string })`

Create a new handle bound to a specific UI instance path.

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `name`    | `string`     | Unique identifier for the handle (used in registry)      |
| `path`    | `{ string }` | Array of instance names from PlayerGui to target element |

**Returns**: `Handle` - The created handle object

**Example**:
```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Fragment = require(ReplicatedStorage.Fragment)

-- Create a handle for a button at PlayerGui → ScreenGui → MainFrame → SubmitButton
local Handle = Fragment.newHandle("SubmitButton", { "ScreenGui", "MainFrame", "SubmitButton" })

return Handle(function(element: TextButton)
    element.Text = "Submit"
    
    Handle.Connect("Click", element.Activated, function()
        print("Button clicked!")
    end)
end)
```

**Important notes**:
- **Path Resolution**: The path is resolved starting from `Player.LocalPlayer.PlayerGui`, so **DO NOT** include `"PlayerGui"` in the path array.
- **WaitForChild**: Fragment automatically uses `WaitForChild` during resolution. Make sure every instance in the `path` parameter exists or it may infinitely yield the script.
- **Unique Names**: Make sure you name your different handles uniquely. Duplicate names will overwrite existing handles with a warning.
- **Return the Handle**: When using `Fragment.load()`, ensure your ModuleScript returns the handle after calling it with a renderer.

<br />

# Handle Methods

Handles have a bunch of different methods you can and should use in complex apps.

## `bind`

Creates a reactive local state binding, similar to React's `useState`.

**Signature**:
```luau
Handle:bind(initialValue: any): (() -> any, (any) -> ())
```

**Parameters**:
| Parameter      | Type         | Description                                              |
|----------------|--------------|----------------------------------------------------------|
| `initialValue` | `any`        | The initial value for the state                          |

**Returns**: `(getter: () -> any, setter: (any) -> ())` - A getter and a setter function

**Example**:
```luau
local count, setCount = Handle:bind(0)

Handle.Connect("Increment", button.Activated, function()
    setCount(count() + 1)
end)

label.Text = `Count: {count()}`
```

**Important**:
- The setter triggers a re-render of the component unless the previous value is identical to the new value.
- It must be called **inside the renderer function**. 
- Call order must be consistent across renders.

## `derive`

Creates a memoized derived value that recomputes only when dependencies change.

**Signature**:
```luau
Handle:derive(fn: () -> any, deps: { any }): () -> any
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `fn`      | `() -> any`  | Function that computes the derived value                 |
| `deps`    | `{ any }`    | Array of dependencies                                    |

**Returns**: `() -> any` - A function that returns the derived value

**Example**:
```luau
local fullName = Handle:derive(function()
    return firstName() .. " " .. lastName()
end, { firstName(), lastName() })

label.Text = fullName()
```

**Important**:
- The function is only recomputed if the dependencies change.
- It must be called **inside the renderer function**.
- Call order must be consistent across renders.

## `hold`

Memoizes a function based on dependencies.

**Signature**:
```luau
Handle:hold(fn: (...any) -> any, deps: { any }): (...any) -> any
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `fn`      | `(...any) -> any` | Function to memoize                                  |
| `deps`    | `{ any }`    | Array of dependencies                                    |

**Returns**: `(...any) -> any` - The memoized function

**Example**:
```luau
local memoizedCallback = Handle:hold(function(x, y)
    return x + y
end, { dependency })
```

**Important**:
- The function is only updated if the dependencies change.
- It must be called **inside the renderer function**.
- Call order must be consistent across renders.

## `await`

Handles asynchronous operations with loading states.

**Signature**:
```luau
Handle:await(fn: () -> any, deps: { any }?): { status: string, value: any, error: any }
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `fn`      | `() -> any`  | Async function to execute                                |
| `deps`    | `{ any }?`   | Optional array of dependencies                           |

**Returns**: `{ status: string, value: any, error: any }` - Async operation state

**Example**:
```luau
local asyncState = Handle:await(function()
    return HttpService:JSONDecode(game:HttpGet("https://example.com/api"))
end, { url })

if asyncState.status == "resolved" then
    label.Text = asyncState.value
elseif asyncState.status == "pending" then
    label.Text = "Loading..."
else
    label.Text = "Error: " .. asyncState.error
end
```

**Important**:
- The async function is executed in a new thread.
- It must be called **inside the renderer function**.
- Call order must be consistent across renders.

## `pull`

Pulls value from a context.

**Signature**:
```luau
Handle:pull(ctx: any): any
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `ctx`     | `any`        | Context object                                           |

**Returns**: `any` - The context value

**Example**:
```luau
local theme = Handle:pull(ThemeContext)

frame.BackgroundColor3 = theme.primaryColor
```

**Important**:
- It must be called **inside the renderer function**.

## `useState`

Creates a local state for the handle.

**Signature**:
```luau
Handle:useState(initialValue: any): (() -> any, (any) -> ())
```

**Parameters**:
| Parameter      | Type         | Description                                              |
|----------------|--------------|----------------------------------------------------------|
| `initialValue` | `any`        | The initial value for the state                          |

**Returns**: `(getter: () -> any, setter: (any) -> ())` - A getter and a setter function

**Example**:
```luau
local count, setCount = Handle:useState(0)

Handle.Connect("Increment", button.Activated, function()
    setCount(count() + 1)
end)

label.Text = `Count: {count()}`
```

**Important**:
- The setter triggers a re-render of the component unless the previous value is identical to the new value.

## `Effect`

Registers a side effect function.

**Signature**:
```luau
Handle:Effect(fn: EffectFn): ()
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `fn`      | `EffectFn`   | Effect function (may return a cleanup function)          |

**Example**:
```luau
Handle.Effect(function()
    print("Mounted")
    
    return function()
        print("Unmounted")
    end
end)
```

**Important**:
- It must be called **inside the renderer function**.
- Call order must be consistent across renders.

## `Once`

Executes a function once when the handle is first rendered.

**Signature**:
```luau
Handle:Once(fn: () -> ()): ()
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `fn`      | `() -> ()`   | Function to execute once                                 |

**Example**:
```luau
Handle.Once(function()
    print("This runs only once!")
end)
```

**Important**:
- It must be called **inside the renderer function**.

## `Connect`

Connects a signal to a callback.

**Signature**:
```luau
Handle:Connect(name: string, signal: RBXScriptSignal, callback: (...any) -> ()): ()
```

**Parameters**:
| Parameter  | Type         | Description                                              |
|------------|--------------|----------------------------------------------------------|
| `name`     | `string`     | Unique name for the connection                           |
| `signal`   | `RBXScriptSignal` | Signal to connect to                                 |
| `callback` | `(...any) -> ()` | Callback function                                   |

**Example**:
```luau
Handle.Connect("Click", button.Activated, function()
    print("Button clicked!")
end)
```

**Important**:
- It must be called **inside the renderer function**.

## `Disconnect`

Disconnects a named connection.

**Signature**:
```luau
Handle:Disconnect(connName: string): ()
```

**Parameters**:
| Parameter  | Type         | Description                                              |
|------------|--------------|----------------------------------------------------------|
| `connName` | `string`     | Name of the connection to disconnect                     |

**Example**:
```luau
Handle.Disconnect("Click")
```

## `RegisterContainer`

Creates a container for managing child instances.

**Signature**:
```luau
Handle:RegisterContainer(frame: Instance): Container
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `frame`   | `Instance`   | Parent instance for the container                        |

**Returns**: `Container` - The container object

**Example**:
```luau
local container = Handle:RegisterContainer(frame)

container.UpsertChild("Button", Instance.new("TextButton"))
```

**Important**:
- It must be called **inside the renderer function**.

## `watch`

Sets data subscriptions for the handle.

**Signature**:
```luau
Handle:watch(...: string): Handle
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `...`     | `string`     | Data keys to watch                                       |

**Returns**: `Handle` - The handle instance

**Example**:
```luau
Handle:watch("user", "settings")
```

## `Render`

Renders the handle and processes effects.

**Signature**:
```luau
Handle:Render(): ()
```

**Example**:
```luau
Handle:Render()
```

## `_Resolve`

Resolves the handle's element path in the UI hierarchy.

**Signature**:
```luau
Handle:_Resolve(): boolean
```

**Returns**: `boolean` - True if resolution succeeded, false otherwise

**Example**:
```luau
if not Handle:_Resolve() then
    warn("Failed to resolve handle path!")
end
```

## `_IsVisible`

Checks if the handle's element is visible.

**Signature**:
```luau
Handle:_IsVisible(): boolean
```

**Returns**: `boolean` - True if element is visible, false otherwise

**Example**:
```luau
if Handle:_IsVisible() then
    print("Element is visible")
end
```

<br />

# Container Methods

Containers are used to manage child instances within a handle.

## `UpsertChild`

Inserts or updates a child instance in the container.

**Signature**:
```luau
container:UpsertChild(keyOrChild: any, child: Instance?): Instance
```

**Parameters**:
| Parameter      | Type         | Description                                              |
|----------------|--------------|----------------------------------------------------------|
| `keyOrChild`   | `any`        | Key (string) or child instance                           |
| `child`        | `Instance?`  | Child instance (optional if first param is instance)     |

**Returns**: `Instance` - The existing or new child instance

**Example**:
```luau
container:UpsertChild("Button", Instance.new("TextButton"))
```

## `InsertChild`

Inserts a new child instance with a specific key.

**Signature**:
```luau
container:InsertChild(key: string, child: Instance): Instance
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `key`     | `string`     | Unique key for the child                                 |
| `child`   | `Instance`   | Child instance to insert                                 |

**Returns**: `Instance` - The existing or new child instance

**Example**:
```luau
container:InsertChild("Button", Instance.new("TextButton"))
```

## `GetChild`

Gets a child instance by key.

**Signature**:
```luau
container:GetChild(key: string): Instance?
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `key`     | `string`     | Key of the child to retrieve                             |

**Returns**: `Instance?` - The child instance or nil if not found

**Example**:
```luau
local button = container:GetChild("Button")
```

## `GetAllChildren`

Gets all children in the container.

**Signature**:
```luau
container:GetAllChildren(): { [string]: Instance }
```

**Returns**: `{ [string]: Instance }` - Table of all children

**Example**:
```luau
local children = container:GetAllChildren()
```

## `UpdateChild`

Updates a child instance with a function.

**Signature**:
```luau
container:UpdateChild(key: string, fn: (Instance) -> ()): ()
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `key`     | `string`     | Key of the child to update                               |
| `fn`      | `(Instance) -> ()` | Update function                                      |

**Example**:
```luau
container:UpdateChild("Button", function(button)
    button.Text = "Click me!"
end)
```

## `DeleteChild`

Deletes a child instance by key.

**Signature**:
```luau
container:DeleteChild(key: string): ()
```

**Parameters**:
| Parameter | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `key`     | `string`     | Key of the child to delete                               |

**Example**:
```luau
container:DeleteChild("Button")
```

## `ClearChildren`

Clears all children from the container.

**Signature**:
```luau
container:ClearChildren(): ()
```

**Example**:
```luau
container:ClearChildren()
```
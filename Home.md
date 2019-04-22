# Credit

All credit to David Barr, aka javidx9, for creating the original olcPixelGameEngine.h.

    YouTube:        https://www.youtube.com/javidx9
                    https://www.youtube.com/javidx9extra
    Discord:	https://discord.gg/WhwHUMV
    Twitter:	https://www.twitter.com/javidx9
    Twitch:	        https://www.twitch.tv/javidx9
    GitHub:	        https://www.github.com/onelonecoder
    Homepage:     	https://www.onelonecoder.com
    Patreon:	https://www.patreon.com/javidx9

# Changes From Original Version
* SDL-based graphics and event handling
* Added controller support 
* Added controller support flag to PixelGameEngine::Construct
* Added some SDL-specific settings
* Removed some now unnecessary preprocessor stuff

# Added Utilities

##  enum class ControllerButton

```cpp
enum class ControllerButton
{
    A, B, X, Y, L, R,
    UP, DOWN, LEFT, RIGHT,
    BACK, START, GUIDE,
    LEFTSTICK, RIGHTSTICK,
    NUM_BUTTONS
};
```
Used with the GetControllerButton function similar to enum Key. It's an enum class to avoid conflicts with enum Key.

##  enum ControllerAxis

```cpp
enum ControllerAxis
{
    LEFTX, LEFTY, RIGHTX, RIGHTY,
    LEFTTRIGGER, RIGHTTRIGGER,
    NUM_AXES
};
```

Used with the GetControllerAxis and GetControllerAxisNormalized functions, also similar to enum Key.

## PixelGameEngine::GetControllerButton

```cpp
HWButton PixelGameEngine::GetControllerButton(ControllerButton button)
{
    return pControllerButtonState[(int)button];
}
```

Returns an HWButton representing the state of the button on the controller. The state is handled exactly like keyboard keys.

## PixelGameEngine::GetControllerAxis

```cpp
int16_t PixelGameEngine::GetControllerAxis(ControllerAxis axis)
{
    return pControllerAxisState[axis];
}
```

Returns a the state of the given axis of the controller. The state is a value between -32768 and 32767 for joysticks, or between 0 and 32767 for triggers. For the x-axis of a joystick, left is negative and right is positive. On the y-axis, up is negative and down is positive.

## PixelGameEngine::GetControllerAxisNormalized

```cpp
float PixelGameEngine::GetControllerAxisNormalized(ControllerAxis axis)
{
    return (float)pControllerAxisState[axis] / 32768.0f;
}
```

Similar to GetControllerAxis in that it returns an axis state, but now its is normalized to between -1.0f and 1.0f.

## struct SDLSettings

```cpp
struct SDLSettings
{
    int windowX = SDL_WINDOWPOS_UNDEFINED;
    int windowY = SDL_WINDOWPOS_UNDEFINED;
    
    Uint32 initFlags = SDL_INIT_VIDEO;
    Uint32 windowFlags = SDL_WINDOW_SHOWN;
    Uint32 rendererFlags = SDL_RENDERER_ACCELERATED;
};
```

Mostly for advanced SDL users, this is used with SetEngineSDLSettings to configure the flags on initialization of SDL.

## SetEngineSDLSettings

```cpp
void PixelGameEngine::SetEngineSDLSettings(const SDLSettings& settings)
{
    nWindowX = settings.windowX;
    nWindowY = settings.windowY;
    initFlags = settings.initFlags;
    windowFlags = settings.windowFlags;
    rendererFlags = settings.rendererFlags;
}
```

Simply sets the settings based on the passed in struct.

# Known Issues

* SDL doesn't seem to be receiving window focus events, so IsFocused() does not function, however, the window will not receive input events unless in focus anyway

# Pinry VR Gallery - Quest 2 WebXR Viewer
<img src="https://pinry.whistlehog.com/media/7/b/7b802503034243c2f9e2ade00634f420/Untitled_video_-_Made_with_Clipchamp_2.gif">
A WebXR-powered virtual reality gallery for browsing your Pinry image collection on Meta Quest 2. Experience your pinned images in an immersive 3D environment with smooth scrolling, interactive selection, and high-quality texture loading.

## Features

- **WebXR Support**: Full Quest 2 VR experience with hand tracking and controller support
- **Immersive Gallery**: Images displayed in a curved wall layout around you
- **Progressive Loading**: Smart texture loading system (thumbnails → standard → full resolution)
- **Interactive Selection**: Pull images forward for detailed viewing with super-zoom capability
- **Smooth Scrolling**: Thumbstick-based scrolling through your entire collection
- **Auto-Detection**: Automatically uses the current domain for API calls
- **Desktop Fallback**: Works with mouse/keyboard when WebXR isn't available

## Requirements

- **Hardware**: Meta Quest 2 (or compatible WebXR headset)
- **Browser**: Quest 2's built-in browser (or any WebXR-compatible browser)
- **Server**: A web server hosting the HTML file (or use a local server)
- **Pinry Instance**: Access to a Pinry API (v2) endpoint

## Quick Start

1. **Host the file**: Place `index.html` on a web server accessible from your Quest 2 AND on the domain/webserver that you host Pinry! 
2. **Open in Quest**: Navigate to the URL in the Quest 2 browser
3. **Enter VR**: The browser should prompt you to enter VR mode
4. **Start browsing**: Your pins will load automatically

## Controls

### Quest 2 Controllers

- **Thumbstick (Up/Down)**: Scroll through the gallery
- **Trigger**: Select/pull forward a hovered image, or send back the active image
- **Squeeze**: Send the active image back to the wall
- **Controller Ray**: Point at images to hover and select

### Desktop (Fallback)

- **Mouse**: Look around, click to select images
- **Right-Click**: Send active image back
- **Scroll Wheel**: Scroll through gallery (if supported)

## Configuration

Edit the configuration section in `index.html` (around line 69):

```javascript
const PINRY_BASE = window.location.origin;  // Auto-detects current domain
const BOARD = null;                          // Filter by board ID (optional)
const TOKEN = null;                          // API token for private boards (optional)
const USE_THUMBS = true;                    // Use thumbnails for initial load
```

### Configuration Options

- **PINRY_BASE**: Automatically set to the current domain. Change if you need a different API endpoint.
- **BOARD**: Set to a board ID (number) to filter pins to a specific board. Leave `null` for all pins.
- **TOKEN**: Set to your Pinry API token string for accessing private boards. Leave `null` for public boards.
- **USE_THUMBS**: Set to `true` to load thumbnails first (faster), `false` to load standard quality immediately.

## How It Works

### Gallery Layout
- Images are arranged in a curved wall (6 columns by default)
- Images are automatically sized based on their aspect ratio
- Layout scrolls vertically as you browse

### Image Loading System
1. **Placeholder**: Shows immediately while loading
2. **Thumbnail**: Loads first for quick preview (if `USE_THUMBS` is true)
3. **Standard**: Loads for visible images
4. **Full Resolution**: Loads when an image is pulled forward

### Selection System
- **Hover**: Point at an image to highlight it
- **Pull Forward**: Trigger on a hovered image to pull it forward
- **Super Zoom**: Trigger again on a pulled image to zoom in 4x
- **Send Back**: Squeeze or trigger again to return image to wall

## Technical Details

### Built With
- **Babylon.js 7.12.0**: 3D rendering engine
- **WebXR API**: VR/AR support
- **Pinry API v2**: Image data source

### Performance Features
- **Object Pooling**: Reuses frame objects for better performance
- **Visibility Culling**: Only renders visible images
- **Progressive Texture Loading**: Loads higher quality textures on demand
- **Smooth Animations**: Bezier curve-based pull animations

### API Endpoints Used
- `GET /api/v2/pins/` - Fetches pin data with pagination
  - Query parameters: `limit`, `offset`, `board` (optional)

## Troubleshooting

### No Controller Rays Visible
- Make sure you're using the Quest 2 browser (not a desktop browser)
- Check that WebXR is enabled in your browser settings
- The log will show warnings if controllers aren't detected

### Images Not Loading
- Check that `PINRY_BASE` points to a valid Pinry instance
- Verify CORS is enabled on your Pinry server
- Check the browser console for API errors
- Ensure you have a valid `TOKEN` if accessing private boards

### WebXR Not Available
- The app will fall back to desktop mode automatically
- You can still browse with mouse/keyboard
- Check that your browser supports WebXR

### Performance Issues
- Reduce `FETCH_SIZE` if loading too many images at once
- Set `USE_THUMBS = true` for faster initial load
- Check that your Pinry server can handle the API load

## Customization

### Layout Parameters
Edit these constants to change the gallery layout:
- `COLS`: Number of columns (default: 6)
- `ROWS`: Number of rows per page (default: 6)
- `FRAME_W`: Frame width in meters (default: 0.7)
- `FRAME_H`: Frame height in meters (default: 0.45)
- `GAP`: Gap between frames (default: 0.09)
- `WALL_RADIUS`: Distance from center to wall (default: 2.35)

### Visual Customization
- `BORDER_DEFAULT`: Default border color
- `BORDER_HOVER`: Hover border color
- `BORDER_PULL`: Selected border color
- `ROOM_TEXTURE_URL`: Background room texture
- `scene.clearColor`: Background color

## License

This project is provided as-is. Make sure you have proper rights to use any images displayed through your Pinry instance.

## Notes

- The app automatically detects the current domain for API calls
- Images are shuffled on initial load for variety
- The gallery supports infinite scrolling (loads more as you scroll)
- Controller input is filtered to the primary controller to avoid conflicts


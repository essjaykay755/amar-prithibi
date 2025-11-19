# আমার পৃথিবী (Amar Prithibi)

A 3D voxel-based world building game built with Three.js and WebGL. The title "আমার পৃথিবী" translates to "My World" in Bengali.

## 🎮 Features

- **First-person 3D world** with mouse-look controls
- **Voxel building and destruction** - Create and destroy blocks in real-time
- **Physics system** with gravity, collision detection, and jumping mechanics
- **Multiple block types** with different colors (grass, dirt, stone, wood)
- **Procedural terrain generation** using sine/cosine functions
- **Smooth controls** with WASD movement and mouse interaction
- **Crosshair and selection ghost** for precise block placement
- **Sky fog effect** for depth perception

## 🕹️ Controls

| Control | Action |
|---------|--------|
| **W/A/S/D** | Move forward/left/back/right |
| **Mouse** | Look around (first-person view) |
| **Left Click** | Break/destroy block |
| **Right Click** | Place block |
| **Space** | Jump (when on ground) |
| **1-4** | Select block type/color |

## 🚀 Getting Started

### Prerequisites

- A modern web browser with WebGL support
- No additional dependencies required - runs directly in the browser

### Running the Game

1. Clone or download the repository
2. Open `index.html` in your web browser
3. Click on the title screen to start playing
4. Move your mouse to look around and use the keyboard controls

## 🛠️ Technical Details

### Architecture

- **Graphics**: Three.js for 3D rendering and WebGL
- **Physics**: Custom collision detection system with spatial hashmap (O(1) lookups)
- **Controls**: PointerLockControls for first-person camera control
- **Rendering**: WebGL renderer with antialiasing and fog effects

### Key Components

- **Spatial Hashmap**: Efficient collision detection using coordinate-based lookup
- **Block System**: Voxel-based world with grid-aligned blocks
- **Player Physics**: Gravity, friction, and collision resolution
- **Raycasting**: Block selection and interaction system
- **Terrain Generation**: Procedural world generation with mathematical functions

### Configuration

- **Block Size**: 5 units
- **World Size**: 20x20 blocks (adjustable)
- **Player Height**: 8 units (1.6 blocks)
- **Player Radius**: 1.5 units
- **Gravity**: 300 units/s²
- **Jump Force**: 120 units
- **Move Speed**: 400 units/s

## 🎨 Block Types

1. **Grass** (Green) - Surface blocks
2. **Dirt** (Brown) - Underground blocks
3. **Stone** (Gray) - Building material
4. **Wood** (Brown) - Building material

## 🌍 World Generation

The terrain is generated procedurally using:
- Mathematical functions for height variation
- Sine and cosine waves for natural-looking terrain
- Border walls to prevent falling off the world
- Solid foundation blocks underneath visible terrain

## 🐛 Known Issues

- Occasionally the player might get stuck if placing blocks too close to themselves
- WebXR/VR support not implemented
- No save/load functionality (world resets on refresh)

## 🤝 Contributing

Feel free to fork and modify the project! Some potential improvements:
- Add more block types and textures
- Implement world saving/loading
- Add multiplayer support
- Include sound effects
- Create a proper UI system

## 📝 License

This project was created as a learning experiment and demonstration of Three.js capabilities.

## 👨‍💻 Author

**Subhojit Karmakar**
- Built as a personal project to explore 3D web development
- Demonstrates voxel-based game mechanics in the browser

---

*Made with ❤️ using Three.js and pure JavaScript*
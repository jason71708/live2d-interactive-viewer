# 🎭 Live2D Interactive Viewer

An interactive web-based Live2D Cubism 3 model viewer with full expression and motion control, featuring keyboard shortcuts and VTube Studio compatibility.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Live2D](https://img.shields.io/badge/Live2D-Cubism%203-ff69b4.svg)
![PIXI.js](https://img.shields.io/badge/PIXI.js-6.5.2-green.svg)

![Live2D Interactive Viewer](./cover.jpg)

---

## ✨ Features

### 🎨 Expression System
- **20+ Expressions** - Full facial expression control
- **Toggle Support** - Click to activate/deactivate expressions
- **Stack Multiple** - Combine expressions for unique looks
- **Visual Feedback** - Buttons light up when active
- **Real-time Info** - See active expressions at a glance

### 🎬 Animation System
- **Motion Playback** - Wave, Wink, Idle animations
- **Smooth Transitions** - Natural animation blending
- **Physics Simulation** - Realistic hair and clothing movement

### ⌨️ Keyboard Controls
- **F1-F11** - Facial expressions (VTube Studio compatible)
- **1-8** - Quick accessory/motion shortcuts
- **Ctrl+0-9** - VTube Studio style controls
- **Space** - Random expression
- **R** - Reset all expressions
- **H** - Toggle control panel

### 🖱️ Mouse Interaction
- **Head Tracking** - Model follows cursor movement
- **Click Interaction** - Click model for random expression
- **Responsive** - Adapts to window size

### 🎮 Accessories & Customization
- Multiple hairstyles (Ponytail, Loose Hair)
- Accessories (Crown, Wings, Cat Ears, Tongue)
- Streaming setup (Full streaming accessories)
- Mix and match for unique combinations

---

## 🚀 Quick Start

### 📦 Step 1: Download Model Assets

**Important:** Due to GitHub file size limits, the Live2D model files are not included in this repository.

**Download the IceGirl model (free):**
- 🔗 [Download from BOOTH](https://tianyelulu.booth.pm/items/5975192) - `IceGirl_Live2d.rar` (17.9 MB)
- 📝 **License:** Free for commercial use (VTuber streams, videos, SNS)
- 👤 **Credit:** Live2D by [@TianYeLulu](https://tianyelulu.booth.pm/)

**Installation:**
1. Download `IceGirl_Live2d.rar` from the link above
2. Extract to the `models/` directory
3. Ensure final structure: `models/IceGirl_Live2d/IceGIrl Live2D/`

### 🖥️ Step 2: Start Local Server

```bash
# Navigate to project directory
cd live2d-interactive-viewer

# Start HTTP server (Python 3)
python3 -m http.server 8000

# OR with Python 2
python -m SimpleHTTPServer 8000

# OR with Node.js
npx http-server -p 8000
```

### 🌐 Step 3: Open in Browser

```
http://localhost:8000/index.html
```

### 🎮 Step 4: Start Interacting!

- Press **F3** for blush 😊
- Press **6** for wave animation 👋
- Press **Space** for random expressions 🎲
- Press **H** to hide/show controls

---

## 📁 Project Structure

```
live2d-interactive-viewer/
├── index.html                 # Main viewer application
├── README.md                  # This file
├── models/                    # Live2D models directory
│   ├── IceGirl_Live2d/       # Main character model
│   │   └── IceGIrl Live2D/
│   │       ├── IceGirl.model3.json    # Model configuration
│   │       ├── IceGirl.moc3           # Compiled model data
│   │       ├── IceGirl.physics3.json  # Physics simulation
│   │       ├── *.exp3.json            # Expression files (20+)
│   │       ├── *.motion3.json         # Motion files
│   │       └── IceGirl.8192/          # Texture files
│   └── pome model/           # Alternative model
└── ...
```

---

## 🎮 Controls Reference

### Expressions (F1-F11)

| Key | Expression  | Description |
| --- | ----------- | ----------- |
| F1  | Smirk Left  | ←歪嘴       |
| F2  | Smirk Right | 歪嘴→       |
| F3  | Blush       | 脸红        |
| F4  | Surprised   | 惊讶        |
| F5  | Black Face  | 脸黑        |
| F6  | Question    | 疑惑        |
| F7  | Angry       | 生气        |
| F8  | Love Eyes   | 爱心眼      |
| F9  | Star Eyes   | 星星眼      |
| F10 | Money Eyes  | 金钱眼      |
| F11 | Blank Stare | 白眼        |

### Accessories & Motions (1-8)

| Key | Action     | Description     |
| --- | ---------- | --------------- |
| 1   | Ponytail   | 马尾 hairstyle  |
| 2   | Crown      | 王冠 accessory  |
| 3   | Ice Wings  | 翅膀 accessory  |
| 4   | Tongue Out | 舌头 expression |
| 5   | Cat Ears   | 猫耳 accessory  |
| 6   | Wave       | 挥手 animation  |
| 7   | Wink       | 媚眼 animation  |
| 8   | Tears      | 流泪 expression |

### VTube Studio Mode (Ctrl+Number)

| Key    | Action      | Description           |
| ------ | ----------- | --------------------- |
| Ctrl+1 | Loose Hair  | 披发 hairstyle        |
| Ctrl+2 | Crown       | 王冠 accessory        |
| Ctrl+3 | Wings       | 翅膀 accessory        |
| Ctrl+4 | Tongue      | 舌头 expression       |
| Ctrl+5 | Cat Ears    | 猫耳 accessory        |
| Ctrl+6 | Wave        | Animation             |
| Ctrl+7 | Wink        | Animation             |
| Ctrl+8 | Tears       | Expression            |
| Ctrl+9 | Embarrassed | 手柄 expression       |
| Ctrl+0 | Stream Set  | 直播套装 (full setup) |

### System Controls

| Key   | Action    | Description              |
| ----- | --------- | ------------------------ |
| Space | Random    | Random expression toggle |
| R     | Reset     | Clear all expressions    |
| H     | Toggle UI | Show/hide control panel  |

---

## 🎨 Expression Combinations

Create unique character looks by stacking expressions:

```javascript
// Cute Shy Girl
F3 (Blush) + 5 (Cat Ears) + 4 (Tongue)

// Royal Princess
F8 (Love Eyes) + 2 (Crown) + 3 (Wings)

// Playful Angry
F7 (Angry) + 5 (Cat Ears) + 4 (Tongue)

// Excited Streamer
F9 (Star Eyes) + Ctrl+0 (Stream Set)

// Surprised Reaction
F4 (Surprised) + F6 (Question)
```

---

## 🔧 Technical Details

### Technologies Used

- **Live2D Cubism Core** - Live2D runtime
- **PIXI.js 6.5.2** - 2D WebGL renderer
- **pixi-live2d-display** - Live2D PIXI plugin
- **Pure HTML/CSS/JavaScript** - No build tools required

### Browser Compatibility

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ⚠️ Requires WebGL support

### Performance

- **Model Resolution:** 8192x8192 textures (high quality)
- **Target FPS:** 60fps
- **Physics:** Full hair and clothing simulation
- **Recommended:** Modern GPU for smooth experience

---

## 📚 Model Information

### IceGirl Model

- **Name:** 冰雪少女模型 (Ice Girl Model)
- **Version:** Cubism 3
- **Textures:** 4x 8192px high-resolution textures
- **Expressions:** 20 unique expressions
- **Motions:** 3 full-body animations
- **Physics:** Advanced hair and clothing simulation
- **Creator:** [Original creator information]

### Included Models

1. **IceGirl** - Main featured model (高品質)
2. **Chapome** - Alternative character model

---

## 🎯 Use Cases

### For Streamers
- VTuber avatar display
- Interactive character overlays
- Chat-triggered expressions
- Scene transitions

### For Developers
- Learning Live2D integration
- Web-based character viewers
- Interactive story applications
- Educational demonstrations

### For VTubers
- Practice expressions
- Test new models
- Quick model preview
- Streaming setup testing

---

## 🔄 Toggle System

All expressions support **toggling** just like VTube Studio:

1. **Press once** → Expression activates (button turns cyan)
2. **Press again** → Expression deactivates (button returns to purple)
3. **Stack multiple** → Create unique combinations
4. **Press R** → Reset all at once

### Visual Feedback

- 🟣 **Purple Button** = Inactive
- 🔵 **Cyan Button** = Active
- ℹ️ **Info Box** = Shows all active expressions

---

## 🛠️ Customization

### Add Your Own Model

1. Place model files in `models/YourModel/` directory
2. Update `index.html` line ~216:
   ```javascript
   const modelPath = './models/YourModel/';
   model = await PIXI.live2d.Live2DModel.from(
     modelPath + 'YourModel.model3.json'
   );
   ```

### Add Custom Expressions

1. Create `.exp3.json` file in model directory
2. Add button in HTML:
   ```html
   <button onclick="setExpression('YourExpression')">
     😊 Your Expression
   </button>
   ```
3. Add keyboard shortcut in `setupKeyboardShortcuts()`

### Modify Background

In `index.html` CSS (line ~31):
```css
canvas {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  /* OR */
  background: url('your-image.jpg');
}
```

---

## 🐛 Troubleshooting

### Model Not Showing

1. **Check console** (F12) for error messages
2. **Verify model files** - All required files present?
3. **Check file paths** - Case-sensitive on some systems
4. **CORS issues** - Must use local server, not file://

### Expressions Not Working

1. **Check expression files** - .exp3.json files in correct location?
2. **Console errors** - F12 to see parameter errors
3. **File names** - Must match exactly (case-sensitive)

### Motions Not Playing

1. **Check model3.json** - Motions section configured?
2. **Motion files exist** - .motion3.json files present?
3. **Console logs** - Check for motion loading errors

### Performance Issues

1. **Lower texture quality** - Use smaller resolution textures
2. **Disable physics** - Remove physics reference from model3.json
3. **Reduce window size** - Smaller canvas = better performance
4. **Close other tabs** - Free up GPU resources

---

## 📖 Documentation

### Key Files

- **index.html** - Complete application (self-contained)
- **IceGirl.model3.json** - Model configuration
- **IceGirl.vtube.json** - VTube Studio settings (reference)
- **README.md** - This documentation

### Learning Resources

- [Live2D Official](https://www.live2d.com/)
- [pixi-live2d-display](https://github.com/guansss/pixi-live2d-display)
- [PIXI.js Documentation](https://pixijs.io/)
- [Live2D Cubism SDK](https://docs.live2d.com/)

---

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Share your customizations

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

**Note:** Live2D models may have separate licenses. Please respect the original creators' rights.

---

## 🙏 Credits

- **Live2D Cubism** - Live2D Inc.
- **PIXI.js** - PixiJS Team
- **pixi-live2d-display** - guansss
- **IceGirl Model** - [Original Creator]

---

## 🌟 Features Showcase

### Expression Toggle System
```
Press F3 → Blush ON  ✨ (button turns cyan)
Press F8 → Love Eyes ON (both expressions active!)
Press F3 → Blush OFF ⭕ (only love eyes remain)
Press R → All OFF 🔄
```

### Keyboard Shortcuts
```
F-Keys (F1-F11) → Fast expression switching
Number Keys (1-8) → Quick accessories/motions
Ctrl+Numbers → VTube Studio compatibility
Space → Random fun!
```

### Mouse Interaction
```
Move Mouse → Character looks around
Click Model → Random expression
Drag anywhere → Character tracks movement
```

---

## 🎉 Getting Started in 60 Seconds

```bash
# 1. Clone/Download project
cd live2d-interactive-viewer

# 2. Start server
python3 -m http.server 8000

# 3. Open browser
# → http://localhost:8000

# 4. Have fun!
# Press F3 (blush), 6 (wave), Space (random)
```

---

## 💡 Pro Tips

1. **Streaming Setup:** Press `Ctrl+0` for instant streaming accessories
2. **Quick Reset:** Press `R` to clear all expressions between scenes
3. **Hide UI:** Press `H` for clean recording/screenshots
4. **Stack Expressions:** Combine 2-3 for unique character moods
5. **Console Debug:** Open F12 to see all active expressions

---

## 📞 Support

Having issues? Check:
1. Browser console (F12) for errors
2. Model files are correctly placed
3. Using a local server (not file://)
4. WebGL is supported in your browser

---

**Built with ❤️ for the Live2D and VTuber community**

🎭 Happy Character Animating! ✨


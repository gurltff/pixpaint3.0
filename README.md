# 🎨 Skribbl Ultimate

A production-grade, feature-packed drawing & guessing game — vanilla HTML/CSS/JS, zero dependencies, zero build tools.

## ✨ Everything That's In Here

### 🎮 Game
- **3 game modes**: Classic (3 rounds · 60s), Blitz (5 rounds · 30s), Marathon (10 rounds · 90s)
- **Smart word selection**: 10-second modal with auto-pick fallback
- **Progressive hints**: A letter revealed at 50% time remaining
- **Close-guess detection**: Levenshtein distance — "so close!" feedback
- **First-guess speed bonus** (+100 pts)
- **Time-weighted scoring**: faster guesses = more points
- **Drawer bonus**: +50 pts each time someone guesses your drawing
- **Round-end overlay**: reveals the word + current scores between rounds
- **Animated podium**: gold/silver/bronze platforms on game over

### 🖌️ Drawing Tools
| Tool | Description |
|------|-------------|
| ✏️ Pen | Smooth freehand line |
| 🖌️ Brush | Thick soft strokes |
| 🔏 Pencil | Semi-transparent freehand |
| 🫧 Spray | Spray-paint effect |
| 🪣 Fill | Flood fill (paint bucket) |
| 🧹 Eraser | White eraser |
| ▭ Rect | Filled/outlined rectangle |
| ◯ Circle | Filled/outlined ellipse |
| △ Triangle | Filled/outlined triangle |
| ╱ Line | Straight line |

- **20-colour palette** + custom colour picker
- **5 brush sizes** (dot picker)
- **Filled / outline toggle** for shapes
- **Undo** (button + Ctrl/Cmd+Z)
- **Clear canvas**
- Touch & mobile support

### 🎨 Themes & Customisation
- **7 preset themes** with emoji icons: 🔥 Ember, 🌊 Ocean, 🌿 Forest, ⚡ Cyber, 🍭 Candy, 🌙 Midnight, 🌋 Lava
- **Custom theme builder**: 9 colour pickers with live preview, hex input + colour swatch

### ✨ Polish
- **Web Audio API sound effects**: correct guess, wrong guess, close guess, round start, timer ticks, game over, word pick, button clicks
- **Confetti explosions** on correct guesses & game over
- **Animated background particles** (floating drawing emojis)
- **Circular countdown timer** with SVG stroke animation
- **Toast notifications** (correct, info, warning, success)
- **Score gain animation** (+pts floats up)
- **Fredoka One** display font + **Nunito** body font
- Smooth CSS animations throughout

## 🗂️ File Structure

```
skribbl-ultimate/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── words.js       ← Word list, categories, hint builder, close-guess checker
    ├── themes.js      ← 7 presets + custom builder
    ├── sfx.js         ← Web Audio sound effects
    ├── particles.js   ← Floating background particles
    ├── confetti.js    ← Confetti burst system
    ├── canvas.js      ← Drawing engine (all tools)
    ├── game.js        ← Round logic, scoring, overlays, chat
    └── main.js        ← Global state, home/lobby, boot
```

## 🚀 Deployment

### Local
```bash
open index.html        # macOS
# or
python -m http.server  # then visit localhost:8000
```

### GitHub Pages (free)
1. Push to GitHub
2. Settings → Pages → Source: `main` branch, `/ (root)`
3. Live at `https://YOUR-NAME.github.io/skribbl-ultimate/`

## 🔌 Adding Real Multiplayer

The game currently runs as a local demo. To sync across devices:

1. Sign up at [supabase.com](https://supabase.com)
2. Add to `index.html`:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
   ```
3. Create a channel:
   ```js
   const channel = supabase.channel('room:' + G.room);
   channel.on('broadcast', { event: 'game' }, ({ payload }) => handleEvent(payload));
   channel.subscribe();
   ```
4. Replace `G.strokes.push(...)` calls with `channel.send({ type:'broadcast', event:'game', payload: ... })`

## 📄 License

MIT — free to use, modify, and share.

# Quick Start Tutorial

Get MythLoco working in your project in just 5 minutes! This tutorial will walk you through creating your first localized game text.

## What You'll Build

By the end of this tutorial, you'll have:
- A simple localization file with English and Spanish text
- A working MythLoco setup in GameMaker
- A basic language-switching system

## Step 1: Create Your Localization File

### Using the Web Tool (3 minutes)

1. Visit **[mythloco.co.uk](https://mythloco.co.uk)**
2. Click **"Create New Project"**
3. Add languages: **English (en)** and **Spanish (es)**
4. Add these translation keys:

| Key | English | Spanish |
|-----|---------|---------|
| `game.title` | "My First Game" | "Mi Primer Juego" |
| `ui.start` | "Start Game" | "Iniciar Juego" |
| `ui.quit` | "Quit" | "Salir" |
| `welcome.message` | "Welcome, player!" | "¡Bienvenido, jugador!" |


***

The format of Mythloco keys is: category.sub-category.keys

The MythLoco editor makes it easy to create categories and sub-categories.

***

5. Click **"Save Project"** (not Export Zip!)
6. Download the `.mythloco` file

## Step 2: Add to GameMaker

1. Open your GameMaker project
2. Navigate to your **Included Files** (datafile in your project directory).
3. Drag in your downloaded `.mythloco` file
4. Rename it to `game_text.mythloco` for clarity

## Step 3: Add MythLoco Script

If you haven't already, follow the **[Installation Guide](Installation-Guide)** to add the MythLoco script to your project.

## Step 4: Initialize MythLoco

Create a **Game Controller** object (or use an existing persistent object):

```gml
// In the Create event
if (initMythLoco("game_text.mythloco")) {
    show_debug_message("Localization ready!");
} else {
    show_debug_message("Localization failed!");
}
```

## Step 5: Display Localized Text

In your main menu or game screen:

```gml
// In the Draw event
var title_text = locoGet("game.title");
var start_text = locoGet("ui.start");
var quit_text = locoGet("ui.quit");

// Draw the text
draw_text(room_width/2, 100, title_text);
draw_text(room_width/2, 200, start_text);
draw_text(room_width/2, 250, quit_text);
```

## Step 6: Add Language Switching

```gml
// In the Step event (or Key Press event)
if (keyboard_check_pressed(vk_space)) {
    // Toggle between English and Spanish
    if (locoGetCurrentLanguage() == "en") {
        locoSetLanguage("es");
        show_debug_message("Language changed to Spanish");
    } else {
        locoSetLanguage("en");
        show_debug_message("Language changed to English");
    }
}
```

## Step 7: Test Your Setup

1. **Run your game**
2. You should see "My First Game" displayed
3. **Press Space** to switch languages
4. The text should change to "Mi Primer Juego"
5. **Press Space again** to switch back

## Complete Example Code

Here's a complete example for your Game Controller object:

### Create Event
```gml
// Initialize localization
if (initMythLoco("game_text.mythloco")) {
    show_debug_message("Localisation ready!");
} else {
    show_debug_message("Localisation failed!");
}
update_text_cache(); // Cache text for performance
```

### Step Event
```gml
// Language switching
if (keyboard_check_pressed(vk_space) && locoIsInitialized()) {
    if (locoGetCurrentLanguage() == "en") {
        locoSetLanguage("es");
    } else {
        locoSetLanguage("en");
    }
    update_text_cache(); // Update cached text
}
```

### Draw Event
```gml
if (locoIsInitialized()) {
    // Draw cached text
    draw_text(room_width/2, 100, cached_title);
    draw_text(room_width/2, 200, cached_start);
    draw_text(room_width/2, 250, cached_quit);
    
    // Instructions
    draw_text(room_width/2, 350, "Press SPACE to change language");
    draw_text(room_width/2, 380, "Current: " + locoGetCurrentLanguage());
}
```

### User Defined Function: update_text_cache
```gml
function update_text_cache() {
    cached_title = locoGet("game.title");
    cached_start = locoGet("ui.start");
    cached_quit = locoGet("ui.quit");
}
```

## 🎉 Congratulations!

You now have a working localization system! Your game can:
- ✅ Load localized text from files
- ✅ Display text in multiple languages
- ✅ Switch languages dynamically
- ✅ Handle missing translations gracefully

## Next Steps

Now that you have the basics working:

1. **[Learn more functions](API-Reference)** - Explore the complete API
2. **[Add more languages](Using-the-Web-Tool)** - Expand your translation coverage
3. **[Implement best practices](Best-Practices)** - Optimize your setup
4. **[Handle errors properly](Error-Handling)** - Make your system robust

## Troubleshooting

### Text shows as "UNDEFINED"
- Check that your keys match exactly (case-sensitive)
- Verify your `.mythloco` file is in Included Files
- Enable debug logging: `global.debugMythLoco = true;`

### Language switching doesn't work
- Make sure `locoSetLanguage()` returns `true`
- Check that both languages exist in your file
- Update your text cache after switching languages

### "File not found" error
- Verify the file path in `initMythLoco()` matches your file name
- Check that the file is in Included Files, not just the project folder

---

**Stuck?** Check the [Common Issues](Common-Issues) page or ask for help in our [GitHub discussions](https://github.com/Mytholite/MythLocoGameMakerSDK/discussions).

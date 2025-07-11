# Installation Guide

Getting MythLoco up and running in your GameMaker Studio project is quick and easy. You only need one file: `MythLoco.gml`.

## Method 1: Clone Repository and Import Script (Recommended)

### Step 1: Clone the Repository
```bash
git clone https://github.com/Mytholite/MythLocoGameMakerSDK.git
```

### Step 2: Add Script to GameMaker Studio
1. Open your GameMaker Studio project
2. In the Asset Browser, right-click
3. Select **Add Existing**
4. Navigate to the cloned repository
5. Select `scripts/MythLoco/MythLoco.gml`
6. Click **Open**

GameMaker will automatically import the script and make it available in your project.

## Method 2: Copy and Paste

### Step 1: Get the Script Contents
1. Visit the [MythLoco.gml file](https://github.com/Mytholite/MythLocoGameMakerSDK/blob/main/scripts/MythLoco/MythLoco.gml) on GitHub
2. Click **Raw** to view the plain text
3. Copy all the contents (Ctrl+A, Ctrl+C)

### Step 2: Create Script in GameMaker Studio
1. In the Asset Browser, right-click on **Scripts**
2. Select **Create** → **Script**
3. Name it `MythLoco`
4. Delete any default content
5. Paste the copied code (Ctrl+V)
6. Save the script (Ctrl+S)

## Step 3: Initialize MythLoco

Once you have the script in your project, you need to initialize the system:

### Basic Initialization
```gml
// In your game controller's Create event
initMythLoco("localization/game_text.mythloco");
```

### Safe Initialization (Recommended)
```gml
// In your game controller's Create event
if (initMythLoco("localization/game_text.mythloco")) {
    show_debug_message("Localization system ready!");
    localization_ready = true;
} else {
    show_debug_message("Failed to initialize localization!");
    localization_ready = false;
    // Handle error appropriately
}
```

## Step 4: Add Your Localization File

Don't forget to add your `.mythloco` file to your project:

1. In GameMaker Studio, go to **Included Files** in the Asset Browser
2. Right-click and select **Add Existing Files**
3. Select your `.mythloco` file
4. The file will be copied to your project and accessible at runtime

## Verification

To verify everything is working correctly:

```gml
// Test in a Create event or Step event
if (locoIsInitialized()) {
    show_debug_message("MythLoco is working!");
    var test_text = locoGet("test_key");
    show_debug_message("Test text: " + test_text);
} else {
    show_debug_message("MythLoco failed to initialize");
}
```

## Requirements

- **GameMaker Studio 2022.1+** (may work with earlier versions)
- **Valid .mythloco file** (create one at [mythloco.co.uk](https://mythloco.co.uk))

## Next Steps

Now that MythLoco is installed:

1. **[Create your localization file](Using-the-Web-Tool)** using the web tool
2. **[Learn basic usage](Basic-Usage-Examples)** with simple examples
3. **[Configure options](Configuration-Options)** for your specific needs

## Troubleshooting

### "Function not found" errors
- Make sure the script is properly imported and named `MythLoco`
- Check that there are no syntax errors in the script

### "File not found" errors
- Verify your `.mythloco` file is in **Included Files**
- Check the file path in your `initMythLoco()` call
- Ensure the file path uses forward slashes: `"folder/file.mythloco"`

### Initialization fails
- Enable debug logging: `global.debugMythLoco = true;`
- Check the console for detailed error messages
- Verify your `.mythloco` file has valid JSON syntax

---

**Need help?** Check the [Common Issues](Common-Issues) page or open an issue on our [GitHub repository](https://github.com/Mytholite/MythLocoGameMakerSDK/issues).

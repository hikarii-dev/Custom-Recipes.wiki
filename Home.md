<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the CustomRecipes Wiki</h1>
<p>Create your own custom Crafting, Furnace, Anvil, and other recipes with tons of configuration option</p>


<hr>
<h2>Examples</h2>
<h3>Spawn Egg Recipe</h3>
<pre><code class="language-yaml">BeeSpawnEgg:
  gui-name: "&lt;yellow&gt;Bee Spawn Egg"
  gui-description:
    - "&lt;gray&gt;Craft using honey bottles"
  recipe:
    - HONEY_BOTTLE HONEY_BOTTLE HONEY_BOTTLE
    - HONEY_BOTTLE CLOCK HONEY_BOTTLE
    - HONEY_BOTTLE HONEY_BOTTLE HONEY_BOTTLE
  material: BEE_SPAWN_EGG
  hidden: false
  amount: 1
</code></pre>
<h3>Bulk Crafting</h3>
<pre><code class="language-yaml">EnderPearlStack:
  gui-name: "&lt;dark_purple&gt;Ender Pearl Stack"
  recipe:
    - ENDER_EYE ENDER_EYE ENDER_EYE
    - ENDER_EYE ENDER_PEARL ENDER_EYE
    - ENDER_EYE ENDER_EYE ENDER_EYE
  material: ENDER_PEARL
  hidden: false
  amount: 16
</code></pre>

---

## Installation

### Requirements

The most important step is correctly installing the plugin with compatible versions!

| Minecraft Version | Java Version | CustomRecipes |
|-------------------|--------------|---------------|
| 1.21.x | Java 21+ | Latest |

### Setup

1. Download the latest `CustomRecipes-1.0.0.jar` from [[Releases](https://github.com/hikarii-dev/Custom-Recipes/releases)]
2. Place the jar file in your server's `plugins` folder
3. Start your server to generate default configuration
4. Done! Use `/cr gui` to get started

---

## Quick Start

### Commands

| Command | Description |
|---------|-------------|
| `/cr gui` | Open recipe browser GUI |
| `/cr reload` | Reload configuration |
| `/cr list` | List all recipes |
| `/cr enable <recipe>` | Enable a recipe |
| `/cr disable <recipe>` | Disable a recipe |

### Creating Your First Recipe

**Option 1: GUI (Coming Soon)**
- Use `/cr gui` -> Click "Create Recipe" button
- Build your recipe visually

**Option 2: Config File**
1. Open `plugins/CustomRecipes/config.yml`
2. Add your recipe key to `enabled-recipes`:
   ```yaml
   enabled-recipes:
     - MyRecipe
   ```
3. Define the recipe at the bottom:
   ```yaml
   MyRecipe:
     gui-name: "<gold>My Custom Item"
     gui-description:
       - "<gray>A special item!"
     recipe:
       - DIAMOND DIAMOND DIAMOND
       - DIAMOND NETHER_STAR DIAMOND
       - DIAMOND DIAMOND DIAMOND
     material: ENCHANTED_GOLDEN_APPLE
     amount: 1
   ```
4. Reload: `/cr reload`

---

## Configuration

### Basic Options

```yaml
# Enable debug logging
debug: false

# Use custom names on crafted items
use-crafted-custom-names: true

# Keep spawn egg custom names when spawning mobs
spawn-egg-keep-custom-name: false
```

### Recipe Format

```yaml
RecipeName:
  gui-name: "Name in GUI"           # Shown in recipe browser
  gui-description:                  # Shown in recipe browser
    - "Description line 1"
  crafted-name: "Name on item"      # Optional: name on crafted item
  crafted-description:              # Optional: lore on crafted item
    - "Lore line 1"
  recipe:                           # 3x3 grid
    - ITEM ITEM ITEM                # Top row
    - ITEM ITEM ITEM                # Middle row
    - ITEM ITEM ITEM                # Bottom row
  material: RESULT_MATERIAL         # Result item
  amount: 1                         # Amount (1-64)
```

### Color Codes

Supports **MiniMessage** format:
- `<red>`, `<green>`, `<blue>` - Named colors
- `<#FF0000>` - Hex colors
- `<gradient:#FF0000:#00FF00>Text</gradient>` - Gradients
- `<rainbow>Text</rainbow>` - Rainbow
- `<bold>`, `<italic>`, `<underline>` - Formatting

[[Full MiniMessage Documentation](https://docs.advntr.dev/minimessage/format.html)]

---

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `customrecipes.*` | All permissions | op |
| `customrecipes.use` | Basic commands | true |
| `customrecipes.gui` | Open GUI | true |
| `customrecipes.reload` | Reload config | op |
| `customrecipes.manage` | Enable/disable/delete recipes | op |

---

## Examples

### Spawn Egg Recipe
```yaml
BeeSpawnEgg:
  gui-name: "<yellow>Bee Spawn Egg"
  gui-description:
    - "<gray>Craft using honey bottles"
  recipe:
    - HONEY_BOTTLE HONEY_BOTTLE HONEY_BOTTLE
    - HONEY_BOTTLE CLOCK HONEY_BOTTLE
    - HONEY_BOTTLE HONEY_BOTTLE HONEY_BOTTLE
  material: BEE_SPAWN_EGG
  amount: 1
```

### Bulk Crafting
```yaml
EnderPearlStack:
  gui-name: "<dark_purple>Ender Pearl Stack"
  recipe:
    - ENDER_EYE ENDER_EYE ENDER_EYE
    - ENDER_EYE ENDER_PEARL ENDER_EYE
    - ENDER_EYE ENDER_EYE ENDER_EYE
  material: ENDER_PEARL
  amount: 16
```

---

## Support

Need help? Join our [[Discord](https://discord.gg/ChTjgTqw3T)]!

![Discord](https://img.shields.io/discord/1381214323220938924?color=5865F2&label=Discord&logo=discord&logoColor=white)

---

## Roadmap
Planned Features
- [ ] Shapeless Recipes - Support for recipes without specific patterns
- [ ] Furnace Recipes - Custom smelting recipes
- [ ] Brewing Recipes - Custom potion recipes
- [ ] Smithing Recipes - Custom smithing table recipes
- [ ] Recipe Editor GUI - In-game recipe creation interface
- [ ] Recipe Export/Import - Share recipes between servers
- [ ] MySQL Support - Store recipes in database
- [ ] Per-Player Recipes - Unlock recipes per player
- [ ] Recipe Groups - Organize recipes into categories
- [ ] Recipe Dependencies - Require other recipes first

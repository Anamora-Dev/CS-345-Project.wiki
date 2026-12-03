# Food Truck Recipe System

## How It Works

There are three main assets to understand:

| Asset | Purpose |
|---|---|
| **IngredientData** | Defines an ingredient and what it transforms into. |
| **Recipe** | Defines the ingredients needed and the order they go in. |
| **MenuEntry** | Defines the finished food item customers can order. |

**The basic flow:**

`Ingredients → Recipe → Finished Dish → MenuEntry → Customer Order`

## Important Scripts

- **Ingredient:** Handles dragging, dropping, and transforming ingredients.
- **Spawner:** Creates ingredients when clicked.
- **Vessel:** Handles cooking in pots and pans.
- **Dish:** Handles assembling food on plates and bowls.
- **RecipeTracker:** Checks ingredients and their order.
- **StepVisualizer:** Controls how food looks as ingredients are added.
- **MenuDatabase:** Stores all menu items and starting unlocks.
- **RecipeBook:** Tracks unlocked menu items.
- **Customers / TicketRail:** Handles orders and serving.

---

## Adding New Food

### 1. Create Ingredients (if needed)

Create an IngredientData asset:

`Right-click → Create → Food → Ingredient`

Then create an ingredient prefab with:
- SpriteRenderer
- Collider2D
- Draggable
- Ingredient (assign its IngredientData)

Add it to a Spawner if players need to grab it from the environment.

### 2. Create the Recipe

`Right-click → Create → Food → Recipe`

Add the required ingredients to the Steps array **in the order they should be added**.

For each step, choose a Visual Action:

| Visual Action | What it does |
|---|---|
| `AddLayer` | Adds a visual on top of existing food. |
| `ReplaceWholePlate` | Clears previous visuals and adds a new one. |
| `ReplacePreviousLayer` | Replaces an earlier step's visual. |

Assign a Plate Sprite or Plate Visual for each step.

### 3. Assign the Recipe

- **Cooking Recipe:** Add it to the Vessel's `Recipes` array.
- **Assembly Recipe:** Add it to the Plate/Bowl's `Known Recipes` array.

### 4. Create a MenuEntry

`Right-click → Create → Food → Menu Entry`

Assign:
- **Recipe:** The finished plate/bowl assembly Recipe.
- **Display Name:** Food name.
- **List Icon / Ticket Icon:** Food images.
- **Ticket Specs:** Extra ticket text.
- **Guide Lines:** Recipe guide information.
- **Expected Prep Time:** Expected preparation time.
- **Menu Price:** Food price.

### 5. Add It to the MenuDatabase

Open the MenuDatabase asset.

- **All Entries:** Add every menu item here.
- **Start Unlocked:** Add items available at the beginning.
- **Locations:** Optionally adjust how likely customers are to order each item. Higher weight = more likely.

**That's it!** Customers can now order the item if it's unlocked.

---

## Cooking vs. Assembly

A food item can have two separate Recipes:

**Cooking Recipe**
- Assigned to a Vessel (pot, pan, etc.).
- Produces a cooked ingredient.
- Uses `Cooked Output` and `Output Mode`.

**Assembly Recipe**
- Assigned to a Plate or Bowl.
- Uses ingredients to build the finished dish.
- Assigned to the MenuEntry.

### Output Modes

| Mode | Result |
|---|---|
| `SpawnOnce` | Produces one cooked ingredient, then resets the vessel. |
| `BecomeSpawner` | Turns the vessel into a spawner (ex: soup pot). |

For `BecomeSpawner`, assign a Cooked Output and set the number of Servings. Use `0` for unlimited servings.

---

## Important Things Not to Forget

- Ingredients must be added in the correct order.
- The Recipe must be assigned to the correct Vessel or Dish.
- New assembly Recipes must be added to the Plate/Bowl's `Known Recipes`.
- Every MenuEntry must be added to `MenuDatabase → All Entries`.
- Add items to `Start Unlocked` if customers should order them immediately.
- **The MenuEntry's Recipe must be the exact same Recipe assigned to the Plate/Bowl.** Otherwise, serving the dish will not match the customer's order.

## Quick Checklist

- [ ] Create ingredients and prefabs.
- [ ] Create cooking Recipe (if needed).
- [ ] Assign cooking Recipe to Vessel.
- [ ] Create assembly Recipe.
- [ ] Assign assembly Recipe to Plate/Bowl.
- [ ] Create MenuEntry and assign assembly Recipe.
- [ ] Add MenuEntry to MenuDatabase.
- [ ] Test making and serving the food.
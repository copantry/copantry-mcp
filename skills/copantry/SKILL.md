---
name: copantry
description: >-
  Work with the user's CoPantry household through the CoPantry MCP server: recipes
  (search, details, save from a link, PDF or text), the pantry and what expires soon,
  the shared meal plan, staples and shopping lists. Use whenever "CoPantry", the
  user's pantry, recipes, meal plan or shopping list in CoPantry come up.
---

# CoPantry

CoPantry keeps a household's recipes, pantry, meal calendar and shopping lists in one
place. The `copantry` MCP server acts as the signed-in CoPantry user, inside their
household; every change appears in the CoPantry apps on web, Android and iOS.

## Before you act

1. **Read before you write.** Use `get_household_context`, `list_pantry`, `search_recipes`,
   `get_recipe_details`, `get_meal_plan` and `get_shopping_lists` to find ids. Never guess
   an id.
2. **Confirm destructive actions** (`delete_*`, `confirm_meal`, which deducts the pantry,
   `discard_meal`, visibility changes) with the user first.
3. **Recipes keep their language.** Never translate a recipe's content unless the user
   asks; `save_recipe_translation` stores a translation beside the original.
4. **Expiry dates are estimates.** `estimate_pantry_expiry` returns guidance: relay it,
   follow the date on the package, and never present a date as a food-safety guarantee.
5. **No health, allergy or food-safety advice** from CoPantry data; refer the user to a
   qualified source.

## Common flows

- *What can I cook tonight?* `find_cookable_recipes` (what the pantry covers, food that
  runs out soon first) → `get_recipe_details` for the one the user picks.
- *Save this recipe:* `import_recipe_from_url` → `get_import_status` until done.
- *Plan the week and shop:* `get_household_context` → `plan_meals` for the week →
  `generate_shopping_list` with a list to save into.
- *Shop for one recipe:* `get_missing_ingredients` → `add_shopping_list_items`.
- *We cooked it:* `get_meal_plan` → `confirm_meal` (after the user confirms).

Documentation and the full tool list: https://www.copantry.com/mcp

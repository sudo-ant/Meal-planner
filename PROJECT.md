# Project Reference

This document describes the application's current product state and existing decisions. It is a reference for future work, not an immutable specification; explicit future requirements may intentionally change the behaviour documented here.

## Purpose

Maia's Recipe & Meal Planner supports choosing the recipes Maia intends to cook during a week, consolidating their ingredients into a practical shopping list, and keeping the selected cooking instructions easy to reach. It is designed for straightforward personal use rather than multi-user administration.

## Product principles

- Simple personal use
- Mobile-first operation
- Quick to operate
- Offline-capable
- Minimal administrative overhead
- Avoid unnecessary complexity

## Current user journey

1. Add recipes to the current week, choose an approved batch, and optionally plan eligible recipes twice.
2. Add general shopping items in Shop and review them alongside meal-plan ingredients. Mark items as Bought or mark ingredients as At home.
3. Open Recipe details in Plan for the selected batch, choices, ingredients, and instructions.
4. Browse the complete recipe library when required.
5. Optionally record weight locally.
6. Start a New week while keeping persistent At-home and Weight data.

## Current areas

### Plan

Plan is a manual list of recipes to cook during the current week. Recipes can be searched and filtered independently by Recipe group and Food style before being added without weekday assignments. Each recipe appears once, has an explicit approved batch size, and can include required or optional recipe choices. Recipes whose every approved batch yields fewer than six portions can be planned once or twice as separate cooking occasions.

### Shop

Shop aggregates requirements from the selected recipes by canonical ingredient ID. Repeated cooking occasions multiply numeric requirements before aggregation while presence requirements remain single entries. Shop separates required To buy items, persistent At home items, and Optional items. Compatible supermarket pack sizes are recommended after weekly aggregation. Items added by hand appear in To buy under their chosen category and can be edited, deleted or marked Bought.

### Recipes

Recipes is a browse-only reference library containing the complete 61-recipe catalogue. Search uses AND token matching across titles, groups, Food styles, tags, and ingredient names, and combines with independent Recipe group and Food style filters. Recipe details expose the approved batches and instructions. Weekly recipe selection remains in Plan.

### Weight

Weight provides an optional minimal weight check-in. Existing entries and the latest change are stored only in the current browser.

## Batch model

Recipes define one or more explicit `batchOptions`. Each batch has its own approximate yield, ingredients, choices, storage metadata, and optional notes. The application does not automatically scale recipes or infer substitutions from prose.

Weekly repetition is separate from batch sizing. A recipe can be planned twice only when none of its batch options yields six or more portions. The same approved batch and recipe choices apply to both cooking occasions.

## Shopping and At home

Ingredients have canonical identities in `data/ingredients.json`. Weekly requirements are aggregated before compatible supermarket pack recommendations are calculated. Presence items such as spices are not quantity-optimised.

At home is a persistent yes/no marker, not inventory tracking. Marking an ingredient At home removes it from To buy and clears its Bought state. Starting a New week preserves At home but clears Bought state.

Required and optional quantities remain separate. Leftover-only requirements do not create new shopping items.

## Data

- `data/recipes.json` contains 61 recipes, each with one controlled Food style classification, plus explicit batches, ingredients, choices, yields, storage metadata, steps, and notes. The latest additions are Avocado Tuna Salad, Tuna & Egg Salad, Mediterranean Tuna Pasta, Tuna, Avocado & Crispy Rice Salad, Turkey & Vegetable One-Pot Pasta, Turkey Sausage, Green Beans & Potatoes, Turkey & Broccoli Alfredo Pasta, and Italian Turkey & Rice Pot. All eight are trial recipes and automatically support the existing 1× / 2× weekly repeat feature.
- `data/ingredients.json` contains 114 canonical ingredient identities, shopping metadata, aggregation rules, and supermarket packs.

Run `node scripts/validate-data.mjs` to validate both files and all cross-references.

## Local state

The application keeps the following current state in `localStorage`:

- `studentFoodPlanner.currentWeek`: selected recipes, batches, choices, repeat counts, ingredient Bought state, and manually added shopping items with their Bought state. Existing records can include cooking progress from earlier versions.
- `studentFoodPlanner.atHome`: persistent At-home ingredient IDs
- `studentFoodPlanner.hideBought`: persistent hide-bought preference
- `studentFoodPlanner.weightEntries`: existing local Weight history

There is no account, backend, cloud storage, or cross-device synchronisation. Clearing browser or site data can remove saved state. Legacy predefined-plan keys may remain for compatibility but no longer drive the application.

## New week

New week clears the current plan and ingredient Bought state. It removes manually added items marked Bought and keeps the rest. It also preserves At home, Weight history, and the hide-bought preference. Confirmation is requested only when saved data would be cleared.

## Offline behaviour

The service worker caches the application shell, recipes, and ingredient catalogue. Cache names must change whenever cached runtime files or data change so installed copies receive the new application.

## Known review areas

- Practical usefulness of supermarket pack recommendations after real shopping trips
- Whether optional ingredients need additional selection controls
- How often At-home markers become stale in real use
- Whether recipe filters need refinement as the catalogue grows
- Safe rendering if future content becomes externally sourced

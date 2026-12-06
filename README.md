# Grocery Run Planner

A single-page planner for the weekly grocery run: keep one shared list, assign items to stores, plan the route, and use **Shopping mode** in the store.

## Features

- Shopping list with items assigned to stores
- Trip plan in route order, with a Google Maps directions link
- Split the trip across two cars or two days
- **Shopping mode**: a checklist for each store, "Not here" for items the store doesn't have, add items while you're in the aisle, and a wrap-up that removes the items you bought from the list

## Running it

There's no build step. Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages works).

Data is saved in the browser's `localStorage`, so the list and checkmarks stay on the device you use.

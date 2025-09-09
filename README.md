# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

# Taylor's Kitchen Assistant

A React-based kitchen assistant app designed for busy professionals. It helps users discover recipes based on ingredients they have, moods, cooking time, and preferences — powered by TheMealDB API.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Variables](#variables)
- [Functions](#functions)
- [APIs Used](#apis-used)
- [Application Functionality](#application-functionality)
- [Getting Started](#getting-started)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

## Project Overview

This app allows users to input available ingredients and find matching recipes. Users can view recipe lists, select recipes for detailed instructions, ingredients, and photos, making cooking easier and efficient. The clean UI and responsive design simplify kitchen decision-making for busy users.

---

## Variables

| Variable Name     | Type      | Description                              |
|-------------------|-----------|------------------------------------------|
| `ingredients`     | `string`  | Stores comma-separated ingredient input from the user. |
| `recipes`         | `array`   | Holds the list of recipes fetched based on ingredients. |
| `loading`         | `boolean` | Indicates whether API data is being fetched. |
| `error`           | `string`  | Holds error messages to show fetch failures or no results. |
| `selectedRecipe`  | `object` or `null` | Stores detailed information about the selected recipe or null when none selected. |

---

## Functions

### `fetchRecipes`

- **Purpose:** Fetches recipe list from TheMealDB API filtered by user's ingredients.
- **Process:**  
  - Calls API endpoint `/filter.php?i={ingredients}`
  - Updates state with recipe results or sets error if none found.
- **Usage:** Triggered by clicking "Find Recipes" button.

### `fetchRecipeDetails`

- **Purpose:** Fetches detailed information about a specific recipe by ID.
- **Process:**  
  - Calls API endpoint `/lookup.php?i={idMeal}`
  - Updates `selectedRecipe` state with recipe details.
- **Usage:** Triggered by clicking on a recipe card.

### `handleBack`

- **Purpose:** Clears the selected recipe to return to the results list.
- **Usage:** Triggered by clicking the "Back" button in recipe details view.

---

## APIs Used

    API Endpoint - `/filter.php?i={ingredients}`
    Example URL -  `https://www.themealdb.com/api/json/v1/1/filter.php?i=chicken,tomato`
    Description - Filters meals by ingredients  

    API Endpoint - `/lookup.php?i={idMeal}`  
    Example URL -  `https://www.themealdb.com/api/json/v1/1/lookup.php?i=52772
    Description -   Gets detailed recipe info by ID   

---

## Application Functionality

1. **User Input:**  
   User inputs available ingredients separated by commas.

2. **Recipe Search:**  
   On clicking "Find Recipes," app calls `fetchRecipes`, retrieving meal summaries from TheMealDB.

3. **Display Results:**  
   Recipes are displayed as clickable cards showing images and names.

4. **Recipe Details:**  
   On card click, `fetchRecipeDetails` fetches and displays full recipe instructions, ingredients with measures, cuisine, and category.

5. **Navigation:**  
   User can go back to the search results by clicking the "Back" button.

6. **UI and UX:**  
   Modern CSS grid and flexbox layouts are used for clear, responsive design with loading states and error messages for smooth operation.

---

## Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn package manager


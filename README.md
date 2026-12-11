# FlavorFind 🍽️

FlavorFind is a responsive meal search website that allows users to explore
meals and recipes from around the world. It uses TheMealDB API to retrieve
meal information, images, and cooking instructions based on the user's
search input.

## 🌐 Live Demo

[Visit FlavorFind](https://flavorfind-project.netlify.app)

The website is hosted on Netlify.

## Features

- Search for meals by entering a meal name.
- Select the number of meals to display.
- View meal ID, name, title, image, and cooking instructions.
- Display all available meals using the SHOW ALL button.
- Automatically clear previous results when searching for a new meal.
- Display appropriate messages for invalid inputs and unavailable meals.
- Responsive layout for desktop, tablet, and mobile devices.
- User-friendly interface with a header and footer.

## Technologies Used

- **HTML5** – Website structure
- **CSS3** – Custom styling and layout
- **Bootstrap 5** – Responsive design and UI components
- **JavaScript** – API fetching and dynamic content
- **TheMealDB API** – Meal and recipe information
- **Netlify** – Website deployment

## API Reference

This project uses the public TheMealDB API to retrieve meal information.

**API Endpoint:**

```text
https://www.themealdb.com/api/json/v1/1/search.php?s=typedtext
```

The `typedtext` parameter is replaced with the meal name entered by the user.

**Example:**

```text
https://www.themealdb.com/api/json/v1/1/search.php?s=chicken
```

The following API properties are used:

| Property | Description |
|----------|-------------|
| idMeal | Unique meal ID |
| strMeal | Meal name and title |
| strMealThumb | Meal image |
| strInstructions | Cooking instructions |

## Project Structure

```text
FlavorFind/
├── index.html
├── style.css
├── script.js
└── README.md
```

- `index.html` – Contains the website structure.
- `style.css` – Contains custom styling for the website.
- `script.js` – Handles API requests, search results, and user interactions.
- `README.md` – Contains project documentation.

## How It Works

1. The user enters a meal name in the search box.
2. The user specifies the number of meals to display.
3. The Search button calls the `connect()` function.
4. JavaScript retrieves meal information from TheMealDB API.
5. The `display()` function displays the requested number of meals.
6. If more meals are available, the SHOW ALL button appears.
7. Clicking SHOW ALL displays all available meals.
8. Searching for a new meal clears the previous results.

## JavaScript Functions

| Function | Description |
|----------|-------------|
| connect() | Collects user input and fetches data from the API. |
| display() | Displays the requested number of meals. |
| displayAll() | Displays all available meals without another API request. |

## How to Run Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using the Live Server extension or a web browser.
4. Enter a meal name and the desired number of results.
5. Click Search to explore meals.

An internet connection is required to access TheMealDB API and Bootstrap CDN.

## Author

**Shanjana Islam**

Developed as an academic web development project to demonstrate REST API
integration, JavaScript DOM manipulation, and responsive web design.

## Acknowledgment

- [TheMealDB](https://www.themealdb.com/) – Providing meal and recipe data.
- [Bootstrap](https://getbootstrap.com/) – Providing responsive UI components.
- [Netlify](https://www.netlify.com/) – Providing website hosting.

---

© 2026 FlavorFind by Shanjana Islam.

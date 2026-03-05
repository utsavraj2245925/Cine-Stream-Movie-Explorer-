# PROMPTS.md

## Project: (Movie Streaming UI)

This document contains the prompts used with AI tools to design and implement the **Netflix Lite** movie browsing web application.

The goal of this project was to create a **Netflix-style interface** that fetches movie data from the TMDB API and displays it in a modern UI with search functionality.

---

# 1. Initial Project Setup Prompt

Prompt used:

Create a simple movie browsing web application using HTML, CSS, and JavaScript.
Use TMDB API to fetch popular movies and display them in a responsive grid layout.

Requirements:

* Movie posters
* Movie title display
* Responsive layout
* Clean UI design

---

# 2. Netflix Style UI Upgrade Prompt

Prompt used:

Upgrade the UI to a real Netflix-style interface with:

* Dark theme (black and red colors)
* Hero banner section
* Horizontal movie carousel
* Clean movie grid layout
* Hover animation on movie posters
* Smooth transitions

Make the UI look modern and professional similar to Netflix.

---

# 3. Search Feature Prompt

Prompt used:

Add a working search bar to the Netflix Lite project.

Requirements:

* Users should be able to search movies by name
* Fetch results from TMDB search API
* Display matching movies in the grid
* Show "No results found" message if nothing matches

---

# 4. Hover Animation Prompt

Prompt used:

Add hover effects on movie cards similar to Netflix.

When the user hovers on a movie poster:

* Slight zoom effect
* Show movie title
* Smooth transition animation

---

# 5. API Integration Prompt

Prompt used:

Integrate the TMDB API into the JavaScript code.

Requirements:

* Fetch popular movies
* Fetch search results
* Use fetch() API in JavaScript
* Handle API errors
* Display movie posters dynamically

---

# 6. Environment Variable Security Prompt

Prompt used:

Hide the TMDB API key using a `.env` file instead of directly writing it in the code.

Steps:

* Store API key in `.env`
* Use environment variables
* Prevent committing `.env` to GitHub by adding it to `.gitignore`

---

# 7. README Documentation Prompt

Prompt used:

Write a professional README.md file for the Netflix Lite project including:

* Project description
* Features
* Technologies used
* Installation steps
* Deployment instructions
* Screenshots
* API information

---

# Security Note

The TMDB API key is stored in the `.env` file and is not committed to the repository for security reasons.

.env file example:

TMDB_API_KEY=your_api_key_here

---

# Tools Used

* ChatGPT (AI Assistance)
* TMDB API
* HTML
* CSS
* JavaScript
* Vercel (Deployment)

---

# Author

Internship Project Submission
Movie Browser

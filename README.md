# 🎬 CineStream – Movie Explorer

CineStream is a **Netflix-style movie discovery web application** built with **React + Vite** using the **TMDB (The Movie Database) API**.

The application allows users to **discover popular movies, search for movies or TV series, add favorites, and receive AI-based movie recommendations** through a Mood Matcher.

This project demonstrates **performance optimization techniques such as Infinite Scroll, Debouncing, Lazy Loading, and API Optimization**.

---

# 🚀 Live Demo
🔗 Live Link: (Add your deployed Vercel link here)

## 🎥 Movie Discovery

* Fetches **Popular Movies** from TMDB API
* Displays movies in a **Netflix-style responsive grid layout**
* Shows:

  * Movie Poster
  * Title
  * Rating
  * Release Year

---

## 🔎 Smart Search

* Search movies or TV series by name
* Uses **TMDB Multi Search API**
* Includes **Debouncing (500ms delay)** to avoid excessive API calls

---

## ♾ Infinite Scroll

* Automatically loads more movies when the user scrolls to the bottom
* Removes traditional pagination
* Improves user experience and performance

---

## ❤️ Favorites List

* Click the **heart icon** to save movies
* Favorites are stored in **LocalStorage**
* Users can view saved movies in the **My Favorites page**

---

## 🤖 AI Mood Matcher

Users can type prompts like:

> "I am feeling sad but want an action movie"

The app:

1. Sends the prompt to **Google Gemini AI**
2. Gemini returns a **movie title**
3. The app automatically searches TMDB
4. Displays the recommended movie

---

## 🖼 Lazy Loading

All movie posters use:

```
loading="lazy"
```

Images load **only when they appear in the viewport**, improving performance.

---

# 🎨 UI / Design

The application follows a **Netflix-style interface**:

* Dark theme (Black & Red)
* Hero banner for featured movies
* Responsive movie grid
* Hover animations on movie posters
* Clean modern UI

---

# 🛠 Tech Stack

### Frontend

* React
* Vite
* React Router
* Axios

### APIs

* TMDB API (Movie Data)
* Google Gemini API (AI recommendations)

### Performance Techniques

* Custom React Hooks
* Infinite Scroll
* Debouncing
* Lazy Loading
* LocalStorage

---

# 📁 Project Structure

```
src
│
├── components
│   ├── Navbar.jsx
│   ├── MovieCard.jsx
│   ├── SearchBar.jsx
│   ├── MoodMatcher.jsx
│   ├── Hero.jsx
│
├── hooks
│   ├── useDebounce.js
│   ├── useInfiniteScroll.js
│
├── pages
│   ├── Home.jsx
│   ├── Favorites.jsx
│
├── services
│   ├── api.js
│
├── context
│   ├── FavoritesContext.jsx
│
├── App.jsx
├── main.jsx
└── styles.css
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the repository

```
git clone https://github.com/your-username/cine-stream.git
```

---

## 2️⃣ Open project folder

```
cd cine-stream
```

---

## 3️⃣ Install dependencies

```
npm install
```

---

## 4️⃣ Install additional packages

```
npm install axios react-router-dom react-icons
```

---

## 5️⃣ Create Environment Variables

Create a `.env` file in the root directory:

```
VITE_TMDB_KEY=your_tmdb_api_key
VITE_GEMINI_KEY=your_gemini_api_key
```

---

## 6️⃣ Run the development server

```
npm run dev
```

---

## 7️⃣ Open in Browser

```
http://localhost:5173
```

---

# 📸 Screenshots

You can add screenshots here of:

* Home Page
* Search Results
* Favorites Page
* Mood Matcher

---

# 🧠 What I Learned

Through this project I learned:

* Building modern React applications
* API integration
* Creating custom React hooks
* Implementing **Infinite Scroll**
* Implementing **Debounce for search optimization**
* Managing global state using **React Context**
* Improving performance with **Lazy Loading**
* Integrating **AI APIs** for smart features

---

# 📌 Future Improvements

* Movie trailers
* Netflix-style horizontal carousels
* User authentication
* Watchlist feature
* Movie details page
* Recommendation system

---

# 📄 License

This project is created for **educational and internship purposes**.

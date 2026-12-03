<div align="center">

# React Movie App

**Browse trending movies and TV shows, search anything, and open a details page for each title.**

<a href="https://react-movie-app-phi-eight.vercel.app"><img src="https://img.shields.io/badge/Live_demo-react--movie--app--phi--eight.vercel.app-000?style=for-the-badge&logo=vercel" alt="Live demo"></a>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/TMDB_API-01B4E4?style=flat-square&logo=themoviedatabase&logoColor=white" alt="TMDB API">

</div>

<br>

<p align="center"><a href="https://react-movie-app-phi-eight.vercel.app"><img src="docs/screenshot.jpg" alt="Home page with a featured movie carousel" width="900"></a></p>

## About

A movie and TV discovery site built with React and The Movie Database (TMDB) API. The home page opens with a full-width carousel of trending titles, followed by rows of popular and upcoming movies and popular TV shows.

## Features

- Hero carousel of today's trending movies and shows
- Rows for popular movies, upcoming releases and popular TV
- Search across movies, TV and people in one box
- Details pages for movies and TV shows
- Responsive layout with swipeable carousels (Splide and Swiper)

## Run it locally

You need a free API key from [themoviedb.org](https://www.themoviedb.org/settings/api).

```bash
git clone https://github.com/Zalbo-GJ/React_Movie_App.git
cd React_Movie_App
npm install
```

Create a `.env` file in the project root:

```bash
REACT_APP_API_KEY=your_tmdb_api_key
```

```bash
npm start
```

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18, React Router, Font Awesome, React Icons |
| Carousels | Splide, Swiper |
| Data | TMDB REST API |
| Hosting | Vercel |

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="React Movie App: Browse trending movies and TV shows, search anything, and open a details page for each title." width="100%">
</picture>

<p align="center">
  <a href="https://react-movie-app-phi-eight.vercel.app"><img src="https://img.shields.io/badge/▶_Open_live_demo-e5484d?style=for-the-badge" alt="Open live demo"></a>
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/TMDB_API-01B4E4?style=flat-square&logo=themoviedatabase&logoColor=white" alt="TMDB API">
</p>

<table>
  <tr>
    <td width="50%" valign="top">🎠&nbsp; Hero carousel of today's trending movies and shows</td>
    <td width="50%" valign="top">✨&nbsp; Rows for popular movies, upcoming releases and popular TV</td>
  </tr>
  <tr>
    <td width="50%" valign="top">🔎&nbsp; Search across movies, TV and people in one box</td>
    <td width="50%" valign="top">📄&nbsp; Details pages for movies and TV shows</td>
  </tr>
</table>

<h3 align="center">📸 Screens</h3>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/01-home.jpg"><img src="docs/screens/01-home.jpg" alt="Home: Today's trending titles in a hero carousel"></a><br><b>Home</b><br><sub>Today's trending titles in a hero carousel</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/02-browse.jpg"><img src="docs/screens/02-browse.jpg" alt="Browse: Popular and upcoming rows"></a><br><b>Browse</b><br><sub>Popular and upcoming rows</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/03-tv-shows.jpg"><img src="docs/screens/03-tv-shows.jpg" alt="TV shows: Swipeable TV carousels"></a><br><b>TV shows</b><br><sub>Swipeable TV carousels</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/04-movies.jpg"><img src="docs/screens/04-movies.jpg" alt="Movies: Movies with ratings and years"></a><br><b>Movies</b><br><sub>Movies with ratings and years</sub></td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  U([Visitor]) --> R[React app<br/>React Router]
  R -->|trending, popular, search| T[(TMDB REST API)]
  R --> D[Details pages]
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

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

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| UI | React 18, React Router, Font Awesome, React Icons |
| Carousels | Splide, Swiper |
| Data | TMDB REST API |
| Hosting | Vercel |

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>

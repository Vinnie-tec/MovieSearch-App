# MovieLand

**2022 Portfolio Project**

A responsive movie search application built with React. Search the OMDb API and browse matching movies and series through a clean, dark interface.

**Live repository:** [github.com/Vinnie-tec/MovieSearch-App](https://github.com/Vinnie-tec/MovieSearch-App)

![MovieLand search results for "love"](./public/Screenshot%20(124).png)

## Overview

MovieLand was created in 2022 as an early React project to practice component-based development, API requests, state management, and responsive interface design.

Users can enter a title, submit a search, and view the returned posters, release years, and media types.

## Features

- Search for movies and series by title
- Display poster, title, release year, and media type
- Show a helpful empty state when no results are found
- Responsive movie-card grid for desktop and mobile screens
- Hover effects that reveal additional card information

## Screenshots

### Search Results

| Love | Marriage |
| --- | --- |
| ![Love search results](./public/Screenshot%20(124).png) | ![Marriage search results](./public/Screenshot%20(125).png) |

### More Search Results

![War search results](./public/Screenshot%20(126).png)

## Tech Stack

- React 18
- JavaScript (ES6+)
- CSS3
- OMDb API
- Create React App
- Netlify

## What I Learned

- Building reusable React components
- Using hooks such as `useState` and `useEffect`
- Fetching and handling data from a third-party API
- Rendering API results dynamically
- Structuring a responsive layout with CSS
- Handling loading and no-results states
- Deploying a React application with Netlify

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/Vinnie-tec/MovieSearch-App.git
cd MovieSearch-App
npm install
```

### Run Locally

```bash
npm start
```

The app will open at `http://localhost:3000`.

### Production Build

```bash
npm run build
```

## API

This project uses the [OMDb API](https://www.omdbapi.com/) to retrieve movie and series data.

## Original Inspiration

This project was inspired by the JavaScript Mastery React movie app tutorial:
[Build and Deploy a React Movie App](https://www.youtube.com/watch?v=b9eMGE7QtTk)

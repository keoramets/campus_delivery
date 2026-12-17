# Campus Delivery Hub

[View live site](https://keoramets.github.io/campus_delivery/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

A mobile-friendly route guide for drivers delivering packages to the Franklin College Student Center mail room.

[![Route selection for the Student Center mail room](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/campus_delivery.jpg)](https://keoramets.github.io/campus_delivery/)

## Try it

Choose **See Delivery Route** for the approach to the building. Once at the entrance, switch to **Inside Directions** to follow the route to the mail room.

## Implementation

[index.html](index.html) separates the outdoor and indoor steps. [script.js](script.js) handles interactions, with Bootstrap and [custom CSS](style.css) for layout. Route assets are stored in [assets](assets/).

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).

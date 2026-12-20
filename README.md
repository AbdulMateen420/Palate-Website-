# Palate

Palate is a directory of Karachi restaurant menus. Pick a cuisine, pick a restaurant, see its items with prices, and jump straight to the restaurant's own website to order.

Palate is an independent directory and does not take orders. Prices were copied from each restaurant's website and may have changed since.

**Live site:** https://abdulmateen420.github.io/palate-website/

## Features

- Eight cuisines: fast food, pizza, traditional, Chinese, BBQ, pasta, desserts, and shakes and drinks
- 84 restaurant menu pages with about 3,700 items in total
- Each cuisine has its own colours, heading font and food picture
- Layout adapts to phones, tablets and desktops
- Scroll effects: progress bar, shrinking header, fade-in cards
- Log in and create-account page with working tabs (the form does not send or save anything)

## Built with

- HTML
- CSS (one shared `styles.css`)
- No JavaScript, no frameworks

The login tabs and the "Add ice cream" toggle on two dessert pages work with hidden radio buttons and checkboxes plus CSS.

## Project structure

```
index.html          Home page
login.html          Log in / create account page
<cuisine>.html      One page per cuisine (8 pages), e.g. pizza.html
<cuisine>--<restaurant>.html
                    One page per restaurant menu (84 pages)
styles.css          The only stylesheet, used by every page
fonts/              Web fonts used by the stylesheet
img/                Cuisine pictures and some product photos
images/             Product photos grouped by restaurant
data/               JSON records of the restaurant info and prices
```

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

No install or build step is needed.

## Browser support

Designed for Chrome and Edge. The scroll-driven animations need a recent browser; where they are not supported the pages still work without the animation.

## Notes

- Many menu photos are loaded from the restaurants' own websites, so some may stop appearing if the restaurant changes or removes them.
- This was made as a university project.

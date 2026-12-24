# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./four-card-feature-section.jpg)

### Links

- Solution URL: [Solution URL](https://github.com/Alexandru736/four-card-feature-section)
- Live Site URL: [Live Site URL](https://four-card-feature-section-alexandru.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Sass/Scss

### What I learned

1. I feel very proud of how I was able to implement the four cards using Grid and how easy was in the end to do that. I will show bellow an example of the desktop width four card version:

```css
  .card-grid {
      grid-template: 1fr 1fr / 1fr 1fr 1fr;
  
      .card-wrapper {
          max-width: 21.875rem;

          &.cyan {
              grid-column: 1 / 1;
              grid-row: 1 / span 2;
              align-self: center;
          }

          &.red {
              grid-column: 2 / 2;
              grid-row: 1 / 1;
          }

          &.orange {
              grid-column: 2 / 2;
              grid-row: 2 / 2;
          }

          &.blue {
              grid-column: 3 / 3;
              grid-row: 1 / span 2;
              align-self: center;
          }
      }
  }
```

2. Another interesting fact was how even when you use media queries to override some property values for some selectors, the selector that is more *powerful* wins. An example that shows that is:

```css
body .page .page-introduction .page-description {

}
```

vs

```css
.page-description {

}
```

On the long run the first version is more powerful as it is more specific. You can override it only if you come with a selector that is the same specific, at least.

### Continued development

I'm still not very accoustomed to how Grid works so I will try to work on more small projects that need me to implement Grid related elements alongside Flexbox.

### Useful resources

- [CSS-Tricks Grid guide](https://css-tricks.com/complete-guide-css-grid-layout/) - This is the perfect website to guide you through all the Grid concepts you need to understand.
- [Sass Basics](https://sass-lang.com/guide/) - The official Sass documentation. Perfect for digging deeper in to mixins, extends and other cool modular ways to write your CSS code. It wasn't that necessary though for this project. Very good reference for the future.

### AI Collaboration

I've mostly used Cursor with a Claude Fable 5.2 Medium LLM model. I used it to understand the steps and the differences between the set of screen widths I developed this webpage for. I also helped me understand better the Grid concepts I used to create the four cards.

## Author

- Website - [Alexandru736](https://github.com/Alexandru736)
- Frontend Mentor - [@Alexandru736](https://www.frontendmentor.io/profile/Alexandru736)
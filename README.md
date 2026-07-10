# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page
- View the card layout that adapts to different screen sizes

### Screenshot

![Desktop preview](./screenshot.png)

_Screenshot of the blog preview card showing the card with yellow background and shadow._

**Note:** Replace the placeholder image above with an actual screenshot of your project. You can use a tool like [FireShot](https://getfireshot.com/) to capture a full-page or cropped screenshot.

### Links

- Solution URL: [https://github.com/runny-life/blog-preview-card](https://github.com/runny-life/blog-preview-card)
- Live Site URL: [https://runny-life.github.io/blog-preview-card/](https://runny-life.github.io/blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<h1>`–`<h3>`, `<time>`)
- CSS custom properties (variables) for colours and font
- Flexbox for layout and centering
- CSS `clamp()` for fluid typography and spacing
- Mobile-first workflow with responsive breakpoints using `clamp()` and `min-width`
- BEM-like naming for CSS classes
- Accessibility features (`visually-hidden`, `aria-labelledby`, `aria-describedby`, focus styles)

### What I learned

This project reinforced several core front‑end skills:

- **Semantic HTML**: Using `<article>` for the card, `<time>` for the date, and appropriate heading levels improves structure and accessibility.
- **CSS custom properties**: Centralising colours and fonts in `:root` makes theming and maintenance easier.
- **Fluid typography**: Using `clamp()` for font sizes ensures text scales smoothly between viewport sizes without needing multiple media queries.
- **Flexbox**: Centring the card vertically and horizontally with `display: flex` on the `.content` container was straightforward and reliable.
- **Interactive states**: Adding `:hover` and `:focus-visible` styles for the link improves user experience and accessibility.
- **Accessibility**: Hiding the main heading with `visually-hidden` while keeping it for screen readers, and adding ARIA attributes to connect the card’s title and description, makes the component more inclusive.

Example CSS snippet that I'm proud of:

```css
.card__link:focus-visible {
  outline: 2px dashed var(--yellow);
  outline-offset: 2px;
}
```

This ensures keyboard users can clearly see which element is focused, using a dashed outline that matches the brand colour.

### Continued development

In future projects, I plan to:

- Deepen my understanding of **CSS Grid** for more complex layouts.
- Explore **CSS animations** to add subtle micro‑interactions (e.g., a soft scale on hover).
- Improve my use of **ARIA roles and states** to make components even more accessible.
- Experiment with **CSS logical properties** for better internationalisation support.

### Useful resources

- [MDN Web Docs – CSS `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) – Helped me perfect fluid sizing.
- [Frontend Mentor Community Slack](https://www.frontendmentor.io/slack) – Gave me inspiration for hover effects and accessibility tweaks.
- [A11y Project – Focus indicators](https://www.a11yproject.com/posts/never-remove-css-outlines/) – Reinforced the importance of visible focus styles.

### AI Collaboration

I used an AI assistant (ChatGPT) during this project to:

- Generate boilerplate HTML and CSS structure quickly.
- Refactor CSS to use custom properties and `clamp()` for responsiveness.
- Check accessibility best practices and suggest ARIA attributes.
- Brainstorm ways to make the card more semantic and maintainable.

The AI helped me iterate faster, but I reviewed and adjusted every piece of code to ensure it met the project requirements and my own quality standards.

## Author

- Frontend Mentor - [@runny-life](https://www.frontendmentor.io/profile/runny-life)
- GitHub - [@runny-life](https://github.com/runny-life)

## Acknowledgments

Thanks to the Frontend Mentor community for providing such realistic challenges and valuable feedback. Special thanks to the designers who created the original design files – they made it easy to replicate the visual style accurately.

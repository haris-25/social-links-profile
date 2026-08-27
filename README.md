# Frontend Mentor - Social Links Profile Solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Overview

### The Challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Links

- **Live Site URL:** https://social-linkss-profile.netlify.app/
- **Solution URL:** https://github.com/haris-25/social-links-profile

## My Process

### Built With

- Semantic HTML5 markup
- CSS custom styling & reset (`box-sizing: border-box`)
- CSS Flexbox (card layout & centered link containers)
- Absolute positioning and transforms for screen centering
- Media queries for responsive layouts
- Hover state transitions

### What I Learned

This project helped reinforce the basics of laying out a profile card and handling interactive button states:

```css
.social-links {
  transition: all ease 0.2s;
}
```
```css
.social-links:hover {
  background-color: hsl(75, 94%, 57%);
}
```
```css
.social-links:hover a {
  color: black;
}
```

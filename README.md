# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview
This is my solution for QR component challenge from Frontend Mentor. I tried to create a class like the ones from tailwind so I could re-use it.

### Screenshot

![](./screenshot.png)

### Links
- Solution URL: [Add solution URL here](https://github.com/BrianAvendanoLuciano/qr-component)
- Live Site URL: [Add live site URL here](https://brianavendanoluciano.github.io/qr-component/)

## My process
1. I started with cleaning up the body and its components to align in the center vertically and horizontally
2. Set up the fonts (size. family imported from google)
3. Created the class for the card
4. Adjusted some more to make it look as close as possible to whats in the picture


### Built with
- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned
Im used to using tailwind so its nice to re-learn about flex and aligning divs
```css
body { display: flex;  align-items: center; justify-content: center; background: hsl(212, 45%, 89%); }
.text-slate-900 { color: hsl(218, 44%, 22%); }
.text-slate-500 { color: hsl(216, 15%, 48%); }
.card {
    background: white;
    padding: 17px;
    max-width: 286px;

    border-radius: 16px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 8px 24px rgba(0,0,0,0.08);

    text-align: center;
}
```

## Author

- Website - [Brian Luciano](https://github.com/BrianAvendanoLuciano)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/BrianAvendanoLuciano)

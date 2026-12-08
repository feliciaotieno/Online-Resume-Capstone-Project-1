# Online Resume – Capstone Project 1

A multi-page online resume built with **HTML only**, as the first capstone project of [The Complete Full-Stack Web Development Bootcamp](https://www.udemy.com/course/the-complete-web-development-bootcamp/) on Udemy.

> **Note:** The profile on this site (Galadriel Artanis) is fictional and was created for practice. All names, contact details and work history are placeholders.

## Live Demo

🔗 [View the site on GitHub Pages](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/)

## About the Project

The brief was to build an online resume using nothing but HTML: no CSS and no JavaScript. The goal was to practise structuring real content with the right HTML elements, linking several pages together, and publishing the result with GitHub Pages.

The site includes:

- **Home (resume):** professional summary, technical skills, work experience, education, and certifications and awards
- **Hobbies:** a separate page listing personal interests
- **Contact:** a separate page with location, email and phone links

## Project Structure

```
index.html
readme.md
image/
    profile-pic.svg
    display-pic.png
    location-pin.svg
    email.svg
    github.svg
public/
    hobbies.html
    contact.html
```

## HTML Features Used

- Semantic layout elements: `<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`, `<address>`
- A clear heading outline: one `<h1>` per page, `<h2>` for sections, `<h3>` for entries
- Unordered and nested lists for skills, duties, certifications and awards
- Images with descriptive `alt` text
- Relative links between pages (including `../` to move up a folder)
- `mailto:` and `tel:` links for contact details

## What I Learned

- Choosing heading levels by **meaning**, not by size
- Using semantic tags to describe what each part of the page *is*
- How relative file paths work across folders
- Nesting lists correctly (the inner `<ul>` goes inside the `<li>`)
- Working within limits: some things (like spacing and link styling) need CSS, which is next on the roadmap

## Run It Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   ```
2. Open `index.html` in your browser.

## Built With

- HTML5

## Author

**Galadriel Artanis** (fictional profile)
© 2026. All rights reserved.
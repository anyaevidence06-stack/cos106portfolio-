# COS106 Portfolio Website

A multi-page personal portfolio website created as a Web Technologies coursework project at MIVA Open University.

**Live site:** https://anyaevidence06-stack.github.io/cos106portfolio-/

## About this project

The site presents Evidence Anya's academic background, interests and selected projects. It was produced as a coursework submission, and it is a static site: there is no backend or database.

**Authorship.** Most of this repository's commit history is authored under a different name. Contribution details are still being confirmed, so this README does not attribute the code to a specific author. Commits from December 2026 onwards are maintenance fixes (privacy updates, image paths, footer text and this README).

## Pages

| Page | Contents |
|---|---|
| `index.html` | Home: profile photo, name, tagline and a short introduction |
| `about.html` | Education, career aspirations, technical skills, hobbies and an embedded Loom video |
| `projects.html` | Project cards with screenshots and links, plus a "Currently Building" section |
| `planner.html` | A simple in-browser task planner |
| `contact.html` | Contact details (email and LinkedIn) and a demonstration contact form |

## Technologies

- HTML5
- CSS3 (one stylesheet, `assets/css/style.css`, with responsive rules for screens up to 768 px wide)
- JavaScript (one script, `assets/js/script.js`)
- Hosted with GitHub Pages

## Functionality

- **Responsive layout** for desktop and mobile screens.
- **Task planner:** add a task, click it to mark it complete, or delete it. All of this happens in the browser.
- **Contact form validation:** checks that every field is filled in, that the email address has a valid format and that the phone number contains digits only.

## Running it locally

No build step or dependencies are needed.

1. Clone the repository:
   ```
   git clone https://github.com/anyaevidence06-stack/cos106portfolio-.git
   cd cos106portfolio-
   ```
2. Open `index.html` in a browser, or serve the folder locally:
   ```
   python -m http.server 8000
   ```
   then visit http://localhost:8000.

## Project structure

```
cos106portfolio-/
├── index.html
├── about.html
├── projects.html
├── planner.html
├── contact.html
└── assets/
    ├── css/style.css
    ├── js/script.js
    └── images/        profile photo and six project screenshots (PNG; four are displayed)
```

## Known limitations

- **The contact form does not send messages.** It only validates input, and the page says so. To get in touch, use the email address or LinkedIn link on the contact page.
- **Planner tasks are not saved.** They are kept in memory and disappear when the page is reloaded.
- **Some project cards are placeholders.** The "Currently Building" items (Smart Password Generator, Right-Angled Triangle Checker and CodeAlpha Python Projects) are marked "Coming Soon" and have no linked code yet.
- **Two screenshots are not displayed** (`portfolio-shot-2.png` and `gamma-shot-2.png`), because they show personal contact details. They will be replaced with clean screenshots.
- **The profile photo is large** (about 1.6 MB), which slows the first page load.
- **No automated tests** are included.

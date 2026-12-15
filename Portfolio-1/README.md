# Melkamu — Personal Portfolio

Welcome to **My Personal Portfolio**, my personal developer portfolio. This repository brings together my web development work, programming exercises, and academic software projects in one place.

The portfolio is designed to introduce me, present the projects I have built, and make it easy for visitors to explore the source files and try the available demonstrations.

> **Portfolio owner:** Melkamu Belay  
> **Field of study:** Computer Science  
> **Main interests:** Web development, software development, databases, and cybersecurity

---

## Table of Contents

- [About the Portfolio](#about-the-portfolio)
- [Technology Stack](#technology-stack)
- [Portfolio Features](#portfolio-features)
- [Projects](#projects)
  - [JavaScript Calculator](#1-javascript-calculator)
  - [To-Do List](#2-to-do-list)
  - [Second To-Do List](#3-second-to-do-list)
  - [ASCII Key Code Tool](#4-ascii-key-code-tool)
  - [DMU Student Registration](#5-dmu-student-registration)
  - [University Registration Form](#6-university-registration-form)
  - [University Online Dormitory Management System](#7-university-online-dormitory-management-system)
- [Repository Structure](#repository-structure)
- [Run the Portfolio Locally](#run-the-portfolio-locally)
- [How to Add a New Project](#how-to-add-a-new-project)
- [Deployment](#deployment)
- [Learning Outcomes](#learning-outcomes)
- [Contact](#contact)

---

## About the Portfolio

This portfolio website is a personal portfolio website created to showcase my development journey and practical programming experience. It includes small front-end applications, student registration interfaces, and larger academic system-development work.

The website uses a dark visual theme with gradient accents and project cards. Each project entry gives visitors a short explanation and a link to open the project.

This portfolio is a growing collection. Project descriptions below reflect the project names and files currently identified in the repository and the related work represented in the portfolio.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and project interfaces |
| CSS3 | Styling, layout, responsive presentation, and visual effects |
| JavaScript | Client-side interaction and application logic |
| Tailwind CSS | Utility-based styling used by the portfolio interface |
| PHP | Server-side development for applicable academic projects |
| MySQL | Relational data storage for applicable database-backed projects |
| Git and GitHub | Source-code management and repository hosting |
| GitHub Pages | Static website hosting, when enabled for the repository |

**Note:** Not every project uses every technology. The calculator, browser task lists, keyboard utility, and registration-form demonstrations are front-end projects. PHP and MySQL are used in the separate dormitory-management system where those components are implemented.

## Portfolio Features

- Personal introduction and developer profile.
- Project showcase with descriptions and direct project links.
- Dark-themed interface with gradient styling.
- Responsive layout for different screen sizes.
- Interactive project-card hover effects.
- Contact section/form with client-side input validation and status feedback.
- Organized project folders for easier maintenance.

---

## Projects

### 1. JavaScript Calculator

**Location:** `Projects/calculator/`

A browser-based calculator for performing common arithmetic operations. It demonstrates JavaScript event handling, input processing, and updating a result display.

**Main functions**
- Perform standard arithmetic calculations.
- Display user input and calculation results.
- Clear the current calculation.
- Delete the most recently entered character.
- Respond to button clicks through JavaScript.

**Technologies:** HTML, CSS, JavaScript.

### 2. To-Do List

**Location:** `Projects/todo-list/todolist.html`

A browser-based task organizer for recording tasks and keeping track of work that needs to be completed.

**Main functions**
- Add tasks.
- Set task priorities and dates, where provided by the interface.
- Track task completion.
- Organize tasks in a simple browser interface.

**Technologies:** HTML, CSS, JavaScript.

### 3. Second To-Do List

**Location:** `Projects/todo-list/myTodolist.html`

A second interactive task-list implementation. It provides another example of front-end task management and demonstrates how JavaScript can make a web page respond to user actions.

**Technologies:** HTML, CSS, JavaScript.

### 4. ASCII Key Code Tool

**Location:** `ASCII.html`

A small keyboard-event utility that responds when a user presses a key and displays the related key/code information. It is useful for practicing keyboard events and JavaScript event properties.

**Main learning areas**
- Keyboard events.
- Event listeners.
- Reading key information from an event object.
- Updating page content dynamically.

**Technologies:** HTML, CSS, JavaScript.

### 5. DMU Student Registration

**Location:** `DMU_Student_Registration.html`  
**Related image/asset:** `DMU.png`

A student-registration interface associated with the DMU Student Management System concept. It demonstrates how a web form can collect student information and present a university-themed registration experience.

**Portfolio description:** A front-end registration project for practicing form design, input fields, and client-side validation.

**Technologies:** HTML, CSS, JavaScript (where implemented).

### 6. University Registration Form

**Location:** `University Register.html`

A university registration page that demonstrates the design of a student information form and the organization of form fields for an academic context.

**Technologies:** HTML, CSS, JavaScript (where implemented).

### 7. University Online Dormitory Management System

**Project name:** University Online Dormitory Management System (UODMS)

UODMS is a larger academic web-application project intended to improve university dormitory administration by moving key processes from manual, paper-based handling to an online system.

**Core areas**
- User authentication and role-based access for students and dormitory administrators.
- Student information management.
- Dormitory building and room management.
- Room-capacity checking.
- Online dormitory applications.
- Clearance requests and clearance-item status tracking.
- Administrative management and reporting.

**Technology stack:** HTML5, CSS3, JavaScript, PHP, and MySQL. The development environment used for this project includes XAMPP, phpMyAdmin, and Visual Studio Code.

**Project status:** This is a separate academic system-development project. Add its working application link to the portfolio when it is deployed and available to visitors. Do not link to a local-only XAMPP address from the public portfolio.

---

## Repository Structure

The screenshot of the repository shows the following main files and folders. Keep the actual names and capitalization of files when creating links, because GitHub Pages paths can be case-sensitive.

```text
Portfolio/
└── Portfolio-1/
    ├── Projects/
    │   ├── calculator/
    │   └── todo-list/
    │       ├── todolist.html
    │       └── myTodolist.html
    ├── ASCII.html
    ├── DMU.png
    ├── DMU_Student_Registration.html
    ├── University Register.html
    ├── myPortfolio.html
    ├── portfolio.css
    ├── portfolio.js
    └── README.md
```

The screenshot confirms the folder names and top-level files above. If the calculator or task-list folders contain additional assets or files, keep those files in their existing folders and update this tree to match the final repository.

## Run the Portfolio Locally

1. Download or clone the repository.
2. Open the `Portfolio-1` folder in Visual Studio Code.
3. Open `myPortfolio.html` in a browser, or use the **Live Server** extension.
4. Check that the CSS and JavaScript files load correctly.
5. Open each project using its project link and confirm that its relative path is correct.

Example Git command:

```bash
git clone https://github.com/melkamu-by/Portfolio.git
```

Then open:

```text
Portfolio/Portfolio-1/myPortfolio.html
```

## How to Add a New Project

1. Create a clearly named folder inside `Projects/` for the new project.
2. Put the project's HTML, CSS, JavaScript, images, and other required front-end assets in that folder.
3. Test the project locally.
4. Add a project card to `myPortfolio.html`.
5. Use a relative link from `myPortfolio.html` to the project's main HTML file.
6. Add a matching description to this README.
7. Commit and push the changes to GitHub.

Example project-card link:

```html
<a href="Projects/new-project/index.html">
  Open Project
</a>
```

Update `new-project/index.html` to the real path and filename of the project.

## Deployment

The repository is hosted on GitHub:

- **GitHub repository:** https://github.com/melkamu-by/Portfolio
- **Portfolio website:** https://melkamu-b.github.io

The live website address works only when GitHub Pages is configured for the correct repository and publishing folder. If the site does not open, check the repository's **Settings → Pages** configuration and confirm the published branch/folder.

For a static portfolio, GitHub Pages can host the HTML, CSS, JavaScript, and image assets. A PHP/MySQL application such as UODMS needs a PHP-capable hosting environment; GitHub Pages does not execute PHP or provide a MySQL database.

## Learning Outcomes

Through these projects, I have practiced:

- Structuring web pages with semantic HTML.
- Styling interfaces with CSS and utility classes.
- Writing JavaScript for user interaction and DOM updates.
- Handling button clicks, keyboard events, and form input.
- Building small browser-based applications.
- Organizing files and linking pages with relative paths.
- Using GitHub to store and publish source code.
- Applying PHP and MySQL in larger system-development work.

## Contact

Thank you for visiting my portfolio and reviewing my projects.

- **GitHub:** [melkamu-by](https://github.com/melkamu-by)
- **Repository:** [Portfolio](https://github.com/melkamu-by/Portfolio)

For collaboration, feedback, or questions about a project, please use the contact information provided on the portfolio website.

---

*Built and maintained by Melkamu Belay. This README should be updated whenever projects are added, renamed, deployed, or significantly changed.*

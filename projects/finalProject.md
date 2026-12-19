---
layout: project
type: project
image: img/manoaNotesexchange.png
title: "Manoa Notes Exchange"
date: 2026/12/12
published: false
labels:
  - Next.js
  - TypeScript
  - React
  - Prisma
  - PostgreSQL
  - Playwright
  - GitHub
  - Software Engineering
  - ICS314 Final Project
summary: "A full-stack web application that allows UH Mānoa students to find, share, rate, and bookmark study materials for their courses."
---
## About Manoa Notes Exchange

Manoa Notes Exchange is a web application my group and I created for our final ICS 314 project. Our main goal for this website was to create one place where UH Mānoa students could find and share helpful course materials with others. Students can search for courses, view materials by semester and instructor, upload their own notes or study guides, bookmark resources, save courses, submit ratings, and report materials that do not belong on the website or affect integrity.

The website also has different permissions that depend on what role the user has. For example, students or the user role can upload and interact with materials; instructors can help manage materials from the courses they teach, and admins can manage users, courses, instructors, semester offerings, and reports. This made the project really complex compared to a simple website because we had to connect the interface, authentication, server actions, and database while making sure users could access only the features allowed by their role.

<img class="img-fluid rounded" src="../img/landingPage.png" alt="Manoa Notes Exchange home page">

*The Manoa Notes Exchange home page with our custom navigation bar, logo, and Hawaiʻi-inspired design.*

## Technologies We Used

Our group developed Manoa Notes Exchange using VS Code, GitHub, Next.js, TypeScript, React, and React Bootstrap. We used Prisma to communicate with a PostgreSQL database, Auth.js to manage user sessions, and Playwright to test the website in Chrome, Firefox, and WebKit. The application was deployed through Vercel, and the live database was hosted through Neon.

Before this project, I only worked on smaller assignments where the code was contained in only a few files. This made Manoa Notes Exchange different because every feature could involve a page, component, server action, database, Prisma model, and test. This project really helped me understand how the front end and back end of an application or website come together to produce a fully working app or website.

## My Contributions

- **Issue #29 — Site colors and styling:** Updated the site’s colors, buttons, navbar, footer, floral background, and text contrast.
- **Issue #30 — Account and error pages:** Updated Sign In, Sign Up, Change Password, Sign Out, Not Found, and Not Authorized pages.
- **Issue #35 — Instructor role:** Added the Instructor role, instructor account connections, badges, and course-management permissions.
- **Issue #36 — Bookmarks:** Made the Bookmark button functional and displayed the user’s real bookmarks on My Home.
- **Issue #51 — Course-page filters:** Added filtering by semester, instructor, and material type, along with rating-based sorting.

These are not all of the issues I worked on; these were just the biggest parts of the project that I worked on.

One of my biggest contributions was giving Manoa Notes Exchange its own visual identity. I made sure to customize the navbar and footer with a green color theme that my group and I agreed upon; I wanted it to match the theme of UH Manoa. I also added a hibiscus background, readable text effects, a logo, and a favicon to make our website more unique. Then I updated the account sign-in and sign-up pages with responsive layouts, clearer wording, improved buttons, and better error messages so they matched the rest of the website.

<img class="img-fluid rounded" src="../img/signinPage.png" alt="Manoa Notes Exchange sign-in page">
<img class="img-fluid rounded" src="../img/signupPage.png" alt="Manoa Notes Exchange sign-up page">

*The updated Sign Up page with a responsive layout, validation, and the option to request instructor access.*

Another major feature I worked on was the Instructor role. For this issue, I had to update the Prisma schema, add instructor requests to Sign Up, and help create an Admin Users tab where requests could be approved or dismissed. I even helped another groupmate with their issue by adding instructor badges and course-management permissions. To keep these features secure, the server checks the user’s role and confirms that the instructor is connected to the course they are trying to manage.

<img class="img-fluid rounded" src="../img/adiminUserPage.png" alt="Admin Users tab with instructor requests, users, and ratings">

*The Admin Users tab, where an administrator can review accounts and instructor requests.*

For the next issue, I made the Bookmark button usable so signed-in users can save or remove materials, and I updated My Home to display their real bookmarks from the database with course topics they'll be interested in. I also replaced the Profile page’s sample information with the user’s real email, role, uploads, and ratings while protecting the Profile pages from signed-out visitors. Lastly, I added course-page filters for semester, instructor, and material type, along with sorting by rating.

<img class="img-fluid rounded" src="../img/homePage.png">

*The Home page welcomes the signed-in user and displays updates from saved courses, saved courses, and bookmarked materials.*

<img class="img-fluid rounded" src="../img/profilePage.png">

*The Profile page displays the user’s real role, email, uploads, and course and material ratings.*

<img class="img-fluid rounded" src="../img/materialRatingPage.png" alt="Course page with material filters, ratings, and bookmarks">

*The course page allows students to filter materials by instructor, type, and semester while also viewing ratings and bookmarking resources.*

## What I Learned

This project taught me a lot about how software engineering involves more than making a website look good or getting code to work on my computer. A completed feature needs clear requirements, organized code, database support, testing, documentation, and group cooperation. I also learned that the server should not automatically trust information from just a form. For example, user identities and permissions should be checked through the signed-in session because hiding a button does not prevent someone from sending a request directly.

I also learned a lot about database migrations, teamwork, and the importance of them in a large-scale project like this one. The biggest thing I've learned was that local and deployed databases must receive the correct migrations, so I needed to ensure I checked which database a command targeted before running it. The GitHub issues we established for each milestone helped us divide large features, while branches and pull requests allowed us to safely develop and review changes. Finally, the biggest thing I learned from this project is that something working locally does not guarantee that it will work for my teammates or on the deployed website. So making sure we communicated problems or certain instructions to each other to understand how to get it working was critical for the success of this application.

## What I Would Do With More Time

If I had more time, I would continue improving the instructor system by allowing verified instructors to manage more information about the courses they teach. I would also improve the Profile page by allowing users to safely update more of their information and manage their own uploads. A new feature I would add if I had more time would be notifications so users could receive feedback or notifications when they bookmark material, submit a report, upload a resource, or request instructor access. The last thing I would do is continue improving accessibility and mobile layouts so the application and website run smoothly on any device for more users and browsers.

## Links

- Project home page and documentation: [manoa-notes-exchange.github.io](https://manoa-notes-exchange.github.io/)
- Source code: [github.com/manoa-notes-exchange](https://github.com/manoa-notes-exchange)
- Live application: [manoa-notes-exchange.vercel.app](https://manoa-notes-exchange.vercel.app/)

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
  - Software Engineering
  - ICS314 Final Project
summary: "A full-stack web application that allows UH Mānoa students to find, share, rate, and bookmark study materials for their courses."
---
## About Manoa Notes Exchange

Manoa Notes Exchange is a web application that my group created for our final project in ICS 314. Our goal was to create one place where UH Mānoa students could find and share helpful course materials. Students can search for courses, view materials by semester and instructor, upload their own notes or study guides, bookmark resources, save courses, submit ratings, and report materials that do not belong on the website.

The application also has different permissions depending on the user’s role. Students can upload and interact with materials, instructors can help manage materials from courses they teach, and administrators can manage users, courses, instructors, semester offerings, and reports. This made the project much more than a simple website because we had to connect the interface, authentication, server actions, and database while also making sure users could only access the features allowed by their role.

<img class="img-fluid rounded" src="../img/landingPage.png" alt="Manoa Notes Exchange home page">

*The Manoa Notes Exchange home page with our custom navigation bar, logo, and Hawaiʻi-inspired design.*

## Technologies We Used

Our group developed Manoa Notes Exchange using Next.js, TypeScript, React, and React Bootstrap. We used Prisma to communicate with a PostgreSQL database, Auth.js to manage user sessions, and Playwright to test the application in Chromium, Firefox, and WebKit. The application was deployed through Vercel, and the live database was hosted through Neon.

Before this project, I had mostly worked on smaller assignments where the code was contained in only a few files. Manoa Notes Exchange was different because every feature could involve a page, component, server action, database query, Prisma model, and automated test. This helped me understand how the front end and back end of an application work together.

## My Contributions

- **Issue #29 — Site colors and styling:** Updated the site’s colors, buttons, navbar, footer, floral background, and text contrast.
- **Issue #30 — Account and error pages:** Updated Sign In, Sign Up, Change Password, Sign Out, Not Found, and Not Authorized pages.
- **Issue #35 — Instructor role:** Added the Instructor role, instructor account connections, badges, and course-management permissions.
- **Issue #36 — Bookmarks:** Made the Bookmark button functional and displayed the user’s real bookmarks on My Home.
- **Issue #51 — Course-page filters:** Added filtering by semester, instructor, and material type, along with rating-based sorting.

One of my biggest contributions was giving Manoa Notes Exchange its own visual identity. I customized the navbar and footer with our green color theme, hibiscus background, readable text effects, logo, and favicon. I also updated the account and error pages with responsive layouts, clearer wording, improved buttons, and better error messages so they matched the rest of the website.

<img class="img-fluid rounded" src="../img/signinPage.png" alt="Manoa Notes Exchange sign-in page">
<img class="img-fluid rounded" src="../img/signupPage.png" alt="Manoa Notes Exchange sign-up page">

*The updated Sign Up page with a responsive layout, validation, and the option to request instructor access.*

Another major feature I worked on was the Instructor role. I updated the Prisma schema, added instructor requests to Sign Up, and helped create an Admin Users tab where requests could be approved or dismissed. I also helped add Instructor badges and course-management permissions. To keep these features secure, the server checks the user’s role and confirms that the instructor is connected to the course they are trying to manage.

<img class="img-fluid rounded" src="../img/adiminUserPage.png" alt="Admin Users tab with instructor requests, users, and ratings">

*The Admin Users tab, where an administrator can review accounts and instructor requests.*

I made the Bookmark button functional so signed-in users can save or remove materials, and I updated My Home to display their real bookmarks from the database. I also replaced the Profile page’s sample information with the user’s real email, role, uploads, and ratings while protecting the Profile pages from signed-out visitors. Finally, I added course-page filters for semester, instructor, and material type, along with sorting by rating.

<img class="img-fluid rounded" src="../img/materialRatingPage.png" alt="Course page with material filters, ratings, and bookmarks">

*The course page allows students to filter materials by instructor, type, and semester while also viewing ratings and bookmarking resources.*

## Problems and Challenges

One of my biggest challenges was understanding how many files could be connected to one feature. For example, bookmarks required changes to the Prisma schema, server actions, course page, My Home, and Playwright tests. I also ran into Prisma and TypeScript errors, such as duplicate fields and an incorrectly formatted relation, which I fixed by reading the errors and running npx prisma format.

Testing and teamwork created additional challenges. Some Playwright tests behaved differently across browsers, and certain locators matched multiple elements. I also had to be careful when editing shared files that my teammates might be working on. This taught me to pull the latest changes, work in my own branch, test everything, and review conflicts carefully before merging.

## What I Learned

This project taught me that software engineering involves more than making a website look good or getting code to work on my computer. A complete feature needs clear requirements, organized code, database support, testing, documentation, and server-side security. I also learned that the server should not automatically trust information from a form. User identities and permissions should be checked through the signed-in session because hiding a button does not prevent someone from sending a request directly.

I also learned the importance of database migrations and teamwork. Local and deployed databases must receive the correct migrations, so I needed to check which database a command targeted before running it. GitHub issues helped us divide large features, while branches and pull requests allowed us to safely develop and review changes. Most importantly, I learned that something working locally does not guarantee that it will work for my teammates or on the deployed website.

## What I Would Do With More Time

If I had more time, I would continue improving the instructor system by allowing verified instructors to manage more information about the courses they teach. I would also improve the Profile page by allowing users to safely update more of their information and manage their own uploads.

I would add more notifications so users receive clearer feedback when they bookmark a material, submit a report, upload a resource, or request instructor access. I would also continue improving accessibility, mobile layouts, and Playwright coverage so the application works consistently for more users and browsers.

## Links

- Project home page and documentation: [manoa-notes-exchange.github.io](https://manoa-notes-exchange.github.io/)
- Source code: [github.com/manoa-notes-exchange](https://github.com/manoa-notes-exchange)
- Live application: [manoa-notes-exchange.vercel.app](https://manoa-notes-exchange.vercel.app/)

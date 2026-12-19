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

<img class="img-fluid" src="../img/lispPicture2.png">

*The Manoa Notes Exchange home page with our custom navigation bar, logo, and Hawaiʻi-inspired design.*

## Technologies We Used

Our group developed Manoa Notes Exchange using Next.js, TypeScript, React, and React Bootstrap. We used Prisma to communicate with a PostgreSQL database, Auth.js to manage user sessions, and Playwright to test the application in Chromium, Firefox, and WebKit. The application was deployed through Vercel, and the live database was hosted through Neon.

Before this project, I had mostly worked on smaller assignments where the code was contained in only a few files. Manoa Notes Exchange was different because every feature could involve a page, component, server action, database query, Prisma model, and automated test. This helped me understand how the front end and back end of an application work together.

## My Contributions

One of my biggest contributions was helping give Manoa Notes Exchange its own visual identity. I worked on the navbar and footer and used our green color theme with a hibiscus background. I also added white text with shadows and outlines so it could still be read clearly over the background image. I helped create and add our circular favicon and logo so the website did not look like the original class template.

I also worked on making the account pages match the rest of our website. This included the Sign In, Sign Up, Change Password, Sign Out, Not Found, and Not Authorized pages. I changed the layouts so the forms worked better on phones, fixed wording and spacing problems, updated the buttons, and helped display an error when someone entered the wrong email or password. These changes were small compared to some of the database features, but they were important because these are some of the first pages a new user sees.

## Problems and Challenges

One of my biggest challenges was understanding how many files could be connected to one feature. For example, adding bookmarks required changes to the Prisma schema, a migration, a server action, the course-page button, My Home, and the Playwright tests. If one part was missing, the feature would not fully work.

I also ran into several Prisma and TypeScript errors. At one point, I accidentally defined `uploaderId` and `uploader` twice in the Material model and incorrectly formatted a Prisma relation. Prisma would not format the schema until those problems were fixed. I had to carefully read the error message, remove the duplicate fields, correct the relation, and run `npx prisma format` again.

Testing was another challenge. Some Playwright tests passed in one browser but failed in another, and some locators matched more than one element. For example, `getByLabel('Instructor')` matched both the instructor dropdown and the new instructor name input. I had to make the locator more specific and run the tests again in Chromium, Firefox, and WebKit.

Working in a group also meant that I had to be careful when changing shared files such as `dbActions.ts`, `schema.prisma`, and `AdminDashboard.tsx`. Another team member could be working on the same file for a different issue. I learned to pull the latest changes, keep my work inside my own branch, review the differences, and resolve conflicts carefully before merging.

## What I Learned

This project helped me understand that software engineering involves much more than making a website look good or writing code that works on my computer. A full feature needs a clear requirement, an organized implementation, server-side security checks, database support, testing, and documentation.

I learned that the server should not automatically trust information sent by a form. For example, the uploader’s identity should come from the signed-in session instead of an ID submitted through the browser. Permissions should also be checked on the server because hiding a button does not prevent someone from sending a request directly.

I also learned how important database migrations are. Changing `schema.prisma` changes what the application expects the database to contain, but it does not automatically update every database. The local and deployed databases both need the correct migration. This taught me to check which database a command is targeting before running it, especially when using Prisma migration or reset commands.

Another important lesson was how to work on a shared project. GitHub issues helped us divide large features into smaller tasks, branches allowed us to work without immediately affecting the main project, and pull requests gave us a chance to review the changes before merging. Something working in my local environment did not always mean that it would work for my teammates, in a fresh database, or on the deployed website.

## What I Would Do Differently

If I worked on this project again, I would spend more time planning how a feature connects to the rest of the application before I started writing code. There were times when I focused on the component first and later realized that the feature also needed a database migration, server action, permission check, or test.

I would also test features earlier instead of waiting until most of the implementation was finished. Testing each smaller step would make it easier to identify which change caused an error. I would also communicate with my teammates earlier whenever an issue involved files that several people were editing.

## What I Would Do With More Time

If I had more time, I would continue improving the instructor system by allowing verified instructors to manage more information about the courses they teach. I would also improve the Profile page by allowing users to safely update more of their information and manage their own uploads.

I would add more notifications so users receive clearer feedback when they bookmark a material, submit a report, upload a resource, or request instructor access. I would also continue improving accessibility, mobile layouts, and Playwright coverage so the application works consistently for more users and browsers.

## Links

- Project home page and documentation: [manoa-notes-exchange.github.io](https://manoa-notes-exchange.github.io/)
- Source code: [github.com/manoa-notes-exchange](https://github.com/manoa-notes-exchange)
- Live application: [manoa-notes-exchange.vercel.app](https://manoa-notes-exchange.vercel.app/)

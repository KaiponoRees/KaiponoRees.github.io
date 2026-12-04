---
layout: essay
type: essay
title: "Patterns That Keep Software Afloat"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: ture
labels:
  - Design Patterns
  - Software Engineering
  - Next.js
  - Manoa Notes Exchange
  - GitHub Desktop
---

<img width="750px" class="rounded float-start pe-4" src="../img/types_of_patterns.png">

When getting into software engineering, I thought the term “design patterns” meant the visual design of a website, like its colors, fonts, layout, navbar, and footer. Then, when I started working on Manoa Notes Exchange, I thought a design pattern was something like making sure to use the same shade of green throughout the website or making sure every page follows the same theme. But as I continued working on this final project, I learned that design patterns are used to describe common ways of organizing code and solving problems that past developers have experienced while working in a group or on a big project.

When thinking about design patterns, it reminds me of building a waʻa, or in English, a canoe. When building a waʻa for the first time, you could try figuring out how to carve the wood or which piece goes where and hope that it will float. But the ancestors who built these canoes have already learned the most efficient way possible to make the wa’a. They understand where to hull, knows what the ʻiako, and ama purposes is, and how different parts come together.  They already faced their own challenges while making it, and we can use what they learn to improve how we make a wa’a next time. The builder can still make the final decisions about the design, but they do not need to relearn or discover every solution from the beginning. Software developers do something similar with design patterns. Instead of solving every programming problem from the beginning, they can use existing approaches that have already worked in other projects. Then use them to improve the flow of their own project. A design pattern is not a complete plan or a piece of code that can be copied into every software development assignment. It is more like a blueprint or guide that explains how different parts of a project should be organized and communicate with each other.

## Finding Patterns in Our Own Project

Initially, I did not realize that my groupmates and I were already using design patterns while working on Manoa Notes Exchange. I expected to see different outlines or a formal way of doing things. But once I started looking at how our project was organized, I realized that React, Next.js, Prisma, and Auth.js already encouraged us to use these ideas. Our project, Manoa Notes Exchange, is a website that allows UH Mānoa students to find and share study materials for their different courses that they're in. Users can search for courses, upload material, bookmark resources, save courses, report content, and rate it. Administrators have additional controls for managing users, courses, semester offerings, and reported materials. All of these features could have been written inside a few very large files, but that would make the application difficult to understand, hard to change, and frustrating to use while working in a group. As we added more pages and features, we needed ways to keep our code organized. The patterns used in the project, like making different issues that we assigned ourselves, helped us separate responsibilities instead of allowing everything to become connected in one large subsection of code.

## Building the Website From Components

The main pattern I saw the most while working on our project is the Component pattern. React applications are created by separating a website into smaller reusable components that can be called later in other pages. For example, instead of writing the same navigation bar, footer, form, or card on every single page, which would cause a lot of confusion and a lot of coding headaches, all we have to do is create the component once and then reuse it wherever it is needed.

For example, our Navbar.tsx, which is what I worked on the most, is a component that controls our site's navigation links at the top of the website. It also displays links such as My Home, Search Courses, and Upload when a user is signed in. If the signed-in user is an administrator, the component also displays the Admin link. Our Navbar also has our site logo and design backdrop that makes our site more interesting.

Here is a dumbed-down example of this:

```html
{currentUser && (
  <>
    <Nav.Link href="/home">My Home</Nav.Link>
    <Nav.Link href="/search">Search Courses</Nav.Link>
    <Nav.Link href="/upload">Upload</Nav.Link>
  </>
)}

{currentUser && role === 'ADMIN' && (
  <Nav.Link href="/admin">Admin</Nav.Link>
)}
```

This component can be shown on every page through the main application layout. If we want to change the name of a link or add a new page, we can update the navbar in one place instead of having to search through every page of the website.

Also, our Footer.tsx follows the same pattern as the Navbar.tsx. We created one footer component containing the project description, course links, upload link, privacy link, project home page, and GitHub organization. Before using reusable components, I was trying to make sure to repeat the same HTML on multiple pages. This caused a lot of problems in the past because I would update one copy and forget to update the others, or I would be rushing to add my HTML on each page and then forget to save it on each page, which caused me to have to redo it again because it didnt save. The Component pattern helped prevent this problem and made our website more consistent.

## Sharing One Database Connection

Another pattern in Manoa Notes Exchange is the Singleton pattern. A Singleton is used when an application should have one shared instance of something instead of creating a new copy every time it is needed. Our project uses Prisma to communicate with the PostgreSQL database. The Prisma setup creates and exports one configured client:

```html
const adapter = new PrismaPg({ connectionString });
const prisma = new PrismaClient({ adapter });

export { prisma };
```

Other files can import this Prisma client when they need access to users, courses, materials, instructors, bookmarks, or semester offerings. Without this shared setup, every file could create its own Prisma client and database connection. That would repeat configuration code and could create more connections than the application needs. By placing the setup in one file, the project has one consistent way to communicate with the database.

The Singleton pattern is helpful in this situation, but I also learned that it should not be used for everything. A database client makes sense as a shared resource. Information that belongs to an individual user, form, or page should not automatically become one global object. The pattern is useful when it solves a specific problem, not just because a developer knows its name.

## Hiding Complicated Steps Behind Server Actions

The server actions in dbActions.ts remind me of the Facade pattern. A facade provides a simpler way to access a more complicated system. The user of the facade does not need to understand every internal step as long as they know how to use its public function.

For example, when someone uploads course material, the form calls our addMaterial server action. Behind the action, several things have to happen. The application must check whether the user is signed in, validate the form, find the user in the database, verify the selected course offering, and create the material. The form does not perform all of these operations itself; it sends the information to one function and receives either a successful result or an error message, which makes it super helpful when troubleshooting:

```html
  export type AddMaterialResult =
  | { ok: true }
  | { ok: false; message: string };
```

This made our form code easier to follow because it did not need to contain authentication, validation, and database code all in the same file. It also improved security because important checks happen on the server instead of us just trusting the information sent by the browser. We use a similar approach for actions such as creating users, adding course offerings, changing passwords, and bookmarking materials. The server actions give the rest of our application a simpler way to go through these different processes.

## Keeping Different Responsibilities Separate

Manoa Notes Exchange also follows a layered structure that our team took when working on past assignments; our pages and components handle what the user sees while our server actions handle application behavior and database changes. Prisma handles stored data, while Auth.js manages authentication and session information. This structure shares ideas with Model-View-Controller, even though a Next.js project does not follow traditional Model-View-Controller (MVC) exactly. Prisma models represent the application’s stored information. React components act as the view, and server actions perform some of the work normally associated with controllers.

Separating these responsibilities made the project easier for our team to work on because it cleaned up our code and also gave us a better flow on how to code during the rest of our assignment. A person changing the appearance of a course card should not need to rewrite the database model. Someone changing a database query should not need to redesign the entire page. The layers still communicate with one another, but each part has a more specific responsibility. I also learned that we should not force a pattern into the project just so we can say we used it. A design pattern should solve an actual problem. Giving every file the name of a pattern would not automatically make the code organized. The pattern only becomes useful when its structure helps developers understand, reuse, or change the application.

## Why Choosing the Right Patterns Matters

Design patterns give developers a shared way of doing things and also help reduce repeated code, especially when multiple people are working on the same project at the same time. During the development of Manoa Notes Exchange, my group members worked on authentication, database tables, course pages, upload forms, bookmarks, and administrative features. Using reusable components and separating responsibilities made it easier to combine our work. Instead of rewriting the navbar and footer on every page, we reused their components. We also imported one shared Prisma client instead of creating a new database connection in every file, while server actions handled authentication, validation, and database operations outside of our forms.

However, learning the names of patterns such as Singleton, Facade, and Component is not a requirement or enough. Developers also need to understand what problem each pattern solves and whether it is appropriate for their project or not. Using too many layers can make a small application way more confusing, while turning everything into a Singleton can create global state that is difficult to test. Similar to Bootstrap, design patterns should be treated as useful tools rather than something that you have to follow.

Working on Manoa Notes Exchange showed me that design patterns are not only ideas found in textbooks. We used them in a real project, even when we did not immediately recognize their names. Components helped us reuse interface elements, the Singleton pattern gave us one Prisma client, server actions acted as facades, and React state followed ideas from the Observer pattern. These patterns were useful because they solved actual problems in our project, not simply because I knew their names.

## Conclusion

When I first learned about design patterns, I thought they were pieces of code that developers copied into their projects, but I now understand that they are proven approaches for organizing software and solving common problems. In Manoa Notes Exchange, the Component pattern organized our navbar, footer, forms, and cards; the Singleton pattern gave us a shared Prisma client; server actions acted as Facades. Similar to building a waʻa, each part of the application has its own purpose but must connect correctly with the others. Design patterns did not build the project for us, but they gave us useful starting points and helped me better understand and explain how our code works.

## AI Use
I used Grammarly to review my spelling, formatting, grammar, and sentence structure to ensure that my essay was cohesive, organized, and easy to read. It also helped me identify spelling errors and improve the flow between my ideas while still having my own voice in my writing style.

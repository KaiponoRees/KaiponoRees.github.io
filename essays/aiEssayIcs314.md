---
layout: essay
type: essay
title: "AI as a Teammate, Not the Driver"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: false
labels:
  - Artificial Intelligence
  - Software Engineering
  - ICS 314
  - ChatGPT
  - Github Co-Pilot
---

## I. Introduction

For me, artificial intelligence has become a huge part of my education, especially in this software engineering class. AI tools have helped me understand code, find errors, come up with tests, organize project requirements, and figure out possible ways to approach assignments and projects. This has been especially helpful when I get stuck on one small error that prevents the rest of my project or WOD from working. Instead of spending hours stuck in the same place, AI can help point me in the right direction so I can continue working on the larger task. However, I have also learned that getting a working answer from AI does not always mean that I understand why the answer works or that I could recreate it by myself.

Throughout ICS 314, my main AI tool was ChatGPT, but I also used Claude and GitHub Copilot when ChatGPT didn't fully answer questions or troubleshoot inquiries. I mostly used it to troubleshoot errors, break large assignments into smaller steps, explain unfamiliar code, and review writing. For example, when I encountered an error while working with TypeScript, I used AI to help understand the issue, then checked its suggestion against the assignment requirements and ran the code. I found it especially useful while working with TypeScript, Next.js, Prisma, React, Jest, and Playwright. However, I still needed to compare its answers with the assignment requirements, place the changes in the correct files, run the code, and fix suggestions that didn't work. My experience showed me that AI works best as a teammate or tutor, not as the person controlling the entire project.

## II. Personal Experience with AI

### 1. Experience quizzes

During the experience quizzes, I mostly used AI when I ran into errors that prevented me from completing the main task or moving to the next step. For example, during the unit-testing exercises, I wrote Jest tests for isPalindrome and a BankAccount class. But when I did this, Jest showed a lot of TypeScript errors. So I asked ChatGPT, “Why do describe, test, and expect have red lines underneath them in my TypeScript test file, and how can I fix it?”

I did this so ChatGPT could explain to me what the problem is and steps or actions I could take to fix it, just so I'm actually able to learn how to do it other than letting ChatGPT just do it for me. When I asked it this, it said that the problem could be related to missing Jest types or my TypeScript configuration. This helped me identify the files I need to look at and fix, like the package.json, jest.config.js, and tsconfig.json. This helped me actually pinpoint what I needed to look at and work on, rather than just mindlessly trying to troubleshoot through the whole thing and hopefully find what was wrong. AI was super helpful when dealing with these problems because it helped me get past setup issues and return to the actual lesson. However, I still had to look through the possible fixes and understand why some suggestions worked while others did not. During these quizzes, I had to examine my configuration files, try each suggestion, and test everything myself to make sure the problem was actually fixed.

### 2. Practice quizzes

For practice quizzes or WODs, I first tried to go through the whole quiz by myself before asking AI for help, which helped me understand what I'm getting stuck on and try to figure out my own way of fixing the problem I'm running into. I feel like the main purpose of a practice quiz is to figure out what I understand and what I still need to work on before taking the real quiz on Wednesday. So if I immediately just relied on ChatGPT for the answer, then it would be doing me a disservice when I had to do the real quiz next class. But when I did get stuck, an example of what I would ask is something like, “Can you explain why this TypeScript function returns this result without rewriting the entire function for me?” This was a question I used a lot because I wanted ChatGPT to help me understand my code instead of just doing it for me, because when you do that, you essentially learn nothing. When it gave me its explanation, it allowed me to compare how it was thinking to how I was thinking and helped me learn where my understanding was wrong.

This was helpful, but there was also a downside because once ChatGPT explained the answer, the problem seemed way easier than it actually was. In return, this made me feel like I understood the topic even though I might not be able to solve it again without assistance. Because of this, I always tried to attempt the practice problems on my own before using AI, or when it was over, I would use AI to help me understand how I should've been thinking about the problem, which really helped me when I had to do the real quiz next class.

### 3. Quizzes

For graded quizzes, I did not use AI to generate my answers, but sometimes GitHub Copilot would help me fix errors that I had in my code. But the reason I didn't want to use ChatGPT or Claude during these quizzes is that I wanted my quiz results to represent what I was able to do by myself and how I learned from the practice quizzes. So if I just relied on ChatGPT throughout the quiz, it would not help me identify which topics I understood and which ones I needed to go over later. I did use AI after a quiz to either go over concepts that I was still confused about or find out if the way I did it was actually correct. For example, I asked, “Can you explain from my code what I did correctly and how I could better improve for the next coding assignments?” ChatGPT reviewed the code that I used and explained which parts of my code were correct, what could have been written better, and where I made unnecessary mistakes. It also showed me different ways I could approach a similar problem in the future. This really helped me review my work after the quiz without just letting AI do the quiz for me. By using AI this way, I was able to learn from the mistakes I made and increase my knowledge for future assignments instead of only focusing on whether the answer I put was correct.

### 4. Essays

While working on essays, I used AI as a brainstorming and editing tool, which helped me get started on writing the essay. For my design-pattern essay, I first wrote to ChatGPT about examples or experiences from working with my group in Manoa Notes Exchange, while also including our reusable React components, shared Prisma client, and server actions. Then, after writing my own thoughts to help ChatGPT understand what I was going through, I asked ChatGPT questions like, “Can you help me make this paragraph shorter while also highlighting my own examples from Manoa Notes Exchange?”

This was helpful for getting a base for what I should write, but I mainly used AI to improve my grammar and how to properly format my essay. However, some of the first revisions did not sound like me at all because of this; I still had to rewrite parts of the essay and make sure the examples actually came from my own experience. AI was helpful for improving the format of my writing, but it could not create my personal experiences that I dealt with. I found that the essay sounded better when I wrote my ideas first and then used ChatGPT to help improve my writing. This allowed the essays that I made to still be my own thoughts and writing instead of becoming a fully AI-generated response.

### 5. Final project

The final project was where I used AI the most because Manoa Notes Exchange contained a lot of different features that connected. For example, while adding the Instructor role, I asked ChatGPT, “What else do I need to do for this issue after adding INSTRUCTOR to the Prisma Role enum?” ChatGPT helped me turn the issue’s requirements into a checklist that included the database migration, server-side role checks, Admin Users tab, instructor records, course-page badge, and Playwright tests. I also asked it to only give me one step at a time so I could complete and understand each part before moving on. Another thing AI helped me with is understanding how my groupmates wrote their code, which helped me incorporate my own code when working on issues that relied on theirs.

AI was also helpful when Prisma rejected my schema. I had accidentally defined uploaderId and uploader twice and incorrectly formatted one of my relations. I gave ChatGPT the whole error and my Prisma model. It pointed out which fields were duplicated and showed me how the relation needed to be formatted. I still had to make the corrections, run npx prisma format, and confirm that the schema worked.

### 6. Learning a concept or tutorial

I also used AI when I needed help understanding a concept that I had never seen before or was still confused about. An example of this was when I was working on the Model-View-Controller, or MVC. I asked ChatGPT, “What does MVC mean, and how does it connect to our Next.js project?” It explained that Prisma models handle the data, and React components are similar to the view the user sees. It also explained that our project does not follow MVC exactly, but it uses some of the same ideas. Connecting MVC to Manoa Notes Exchange made it much easier for me to understand the definition. But I still had to look through our code and course material because AI usually makes a concept sound simpler than it actually is. AI was really helpful with putting different concepts or tutorials in this course into demonstrations or examples for me to be able to visualize and make it easier for me to learn.

### 7. Answering a question in class or in Discord

I did not answer technical questions in Discord very often because I did not want to give another student information that I had not confirmed was correct. If I was preparing an explanation, I sometimes used AI to check my understanding before responding. But usually another classmate answered the question before I got to it, so I rarely used AI for this topic.

### 8. Asking or answering a smart question

Although I did not post any smart questions to Discord or Stack Overflow, AI helped me understand what information should be included in a smart question. Earlier in the semester, in my essay about smart questions, I talked about how I've asked, “Why does this not work?” The problem with asking something that simple is that it does not give the other person enough information to understand what I am trying to do.

So, during this semester, I used ChatGPT to demonstrate what I've learned from doing the smart questions essay. For example, I asked ChatGPT, “This Playwright locator resolves to two elements. Can you explain why and show me the smallest change needed to fix the test?” Adding this information gave ChatGPT more information and helped with getting better answers from it. It also forced me to fully understand the problem before asking AI for help. This is because, while gathering the code and error messages for my prompt, I was able to ask a smart question that sometimes helped me understand how to fix the error. Learning how to provide this kind of context will also help me when asking an instructor, classmate, or another developer for help.

### 9. Coding example

A coding example that I have is from the final project and working on the course-page filters issue. I asked ChatGPT, “Can you show me a simple TypeScript example of filtering an array by semester, instructor, and type?” This question showed me how to use different filter conditions and empty filters to display everything again. This helped me understand it better before adding my own code to the CourseDetail.tsx. This was helpful because it didn't give me a full answer, so I could not simply copy and paste the example directly because I still had to match the project's property names, connect the filters to the dropdowns, and run my own test to make sure everything worked together.

### 10. Explaining code

AI was a big help when I needed to understand code from either a class template, another group member, or an issue of the project I had not worked on before. For example, I asked ChatGPT, “Can you explain what this code does step by step and why it uses upsert?” It explained that an upsert uses an existing database record when it is found and creates one when it does not exist. This helped me understand my group mates' seed script, instructor records, and semester offerings without creating duplicate information.

### 11. Writing code

During this course, I used AI frequently, especially on the final project, to help me draft parts of my code, but I used the code that it generated as a starting point or mock-up, not just making AI do the assignment or project for me. An example of this is for the bookmark feature: I asked ChatGPT to help create a toggleBookmark server action that added or removed a bookmark. And even though the code was great, I still had to create the Prisma Bookmark model and migration, connect the button to the course page, display bookmarks on My Home, handle signed-out users, and write a Playwright test. The generated code also did not always match our project’s names or structure, so I had to make adjustments and test how it worked with the rest of the application.

### 12. Documenting code

I used AI to help me improve comments and documentation when I understood the code but needed a better way of explaining it. For example, I asked ChatGPT, “Can you write a short comment explaining that uploaderId comes from the signed-in session and never from the form?” This explained an important security topic because accepting the ID from the form could allow someone to use another user account to upload material when they really didn't. But in doing this, AI would sometimes create comments that were way too long or just repeated what was actually needed. So in return, I still had to shorten them and decide which comments would actually help my other groupmates understand what the problem is and different ways they can go about fixing it.

### 13. Quality assurance

Quality assurance was one of the most useful ways I used AI during ICS 314. Whenever I received an ESLint, TypeScript, Prisma, Jest, or Playwright error that I did not understand, I would provide the complete message and ask ChatGPT to explain it.

For example, one of our Playwright tests failed because getByLabel('Instructor') resolved to two elements. I asked ChatGPT to explain the strict-mode violation. It suggested using a more specific locator, such as:

```html
  adminPage.getByLabel('Instructor', { exact: true })
```

I then changed the test and ran it again in Chromium, Firefox, and WebKit to make sure the issue was actually fixed. In another situation, TypeScript warned me that updatedAt was defined but never used. ChatGPT helped me identify where the variable came from, but I still had to decide whether I should remove it or whether I had forgotten to display it.

AI was helpful because it translated complicated error messages into explanations that were easier for me to understand. However, it sometimes focused only on making the error disappear. I still had to understand why the error happened and make sure the fix did not create another problem somewhere else.

### 14. Other uses in ICS 314 not listed

Another major way I used AI was for project planning. Some of our GitHub issues included database changes, interface requirements, security checks, and Playwright tests all in the same issue, which could become overwhelming. Because of this, I asked ChatGPT, “Starting from the fourth step, tell me what I need to add, and only give me the next step when I ask.” Working through one step at a time helped me understand each change and made it easier to identify the cause of an error instead of changing several files at once.

I also used AI during the email-validation unit-testing activity. The first version accepted a dollar sign when it should not have, while my next correction became too strict and rejected valid characters such as plus signs, apostrophes, and exclamation points. The instructor tests helped me identify these mistakes and improve the function. This experience showed me that AI can provide code that looks correct while still misunderstanding the requirements. AI gave me a useful starting point, but the Jest tests were what actually proved whether the implementation worked correctly.

## Impact on Learning and Understanding

The biggest impact of AI on my learning in ICS 314 was primarily positive, but it depended on how I used it and the questions I used to ask AI. AI was a big help in allowing me to ask questions immediately when I became confused instead of asking someone else and waiting for their response, and it helped prevent small errors in my code from affecting my progress. It also gave me exposure to features that I definitely couldn't have completed as quickly on my own, like Prisma relationships, server actions, authentication checks, and Playwright tests. AI made it easier for me to move past something before completely understanding it. There were many times when a solution AI gave me would work, but I know that I'm not learning anything from it and that I would not have been able to do this code again without its help. 

So the most useful process for me to actually learn was when I first attempted the problem, asked a smart question, looked at the code as a suggestion, and tested the result while also making my own changes and tweaks. The email-validation assignment was a great example of this because AI did help create the starting implementation, but the failed instructor tests showed exactly where its assumptions were wrong. So making sure to focus on and fix those failures helped me understand the rules better than simply receiving a correct solution would have.

## IV. Practical Applications

Outside ICS 314, I have used AI in other math/CompSci courses and personal projects for ROTC as well. In my computer graphics work, AI helped me understand particle systems, animation timing, and how to structure my scenes to give the viewer the best experience. I still had to run the animation, look at what was happening, and adjust the values and keyframes myself because the AI could not perfectly show how the final scene would look. AI has also helped me with math courses in the past by explaining topics for me in bite-sized pieces, giving me practice questions with answers, and practice exams, which greatly helped me pass my math courses.

My experience in ICS 314 also made me more careful when using AI suggestions in real projects. Unlike a small practice problem, changing a database, authentication system, or deployed website can affect my groupmates' code and affect the whole project. I learned to read and understand commands before running them, especially the ones that involved Prisma migrations or database resets. AI really did help point me in the right direction, but it also made me understand that I am still responsible for checking its suggestions and understanding how they could affect the rest of the project.

## V. Challenges and Opportunities

The main challenge I encountered with AI is that it could give an answer that was incomplete or even incorrect sometimes. There were times when it provided outdated syntax, renamed fields, affected the format of an entire file, or made suggestions that did not match the code that we had in our project. Also, in a long conversation, it could forget an earlier requirement that I said about it which affected the answer that it would give me so sometimes I would have to troubleshoot my own AI.

Another challenge was knowing when to stop asking AI and attempt the problem myself. AI is convenient because it responds immediately and does not become frustrated if I ask the same question several times. However, always choosing the easiest route could prevent me from developing the patience needed for debugging and reading documentation.

There are still many opportunities for AI in software engineering education. AI can explain compiler errors, generate small examples, compare two solutions, and help students identify edge cases. Activities where students test and correct AI-generated code may be especially valuable. These activities teach students that generated code must still be reviewed and verified.

## VI. Comparative Analysis

Traditional learning methods and AI-enhanced learning provide different benefits. Lectures, readings, practice exercises, classmates, and instructors provide structure. They introduce concepts in an intentional order and explain why those concepts matter. Working through a problem independently also makes it easier to identify what I actually understand. AI offers immediate assistance; I can request a smaller example, ask for a simpler explanation, or provide my exact error message. This can make difficult material more approachable and stop my own frustration from affecting my progress.

Yet, completing an assignment with AI does not automatically lead to better knowledge or a better understanding of an assignment. Some of the concepts I remember best are the ones I struggled through, tested, and corrected myself. For me, the most effective approach was to combine both methods: learn the main concepts from the course, attempt the work independently, and then use AI to understand specific problems.

## VII. Future Considerations

I expect AI to become a normal software engineering tool, similar to documentation, search engines, debuggers, and code completion. Future AI tools will probably understand larger projects, identify how files depend on each other, and generate more accurate tests. Software engineering courses will need to teach students how to use these tools responsibly. Students should learn how to write focused prompts, protect private information, verify generated code, and explain their final implementation. They should also understand that agreement between multiple AI tools does not prove that an answer is correct. Future assignments could ask students to compare an independently written solution with an AI-generated solution, test both versions, and explain their differences. This would allow students to practice using AI while still developing the ability to evaluate its output and learn their own way to write code.

## VIII. Conclusion

My experience in ICS 314 showed me that AI is most helpful when I use it as a teammate, tutor, or debugging assistant instead of letting it control the entire homework assignment or project. ChatGPT helped me organize large issues, understand confusing errors, improve my writing, and look at different ways to solve a problem. However, not every suggestion was correct or matched our existing code. Even after receiving an answer, I still had to read through it, compare it with the requirements, put it in the correct file, run the tests, and fix anything that did not work. This taught me that getting the code to work is important, but understanding why it works and verifying it myself are just as important.

For future software engineering courses, I think students should still be allowed to use AI as long as they are honest about how they use it and can explain their final work. Testing, understanding the code, and trying problems independently should continue to be important parts of the course. I plan to keep using AI because it can point me in the right direction when I get stuck, but I also want to become more confident in solving problems and making technical decisions on my own. AI can help me move forward, but I am still responsible for understanding what I am building and where I am going.

## Use of AI
Used Grammarly to check my spelling, format, and grammar to ensure I write a cohesive and easy-to-read essay. Also, I used ChatGPT to ensure that my paragraphs were formatted correctly.

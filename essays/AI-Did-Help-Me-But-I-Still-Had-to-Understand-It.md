---
layout: essay
type: essay
title: "AI Helped Me Build It, But I Still Had to Understand It"
date: 2026-12-15
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - ICS 314
  - Reflection
---

<img width="800" alt="Illustration of a college student working on code with an AI assistant and a campus study spot map" src="../images/ics314-ai-reflection.png" />

# AI Helped Me Build It, But I Still Had to Understand It

### My Experience Using AI Throughout ICS 314

---

## I. Introduction: AI Was Helpful, but It Wasn't Magic

At the beginning of ICS 314, I mostly thought of AI as something I could ask when I got stuck on a programming problem. By the end of the semester, I was using it in a lot more ways. Sometimes it explained TypeScript to me. Other times it helped me debug an error, plan out a feature, or come up with a starting point for a technical essay.

The main AI tool I used for class was **ChatGPT by OpenAI**. I also explored **Claude by Anthropic** for an automation idea outside class, which made me think more about how AI tools actually interact with software. I didn't use AI as a replacement for attending class, working on assignments, or making decisions with my team. I did use it to help with the production of some of my code, including suggesting and writing draft sections that I had to look over, adapt, and test.

I think that difference matters. Saying I never used AI-generated code would not describe my experience accurately, but saying AI did everything for me would not be accurate either. I was still the person dealing with the project, following the requirements, working through problems, and figuring out what to do when something didn't work.

---

## II. Personal Experience with AI in ICS 314

### 1. Experience Quizzes

For the experience assignments and WOD-style exercises, I used ChatGPT when the instructions or expected output were confusing. We worked with things like Jamba Juice, Surf Scoring, Wind Chill, and later the Digits assignments. A representative question I would ask was, *"Can you explain what this TypeScript function is supposed to do, and show me where my result is different from the instructions?"*

It was useful because an explanation could help me get unstuck without searching through a bunch of unrelated examples. The downside was that AI sometimes jumped straight to a complete solution. I had to make sure I wasn't skipping the part where I understood why the code worked.

### 2. Practice Quizzes

For practice, I found AI most helpful when I treated it like another way to review a topic instead of an answer key. For example, a useful prompt was, *"Give me a few new practice questions about TypeScript arrays and functions, and explain why each answer is right or wrong."* I could also ask it to make a similar problem after I finished one.

The advantage was getting more examples without waiting for another worksheet. The drawback was that an AI-generated practice question could be easier, harder, or worded differently from what we actually learned in class. I still needed to compare it with our course materials.

### 3. Quizzes

For actual quizzes, I wanted my answers to reflect what I understood, not just what an AI said sounded correct. When I needed help with a quiz topic, I found it more useful to review the concept and the reason behind an answer than to blindly copy a response. For instance, I could ask, *"Why does this JavaScript expression return this value? Explain it step by step."*

This approach took more effort, but it was better preparation for questions where I couldn't depend on AI. One thing I learned was that AI can sound very confident even when it misses a small detail in the question. That is not something I wanted to rely on during an assessment.

### 4. Essays

AI was especially useful when I needed help organizing my writing. For essays on smart questions, Bootstrap, design patterns, and our final project, I asked ChatGPT to help with structure, grammar, and making the writing sound natural. One of my actual follow-up requests was, *"Make it so I can copy and paste it into GitHub code also make it sound more like a student."*

It saved time on formatting the YAML front matter, headings, and Markdown. But the first draft could sometimes sound too formal or generic. I had to check that the examples matched what I actually did and that the reflection sounded like my own experience instead of a textbook answer.

### 5. Final Project

The biggest use of AI for me was probably **Study Spottah**, our final group project for helping UH Mānoa students find places to study, schedule meetings, and check transportation. My main work involved the Transit page and administrator features. I used ChatGPT to help think through TheBus data, Rainbow Shuttle markers, Leaflet maps, Prisma, and the admin dashboard.

A representative prompt was, *"Use this Study Spottah project ZIP, keep the existing features, and update the admin dashboard so I can view, edit, approve, and delete spots."* I also asked very specific questions such as, *"How do I view where the approved spot is on the map?"*

The benefit was that AI could connect ideas across several files and help produce code more quickly. The cost was that **a generated file was not automatically a working feature**. I still had to run the project, check the pages, deal with database settings, and make sure new changes didn't break older ones.

<img width="700" alt="Study Spottah Transit page design preview" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/transit-preview.png" />

*An earlier Transit page preview from our Study Spottah team repository.*

### 6. Learning a Concept or Tutorial

When I was learning React and Next.js, there were moments when I understood what I wanted a page to do but didn't understand why the code had to be written a certain way. One example was learning about client components and the `"use client"` directive. I also needed help understanding how Prisma migrations fit together with the database.

A representative prompt was, *"Explain why this component needs 'use client' and what would happen if I removed it."* This was helpful because the explanation was related to a problem I was actually seeing. The limitation was that explanations weren't always tied to the exact Next.js version we used, so checking the documentation and testing the code still mattered.

### 7. Answering a Question in Class or Discord

I didn't want AI to speak for me in class or in our Discord discussions. If I had a question about something like a GitHub branch or a project bug, I would rather understand the problem before trying to explain it to a classmate or teammate. A useful preparation prompt would be, *"Explain this error in simple terms so I can describe what is happening to my team."*

The benefit of using AI this way is that it can help me find the right vocabulary. The drawback is that a polished explanation can make it seem like I understand something better than I really do. I still have to be able to explain it myself and answer follow-up questions.

### 8. Asking or Answering a Smart Question

For my essay on asking smart questions, I used AI to help organize my comparison of two Stack Overflow posts. One was the question about why a sorted array can be processed faster than an unsorted array, and the other was a much broader question about learning Python according to industry standards.

A representative prompt was, *"Help me compare why one Stack Overflow question is specific and easy to answer while the other is too broad."* AI helped me organize what I noticed, but I still needed to look at the original questions and connect them to the reading. It also reminded me that an AI assistant works better when I give it a clear question and enough context.

### 9. Coding Example

For smaller coding examples, AI helped me see how concepts worked before using them in a bigger assignment. Functional programming was a good example because I had to get comfortable with methods such as `map`, `filter`, and `reduce`.

A representative prompt was, *"Show me the difference between map, filter, and reduce using a short TypeScript array example."* Having a small example was easier to understand than starting with a large component. The problem was that AI sometimes used a different technique from what an assignment required, so I had to pay attention to the instructions instead of copying the first example I saw.

### 10. Explaining Code

I also asked ChatGPT to explain code that I already had, especially when I was working through larger Next.js components. A project might have a component, a server action, a Prisma query, and a route all connected to the same feature. It was easy to lose track of what each part was responsible for.

I used questions like, *"Walk me through this function and explain what happens when the user clicks the button."* That helped me trace the flow instead of treating the code as something mysterious. The downside was that an explanation could sound reasonable while overlooking a problem somewhere else in the project.

### 11. Writing Code

I did use AI to **help produce code**, not just explain code. I asked for draft functions, component updates, and sometimes complete replacement files for exercises or Study Spottah features. For example, I requested changes to `SpotsAdminProfile.tsx` and the dashboard so administrators could manage approved spots.

I don't want to pretend I wrote every single line without assistance. At the same time, AI didn't attend the class or take responsibility for whether the website worked. I had to decide which features we needed, follow the assignment, integrate the results into our project, and work through errors when the generated version wasn't right. The real risk was accepting code before I understood what it was changing.

### 12. Documenting Code

Writing documentation was another place where AI helped. I used it to improve README wording, organize testing instructions, and create notes explaining how to set up and run a project. One example was asking for a README that sounded like a student instead of a formal software manual.

A representative prompt was, *"Write a simple README explaining how to install dependencies and run the tests, using the commands from this project."* It was helpful for making instructions clearer, but I had to check every command. A README that looks nice but tells someone to run the wrong command isn't very useful.

### 13. Quality Assurance

AI was useful for troubleshooting, especially when I ran into errors that weren't obvious to me. One example was the Next.js development server saying it couldn't acquire the `.next/dev/lock` file. I also needed help with Prisma configuration problems and figuring out why some admin or map features weren't behaving the way I expected.

A representative prompt was, *"Here is the error from my VS Code terminal. What does it mean, and what should I try first?"* AI could give me a list of things to check, which saved time. But I learned not to assume a suggested fix was tested just because it was written confidently. I needed to run the app, check TypeScript and ESLint, and test the actual feature myself.

### 14. Other Uses in ICS 314

One other major use was learning how to manage the work around the code. I asked about GitHub branches, what belongs in a ZIP submission, which files not to upload, how to deploy with Vercel, and how to keep environment variables private. I even asked ChatGPT to write a handoff prompt so another AI could understand the current Study Spottah project without starting over.

A representative prompt was, *"What should I include in the project ZIP, and should I leave out node_modules and .next?"* This kind of help was practical because it kept me from wasting time on setup mistakes. Still, AI could only give instructions. I had to make sure I was working in the correct folder and repository.

---

## III. Impact on My Learning and Understanding

I think AI made learning software engineering less intimidating. When I was stuck on an error, I didn't always have to wait until the next class or spend a long time searching without knowing what to look for. I could ask a follow-up question right away and get an explanation using the exact code I was working with.

At the same time, I noticed that getting a working answer quickly isn't the same thing as learning it. Sometimes an AI response looked so complete that I wanted to move on without looking closely. That could come back to hurt me when I needed to fix the code later. I learned more when I asked why something worked, changed it myself, and checked the output.

---

## IV. Practical Applications Outside ICS 314

Outside the class, I also explored an idea for using Claude to help automate part of a work process involving contract information and browser tasks. That made me think about some of the same issues we dealt with in software engineering: reliability, permissions, testing, and what happens when outside information is incorrect.

I was especially interested in keeping a person involved to review the result before anything important was submitted. An AI tool can help with repetitive steps, but giving it too much control creates other risks, including following malicious instructions from a webpage. Working on that idea made the lessons about testing and security from ICS 314 feel much more relevant.

---

## V. Challenges and Opportunities

The biggest issue I ran into was **trusting an answer too quickly**. AI can produce code that looks correct but has a missing import, uses the wrong version of a library, or doesn't work with the existing database. That happened to be especially important for Study Spottah, where changing one feature could affect several different pages.

Another challenge was keeping my own voice in essays. The first draft from AI sometimes sounded more like a formal article than something I would actually say. I had to ask for simpler wording and change parts that didn't match my experience.

I think AI would be more useful in software engineering courses if students were encouraged to show not only the prompt they used, but also **what they checked, what was wrong, and how they fixed it**. That would make AI part of the learning process instead of just a shortcut.

---

## VI. Comparing Traditional Learning with AI

Traditional learning still matters to me because lectures, examples, and assignments give everyone the same foundation. When a professor explains a concept, there is a clear connection to what the course expects us to know. Working with classmates also teaches communication in a way an AI chat can't fully replace.

AI is different because it lets me ask the same question several ways until the explanation makes sense. I can paste an error and get suggestions related to my specific project. That is helpful for staying engaged when I get stuck.

However, I think I remember things better when I actually solve the problem myself. If I only read an AI response and paste the code, I might finish faster without retaining much. The best approach for me is using class materials to learn the topic, AI to help when I'm stuck, and my own testing to confirm I understand it.

---

## VII. The Future of AI in Software Engineering Classes

I think future software engineers will probably use AI as a normal part of development, similar to using documentation, search engines, and code examples today. It can make repetitive work faster and help people start projects that would otherwise feel overwhelming.

But I don't think that means students should stop learning how to code. If anything, understanding the fundamentals might become more important because someone has to recognize when AI produces a bad answer. I would like to see more assignments where students explain why they accepted or rejected AI suggestions, instead of being graded only on whether the finished code runs.

---

## VIII. Conclusion: Using AI Without Skipping the Learning

Looking back at ICS 314, I'm glad I had AI available, especially when I was learning unfamiliar tools or working on Study Spottah. It helped me get started, explain concepts, organize my essays, and produce parts of the code more efficiently.

I also learned that AI isn't a replacement for actually understanding software engineering. A program still needs to run, the data still needs to be correct, and someone still needs to figure out why a feature breaks. For me, **the best use of AI was having it help me make progress while I stayed involved in the decisions, debugging, and learning**.

If I could give one recommendation for future ICS 314 students, it would be to use AI when it helps, but don't treat the first answer as the final answer. Ask questions, test the code, and make sure you can explain what you are submitting.

---

## AI Use

I used ChatGPT by OpenAI to help organize and draft this reflection, improve the wording, and identify examples from my ICS 314 work. I also used ChatGPT during the semester for coding assistance, debugging, explanations, documentation, and project planning. AI helped produce some code and writing, but I reviewed the material and remained responsible for understanding, testing, and completing my coursework. The quoted prompts above are representative examples unless identified as an actual request.

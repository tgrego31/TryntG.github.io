---
layout: essay
type: essay
title: "More Than Just Building a Website"
date: 2026-12-16
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Configuration Management
  - Engineering Ethics
---


<img width="800" alt="Software Engineering Reflection" src="../img/software-engineering-reflection.png" />


# More Than Just Building a Website

### What ICS 314 Taught Me About Software Engineering

---

When I first started ICS 314, I mostly expected to learn how to build better websites. We were working with TypeScript, React, Next.js, and Bootstrap, so I figured most of the class would be about writing code and making pages look nice.

I definitely learned a lot about web development, but after finishing our final project, **Study Spottah**, I realized that was only part of the class. I also had to figure out how to work with a team, manage different versions of our code, and think about whether the features we were building were actually useful and reliable for students.

The three topics that stood out to me the most were **Agile Project Management, Configuration Management, and Ethics in Software Engineering**. I think these are important because they apply to pretty much any software project, not just websites.

---

## A Good Idea Still Needs a Plan

One thing I learned pretty quickly was that having a good idea doesn't automatically mean you know how to build it.

For our final project, our group created Study Spottah, a website that helps UH Mānoa students find places to study, schedule sessions, and check transportation around campus. The idea sounded simple when we first discussed it. But when we started dividing up the work, we had to consider the study spot map, user accounts, database, scheduling system, Transit page, and admin dashboard.

This is where **Agile Project Management** became useful. Agile is an approach to building software in smaller steps, getting feedback, and making changes as the project develops instead of trying to plan every detail perfectly from the beginning.

In ICS 314, we used a more specific approach called **Issue Driven Project Management (IDPM)**. Instead of just saying we were going to finish an entire website, we created GitHub issues for individual tasks. We could estimate how long something would take, assign it to a teammate, and track whether it was finished.

I worked mainly on the Transit page and administrator features. One of my Milestone 3 tasks was changing the Transit stop icons. We estimated that it would take around 20–30 minutes, but our effort report showed that it actually took 70 minutes. What sounded like a quick visual change also involved adjusting the icon size and making sure the markers looked right on the map.

Even though the estimate was off, tracking it helped me understand why some tasks take longer than expected. It also made me realize that testing and fixing small details count as part of the work.

I could see myself using IDPM for something completely different, like a cybersecurity tool or a desktop application. The project would still need tasks, priorities, deadlines, and people responsible for different parts. The GitHub issues wouldn't have to be about website pages. They could be about testing a network scanner, writing documentation, or fixing a security problem.

---

## Keeping Everyone's Code From Becoming a Mess

Another topic I didn't appreciate at first was **Configuration Management**.

Configuration Management is the process of keeping track of a software project's files, versions, settings, dependencies, and changes so that the project stays organized and can be reproduced or updated without losing important work.

At first, I thought using GitHub was mostly just uploading our code somewhere. After working on Study Spottah, I started seeing why version control matters so much when several people are working on the same repository.

If one person updates the database while another person is changing a component, those changes have to work together. Otherwise, something might work on one person's computer but fail for someone else. I ran into situations where I needed to think about which branch I was on, whether changes were synced, and how to get the project running correctly in VS Code.

Environment variables were another good example. Our project needed things like a database connection and authentication settings. Those values shouldn't be copied directly into public source code. We also had Prisma migrations, which help keep database changes organized instead of everyone making random changes to their own version of the database.

The biggest thing I learned was that **working code isn't very useful if nobody else can run it**.

I think Configuration Management matters just as much for things like mobile apps, games, or software used by a company. If a new version causes problems, developers need to know what changed and how to fix or roll it back. Without that organization, even a small project can become difficult to maintain.

---

## Just Because Something Works Doesn't Mean It's Right

The third topic that stood out to me was **Ethics in Software Engineering**. To me, this means thinking about the responsibilities developers have toward the people using their software. It includes things like privacy, security, honesty, accessibility, and making sure a program doesn't create avoidable problems for users.

I started thinking about this more while working on our Transit page. It was easy to focus on getting markers to appear on a Leaflet map. But if a bus stop marker is in the wrong location, it can send a student somewhere they aren't supposed to go. Likewise, there is an important difference between a bus arrival time based on GPS data and one that is only based on a schedule.

A page can look really nice and still give someone misleading information. I learned that we should be clear when information is approximate or not available instead of making it seem more accurate than it really is.

The admin features gave me another example. Students can submit study spots, but that doesn't mean every location should automatically appear on the public map. We needed an approval process, and the server needed to check whether someone was actually an administrator before allowing certain changes.

That is more than just a coding decision. If regular users could approve or delete other people's submissions, the website would become unreliable. We also had to think about privacy when discussing whether scheduled study sessions should be public or private.

These issues aren't limited to websites. A program that handles medical information, financial data, or network security needs the same kind of care, probably even more. Developers have to consider what could happen if their software is wrong or if the wrong person gets access to something.

---

## What Changed About the Way I Think

Before this class, I mostly judged my programming work by whether it ran without errors. If the page loaded and the buttons worked, I felt like I was done.

Now I think about a few more questions. Can another developer understand my code? Can my teammates safely update it? Do we know what still needs to be finished? And can the people using the software actually trust what it tells them?

I still think learning React, TypeScript, and Next.js was valuable. Those are skills I can use to build actual applications. But the bigger lesson from ICS 314 was that programming and software engineering aren't exactly the same thing. Programming is a big part of building something, while software engineering also involves planning, teamwork, testing, organization, and responsibility.

I think that is what I will remember most from Study Spottah. We weren't just trying to make a website look good for a final presentation. We had to work together and make decisions about how the project should function. **The real challenge wasn't just getting code to work. It was building something that other people could work on and actually use.**

---

## AI Use

I used ChatGPT to help organize and draft this reflection, improve the wording, and create the accompanying illustration. The examples about Study Spottah come from our class project and effort report. I am responsible for reviewing the final essay and making sure it reflects what I learned in ICS 314.

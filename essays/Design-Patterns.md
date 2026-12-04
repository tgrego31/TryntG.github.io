---
layout: essay
type: essay
title: "Why Design Patterns Actually Matter"
date: 2026-12-03
published: true
labels:
  - Design Patterns
  - Software Engineering
  - Next.js
  - Study Spottah
---

<img width="700" alt="Study Spottah home page design preview" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/home-preview.png" />

# Why Design Patterns Actually Matter

### What Building Study Spottah Taught Me About Organizing Code

---

When I first started learning how to program, I mostly cared about whether my code worked. If I could get a website to display correctly or make a button do what it was supposed to do, I felt like I had accomplished what I needed.

However, after working on our final project in ICS 314, I started to realize that getting something to work is only one part of software development.

My team has been working on a project called **Study Spottah**, which is a website designed to help students at UH Mānoa find places to study, schedule study sessions, and check transportation options around campus.

At first, the idea seemed pretty simple. We would build a website with a map showing study spots and add some features for students to use.

But as we continued adding more functionality, the project became more complicated. We had to deal with user accounts, databases, maps, external APIs, and administrator features.

This was when I started understanding why design patterns are important.

---

## Learning That Code Needs Structure

Before learning about design patterns, I thought they were basically just rules that programmers were supposed to follow.

I didn't really understand why we needed to learn different ways of organizing code when we could just write functions and components ourselves.

However, design patterns aren't necessarily strict rules. They are common approaches to solving problems that developers encounter repeatedly.

For example, if multiple parts of a website need similar functionality, it would not make much sense to write the same code over and over again. Instead, developers can follow an existing approach that makes their code easier to reuse and maintain.

I think of design patterns almost like having a blueprint for building something. You don't have to follow the exact same blueprint for every project, but it gives you an idea of how different pieces should fit together.

This became more understandable when I started looking at how our Study Spottah project was organized.

---

## Breaking Study Spottah Into Smaller Pieces

One thing I noticed while working on Study Spottah was how useful it was to separate different parts of the website into their own components.

For example, our study spot section allows students to switch between a map view and a list view.

Instead of putting everything into one large file, we have separate components responsible for displaying the map, showing the list, and handling the filters.

In our `SpotsSection.tsx` component, we use the current view to decide which component should appear.

For example, part of our code looks like this:

`view === 'map' ? <StudySpotsMapWrapper spots={filteredSpots} /> : <StudySpotsList spots={filteredSpots} />`

This is an example of **component composition**, which is a common design approach in React.

Although component composition isn't one of the original classic design patterns, it follows the same idea of organizing code into reusable pieces.

I think this is useful because if something goes wrong with the map, we can focus on the map component instead of trying to figure out what is wrong with the entire website.

It also makes teamwork easier. Since multiple people are working on Study Spottah, having everything separated into different files makes it easier for us to work on different features without constantly interfering with each other's code.

<img width="700" alt="Study Spottah transit page design preview" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/transit-preview.png" />

---

## Connecting Our Website to TheBus

One of the more interesting features we worked on was the Transit page.

The idea was to help students find bus stops around UH Mānoa and see when the next bus might arrive. We also wanted to include Rainbow Shuttle stops so students could find transportation around campus.

For TheBus, we needed to connect our website to an external API that provides arrival information.

This introduced a new challenge because the API doesn't necessarily return information in the same format that we want to display on our website.

For example, TheBus API uses `1` to indicate that an arrival time is GPS-estimated and `0` when the arrival is based on the schedule.

A student using our website probably doesn't want to see a random number and figure out what it means.

Instead, our application converts that information into something easier to understand.

In our `arrivals.ts` file, we use logic similar to:

`const isEstimated = String(raw.estimated) === '1';`

The application then uses that result to identify whether an arrival is GPS-estimated or scheduled.

This is where the **Adapter design pattern** comes into play.

The Adapter pattern allows two systems that use different interfaces or formats to work together. In our case, we use an Adapter-style approach to translate information from TheBus API into data that our Transit page can understand.

I think of it almost like translating between two languages. The API has its own way of communicating information, and our website needs to translate that information into something useful for students.

What I like about this approach is that if the API changes in the future, we can focus on updating the code that handles the API instead of having to change the entire Transit page.

---

## Keeping Important Features Separate

<img width="700" alt="Study Spottah administrator dashboard design preview" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/dashboard-preview.png" />

Another thing I learned was the importance of separating what the user sees from what happens behind the scenes.

For example, Study Spottah has an administrator Dashboard where admins can review study spots submitted by students.

When a student reports a new spot, an administrator needs to verify the information, including its latitude and longitude, before approving it.

We don't want anyone to be able to approve spots just by accessing a page or sending a request.

Our project handles this by using server-side functions that check whether the current user has administrator permissions before updating the database.

This follows the principle of **separation of concerns**, which is closely related to layered application architecture.

Instead of putting the database logic directly inside the visual components, we keep responsibilities separated. The page handles what the user interacts with, the server actions validate requests, and Prisma communicates with the database.

At first, I thought separating everything into different files seemed like extra work.

However, I started realizing that it actually makes troubleshooting easier. If an administrator cannot approve a spot, we can check the server action and database logic instead of searching through the entire Dashboard.

I also think this approach is important for security because hiding a button from a regular user does not actually prevent them from trying to perform the same action through other means.

---

## Not Every Problem Needs a Complicated Pattern

Something else I learned is that using more design patterns doesn't automatically make a project better.

Sometimes a simple function is all you need.

For example, our map uses lazy loading so that the Leaflet component only loads in the browser. This is useful because Leaflet depends on browser functionality that isn't available when Next.js renders code on the server.

Although lazy loading isn't the same thing as a traditional design pattern, it is another example of making a design decision to solve a specific problem.

I think the difficult part of software engineering is knowing when to use a certain approach.

If we tried to add a complicated design pattern to every small feature, our project would probably become harder to understand instead of easier.

To me, a good design is one that solves the problem without making everything unnecessarily complicated.

---

## What I Learned from Working on a Real Project

Before ICS 314, I didn't really think about how important it was for code to be understandable to other developers.

Most of my programming assignments were smaller projects that I worked on by myself. I knew where everything was because I was the person who wrote it.

Working on Study Spottah has been a different experience.

Since multiple people are contributing to the same project, we need to make sure our code is organized in a way that other team members can understand and modify.

I think this is one of the biggest reasons design patterns matter in software engineering.

They give developers familiar approaches to solving problems, which can make code easier to maintain and improve.

If I were asked about design patterns during an interview, I would explain that they are reusable solutions to common software design problems. I would also use Study Spottah as an example of how I have seen those ideas applied.

I could discuss how we use React component composition to organize our website, an Adapter-style layer to work with TheBus API, and separation of concerns to keep our administrator features organized and protected.

These examples are more meaningful to me than just memorizing a list of design patterns because I have seen how they relate to a project we are actually building.

Overall, I think the biggest thing I learned is that **good code isn't just about making something work. It's also about making it easier for other people, including your future self, to understand and improve.**

---

## References

- [Study Spottah GitHub Repository](https://github.com/Consonant-Soup/Study-spottah)
- [Refactoring.Guru — Design Patterns](https://refactoring.guru/design-patterns)
- [React Documentation — Passing Props to Components](https://react.dev/learn/passing-props-to-a-component)
- [React Documentation — Composition vs. Inheritance](https://legacy.reactjs.org/docs/composition-vs-inheritance.html)

---

## AI Use

I used ChatGPT to help me research design patterns, review examples from our Study Spottah project, organize my ideas, and draft this essay. I also used it to improve the grammar and flow of my writing. The project examples are based on our team's actual code, and I reviewed the explanations to better understand how design patterns relate to what we have been learning in ICS 314.

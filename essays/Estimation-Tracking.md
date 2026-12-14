---
layout: essay
type: essay
title: "When a 20-Minute Task Turns Into 70 Minutes"
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - Effort Estimation
  - Team Projects
  - Study Spottah
---

<img width="700" alt="Study Spottah Transit page design preview with a campus map and bus stop information" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/transit-preview.png" />

# When a 20-Minute Task Turns Into 70 Minutes

### What Estimating My Work on Study Spottah Taught Me

---

When we first started working on Study Spottah in ICS 314, I thought estimating how long a task would take would be pretty easy. If I was just making a page or changing an icon, I could look at the task and make a reasonable guess.

I learned pretty quickly that it doesn't always work that way.

Our final project, **Study Spottah**, is a website for UH Mānoa students to find study spots, schedule sessions, and check transportation around campus. My main responsibilities were the Transit page and the administrator features. I worked on the Transit mockup, TheBus and Rainbow Shuttle information, admin functionality, and later improvements to the map markers and dashboard.

The biggest surprise for me was how often a task involved more than the one thing written in its issue title. Estimating and tracking our work helped me see that a lot more clearly.

---

## Making a Guess Before Writing the Code

For our project, we used estimate ranges on our issue board, including **20–30 minutes, 40–75 minutes, and 90–120 minutes**. The idea was to choose a range based on how big or complicated we thought the task would be.

For example, putting together the initial Transit page mockup seemed like a medium-sized task. I wasn't connecting live data yet, so I expected most of the work to involve the map, layout, and stop information. We estimated it in the 40–75 minute range, but the recorded work added up to **80 minutes**.

At the beginning, I didn't have much reliable historical data from building a project exactly like this one. Most of my expectations came from the kinds of programming assignments I had worked on before and how complicated each new task looked. As we finished more issues, our own effort report gave us something more useful to compare against.

I think the problem with my early estimates was that I pictured the main coding task, but didn't always think about the smaller parts, like adjusting the layout, figuring out unfamiliar tools, and checking whether everything worked afterward.

---

## The Icon Change That Took Longer Than Expected

One of the clearest examples was the Milestone 3 task to change the Transit map's stop icons. On the board, it was estimated at **20–30 minutes**, but our effort report shows **70 minutes** of work: **50 minutes coding** and **20 minutes non-coding**.

At first, changing an icon sounds simple. You replace the old image and you're done. But on a Leaflet map, the marker also needs to be the right size and line up with the actual stop. If it is too big or in the wrong place, the map becomes confusing even if the icon looks better.

That experience helped me understand why estimates can be wrong without the work necessarily going badly. I wasn't just changing a picture. I was trying to make sure the change actually improved the page.

<img width="700" alt="Study Spottah administrator dashboard design preview" src="https://raw.githubusercontent.com/Consonant-Soup/Study-spottah/main/doc/current/dashboard-preview.png" />

*An earlier design preview of the Study Spottah admin dashboard.*

---

## Why Estimating Was Still Worth Doing

Even when the estimates were off, I don't think estimating ahead of time was pointless. It forced us to look at an issue and think about its scope before starting.

The admin tasks are a good example. In Milestone 2, fleshing out admin functionality took **110 minutes**, and in Milestone 3, adding more dashboard functionality also took **110 minutes**. Cleaning up the admin dashboard was a separate task that took **40 minutes**.

Seeing those tasks separately made it easier to understand that building a feature and polishing how it works are not always the same job. The estimates also gave us a starting point for deciding how much work we could realistically take on during a milestone.

I think having a wrong estimate is still better than having no estimate at all, as long as you learn from the difference. If a task keeps taking longer than expected, that is a sign to look at how you're planning it.

---

## Actually Keeping Track of the Minutes

Our team kept an effort report organized by milestone and GitHub issue. It recorded the estimated range, actual range, coding minutes, non-coding minutes, and whether the task was finished. That was useful because it gave us more than just a list of completed features.

For the seven issues assigned specifically to `tgrego31`, the report adds up to **560 minutes**, or **9 hours and 20 minutes**. Of that, **420 minutes were coding** and **140 minutes were non-coding**.

I thought separating those two categories was useful. TheBus integration, for example, recorded **50 minutes coding** and **10 minutes non-coding**, while the Rainbow Shuttle task recorded **70 minutes coding** and **20 minutes non-coding**. It showed me that reading information, figuring out the approach, and checking the result all take time too.

The tracking wasn't perfect, though. One thing I noticed in the report is that the icon-change issue lists the actual range as 20–30 minutes even though its coding and non-coding minutes add up to 70. That makes me think we needed to double-check our entries more carefully. A spreadsheet only helps if the information inside it is consistent.

We tracked our work by entering the time spent on each issue into the team's effort report, separating coding from non-coding minutes. I think these numbers are useful as rough estimates, but I would not say they are accurate down to the exact minute since some entries were inconsistent.

---

## What I Would Change Next Time

If I were starting another team project, I would use the results from earlier issues more when estimating new ones. If a similar admin feature already took around 110 minutes, I wouldn't automatically assume the next one could be done in 30.

I would also try breaking bigger issues into smaller tasks. Instead of writing something like "finish the Transit page," I could estimate the map layout, API connection, marker placement, and testing separately. That would make it easier to notice which part was taking longer than expected.

For tracking, I would record my time closer to when I actually worked on a task and check that the coding minutes, non-coding minutes, and actual range all match. I would also include a short note explaining what caused an overrun, because a number alone doesn't explain whether I ran into an API issue or just needed more time polishing the UI.

Before Study Spottah, I mostly thought about finishing my assigned code. Now I see effort estimation as another part of software engineering. **The goal isn't to predict every minute perfectly. It's to understand the work better so the next estimate is more realistic.**

---

## AI Use

I used **ChatGPT by OpenAI (GPT-6)** to help organize and draft this essay and improve the wording. For this draft, a rough time allocation is **10 minutes prompting, 15 minutes generating, and 1 hour reviewing and editing**. I used the suggested structure and some wording, but the task examples and recorded times came from our team's effort report, not AI estimates. I checked those figures and adjusted the essay to focus on my own work. I did not use AI-generated numbers to replace our recorded effort data.

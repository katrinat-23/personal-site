---
title: Mobile Interface Design
description: A group project redesigning the Ijams Nature Center experience as a mobile app, from research and personas through Figma prototyping and usability testing.
order: 3
link: https://www.figma.com/proto/U92GXNXRNdpotMDaDXn2K2/INSC-439-group-project--Ijams-?node-id=0-1&t=RIDPLAQFcqjew2du-1
---

A group project for INSC 439. We collaborated in a group chat and kept in touch with everyone's progress throughout the project.

## Overview

Ijams Nature Center in Knoxville, TN offers volunteering opportunities (litter pickup, natural resource management, special events, behind the scenes, community science like NestWatch, Caterpillars Count!, and bird banding) and field trips. We designed a mobile interface that makes those programs easy to find and sign up for.

### Research

We started with a review of the existing Ijams website. Initial usability evaluation notes:

- **Navigation** — the site has many top-level categories and nested menu options, which can make content hard to find.
- Items like field trips and volunteer opportunities are nested under categories, which decreases efficiency of use.
- Users should be able to change filters and return to previous screens.
- The homepage introduces education, recreation, and involvement broadly — essential programs should come before lengthy descriptions and information overload.
- Main pain point: constant scrolling.

Redesign opportunities we identified:

- Improve information architecture with direct access to volunteer opportunities, educational programs, and other popular searches from the home dashboard.
- Clear bottom navigation or prominent dashboard shortcuts.
- Prioritize common user tasks through easy-access widgets or clearly labeled action cards.

### Personas

**Ryan** — 45, elementary school teacher in Knoxville, TN. Intermediate tech proficiency.

- **Goals:** find educational programs and field trip opportunities, clear instructions for scheduling a trip, and visit details like pricing and group requirements.
- **Frustrations:** constant scrolling, important information scattered across pages, difficulty locating school-specific resources, unclear navigation.
- **Needs:** clear navigation, easily accessible field trip information, and concise logistics to minimize the time and effort of organizing a trip.
- *"I need something that can be easy to use on a mobile interface where I can easily access information so I can prepare for my field trips."*

**Hannah B.** — 21, college student from San Francisco attending college in Knoxville, TN. Advanced tech proficiency.

- **Goals:** find volunteer opportunities that fit her schedule and interests, attend opportunities required for a class, and track her required hours.
- **Frustrations:** hard to identify opportunities that fit her schedule, browsing many events to find the right one, difficulty tracking completed hours.
- **Needs:** search and filters by date, time, and type of work; a straightforward registration process with confirmation; one place to view upcoming commitments and completed hours.
- *"I need to find a volunteer opportunity quickly and see exactly how to sign up, since I've never used the app before."*

### Scenarios & task flows

**Ryan** is preparing to schedule a field trip to Ijams for his students. Between teaching, grading, and curriculum planning he's busy, and navigating multiple sections and long pages makes finding resources frustrating. He needs an intuitive mobile experience to quickly find the right field trip information.

> Open app → home dashboard → identify education/field trip option → select field trips → field trip information

**Hannah** wants to fulfill a course requirement and is interested in environmental conservation. She wants to find opportunities that fit her interests and academic schedule, understand their requirements, sign up, and see how to track her hours.

> Welcome/guest access → home dashboard → volunteer opportunities → filter and review → select and register → registration confirmation

### Design decisions

Each screen went from low-fi sketch → wireframe → mid-fi.

1. **Onboarding / Welcome** — condensed so it feels less overwhelming than scrolling through a page of information.
2. **Home Dashboard** — inspired by card patterns: a photo slideshow at the top, tabs to access information in the middle, app news below, and bottom navigation to the profile, volunteer portal, and calendar.
3. **Volunteer Opportunities** — a search bar with quick filter buttons for date, hours, and type of labor to reduce scrolling, plus an upcoming events section, drawing on form design patterns.
4. **Calendar** — a condensed calendar window that shows more at a glance instead of scrolling through dates, grouping dates and days of the week into categories.
5. **Event Detail** — shows the selected event's date, time, location, and price, with additional details below.
6. **Profile / My Account** — account status, volunteer hours, events attended, and donations made, plus your next upcoming event and a donation section.

### Usability testing

We ran one-on-one interviews with 3 participants. Each completed three tasks:

1. You're planning a field trip to Ijams. Find where you'd get information about events.
2. You want to help clean up the park but don't have much time over the weekend. Talk through signing up for this event.
3. Talk through how you would make a $20 donation to Ijams.

We tracked task success, time on task, number of errors, and comments.

| Participant | Task 1 | Task 2 | Task 3 |
| --- | --- | --- | --- |
| Participant 1 | Success (~1:50) | Success (~0:20) | Success (~0:24) |
| Participant 2 | Success (~1:40) | Success (~0:30) | Success (~0:25) |
| Participant 3 | Success (~1:35) | Success (~0:40) | Success (~0:30) |

No participant had errors that kept them from completing a task.

**What worked:**

- "You don't have to do any scrolling" — participants liked having everything on one screen.
- The volunteer portal was the easiest part; tags showed the type of work without reading the description.
- The big home button and three bottom buttons were "very easy to navigate."
- Colors matched the Ijams branding, and photos were descriptive.
- "Your impact" on the profile page was an interesting statistic.

**What didn't:**

- Small text was hard to read, and some buttons were too small.
- Purple and white contrast made buttons hard to tell apart.
- Not all buttons worked, and the donate flow needed an extra click (and led to the account page).
- Signing up for volunteering returned users to the events page instead of the volunteer page.
- Some screens looked visually incomplete; "Discover Ijams" didn't read as a button.
- Times were shown in 24-hour format (e.g. 13:00–15:00).

Suggestions included tags for events that require your own equipment or training.

### Iterations

| Issue found | Change made | Screen |
| --- | --- | --- |
| Small text and readability | Made small text bigger and bold | All pages |
| Not all buttons worked, making navigation hard | Fixed button navigation on the home page | Home |
| Incomplete visuals; buttons not clearly indicated | Added photos to make the screens pop | Home and Event Detail |

## What I used

- Figma (wireframes, mid-fi mockups, and the interactive prototype)
- User research: website review, personas, scenarios, and task flows
- Moderated one-on-one usability testing

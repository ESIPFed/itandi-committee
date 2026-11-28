---
title: "January 2027 Exercise"
---

# Multi-Agency AI-Assisted Data Integration Exercise

!!! note "Draft"
    This page is a draft plan for the committee's activity at the January 2027 ESIP
    Meeting. Session format and timing depend on the meeting schedule. Comment on
    [issue 5](https://github.com/ESIPFed/itandi-committee/issues/5) to shape it.

At the [November 12, 2026 meeting](meetings.md#2026-11-12), the committee settled on
an exercise for the January 2027 ESIP Meeting. Each participant takes a question that
can only be answered with data from several agencies, spends an hour or a few on it with
agentic AI tools and whatever software and services they already have, and reports
what was and was not possible. Participants may work alone or in a small group.

A list of questions will be prepared ahead of time. They need data of varying types and formats,
from sources that differ in how ready they are for AI tools to find and use.

## Why do this

- Working a shared, well-defined problem and comparing notes is ad hoc training for
  people who find AI tools hard to keep up with.
- The questions are chosen to show where data systems work well with these tools and
  where they do not. Each gap found is an opportunity for the system involved, and an
  example for others who want their data to be easier to integrate.
- The questions push the limits of what AI tools are good for, which may 
  seeds follow-up investigations.

## Candidate questions

To propose a question or a data system that should be part of the exercise, comment on
[issue 5](https://github.com/ESIPFed/itandi-committee/issues/5).

### Wildfire smoke exposure

**What airborne chemical pollutants from wildfires was a person exposed to, and at
what concentrations?**

Sub-questions:

1. What existing datasets, including measurements and models, can estimate the
   concentrations of wildfire-related airborne pollutants at a specified location and
   time period affected by a wildfire? For each resource, what pollutants and
   chemicals does it cover, what are its spatial and temporal resolution, and what
   uncertainty information is available?
2. What information is available about human-made sources, such as buildings,
   vehicles, or industrial facilities, that were burned in the specified wildfire,
   and what chemicals were released?

Prerequisite: the pollution has to be attributed to the wildfire first. The exception
is a measurement taken in the immediate vicinity of the fire in space and time
(between its start and stop times, within about a mile of its perimeter), and
limiting the question to those measurements underestimates exposure.

Possible application: could information about burned human-made materials help
prioritize pre-fire protection or post-fire health research and response?

### Post-fire debris flows

**Locate all post-fire debris flows that occurred within the last five years in the
conterminous United States.**

### Draft questions from other sources

The questions below were drafted for this exercise from needs and use cases that
other groups have published. The cited source states the need; the wording, and any
dataset not named in the source, are the committee's. Each is scoped to one place and
one period, chosen by the participant, so that an attempt fits in about an hour.

Water data, from the Internet of Water and related work:

1. **Who monitors this watershed?** For one small watershed (a 12-digit hydrologic
   unit), list every organization that holds water data about it and what each
   measures. Source: the Internet of Water user story in the
   [SELFIE engineering report](https://docs.ogc.org/per/20-067.html), Appendix A.1.
2. **What is on this river?** For one river, find all dams and streamgages on its
   mainstem and the source system's record for each. The
   [Geoconnex related-features example](https://docs.geoconnex.us/access/examples/related)
   answers this for the Animas River, which makes it a question with a known answer
   to check against.
3. **What does this plant discharge, and into what?** For one wastewater treatment
   plant, pair its effluent discharge monitoring data with ambient water quality data
   for the receiving stream. Source: a pilot project in Appendix 2 of the
   [Internet of Water report](https://www.aspeninstitute.org/publications/internet-of-water/).
4. **What is the water budget here?** For one watershed or county in one year, how
   much water was there, what was its quality, and how much was withdrawn, consumed,
   and returned, by sector? Source: the three questions that open the
   [Internet of Water report](https://www.aspeninstitute.org/publications/internet-of-water/).

Satellite and in-place data together, from needs that Federal agencies reported
through NASA's [Satellite Needs Working Group](https://www.earthdata.nasa.gov/snwg):

5. **Where and when did this lake bloom?** For one lake or reservoir in one summer,
   when and where did cyanobacteria blooms occur according to the Cyanobacteria
   Assessment Network (led by EPA, with NASA, NOAA, and USGS), and do water quality
   samples from the same dates agree? Source: the harmful algal bloom activity in
   NASA's
   [2022 response to the working group](https://www.earthdata.nasa.gov/news/nasa-identifies-activities-address-us-satellite-observation-needs).
6. **How far did the water spread?** For one flood or drought, how did surface water
   extent change over the event, and does the change match streamgage records for
   the same dates? Source: the
   [OPERA Dynamic Surface Water Extent](https://www.earthdata.nasa.gov/data/projects/nsite/solutions/opera-near-global-dswx-product-suite)
   products, developed with USGS.
7. **Where did this fire burn and where did its smoke go?** For one wildfire, compare
   satellite active-fire detections and burned area with the official incident
   perimeter, and find what NOAA and NASA smoke models show for one downwind location
   on one day. This is a narrower version of the wildfire smoke exposure question.
   Source: the
   [FIRMS-2G](https://www.earthdata.nasa.gov/data/projects/nsite/solutions/firms-2g)
   need for fire, burned area, and smoke products.
8. **What is the air quality where there is no monitor?** For one rural county on one
   day, what nitrogen dioxide estimates are available from satellites and models, and
   how far away is the nearest ground monitor? Sources: the
   [near-real-time TEMPO](https://www.earthdata.nasa.gov/data/projects/nsite/solutions/tempo-nrt-enhanced-products)
   and
   [air quality sensors and forecasts](https://www.earthdata.nasa.gov/data/projects/nsite/solutions/air-quality-sensors-forecasts)
   needs.
9. **Is the land sinking or the sea rising?** For one coastal city, how much of the
   local change in relative sea level is land subsidence? This one is likely to take
   longer than an hour. Source: the land elevation change activity in NASA's
   [2022 response to the working group](https://www.earthdata.nasa.gov/news/nasa-identifies-activities-address-us-satellite-observation-needs).

## What participants record

Results are compiled into a shared record of people's experiences: the tools used
(AI tools in particular), the time spent, the tasks performed, and what worked and
what did not. With enough participants, the record allows comparison between
approaches that lean on AI tools more and less.

A template to fill out will be prepared before the January meeting.

For notes on an individual dataset, the ESIP Data Readiness Cluster's
[AI-ready data checklist](https://github.com/ESIPFed/data-readiness/blob/main/checklist-published/ai-ready-data-checklist-v.1.0.md)
covers data quality, documentation, access, and preparation.

## Schedule

Pre-work is kept small so the exercise fits inside the meeting week.

| When | What |
|---|---|
| December 2026 | Collect candidate questions and data systems on [issue 5](https://github.com/ESIPFed/itandi-committee/issues/5). One or two people run through a question early to find the sticking points. |
| Early January 2027 | Coordination materials are posted on this site and GitHub. |
| Meeting, opening day | A short kickoff introduces the questions and the ground rules. |
| Meeting, day two | Participants work in their free time and coordinate over Slack and GitHub Discussions. No formal session. Slides are due by the end of the day. |
| Meeting, day three | A findings session of lightning talks structured as what works, what doesn't, and what next. A wrap-up session follows for people who want to unpack the findings and plan next steps. |

Attending every session is not required to take part.

## What comes out of it

- Entries for the committee's planned IT interoperability awesome list.
- Data systems recognized for features worth emulating.
- Concrete cases of the frustrations participants named at the November 12 meeting.
- Opportunities identified for the data systems that were part of the exercise.

## Take part

Follow or comment on [issue 5](https://github.com/ESIPFed/itandi-committee/issues/5),
join the `#interoperability` channel in the
[ESIP Slack workspace](https://www.esipfed.org/get-involved/), or come to a
[monthly meeting](meetings.md).

# Groundwater Modeling with MODFLOW 6 and FloPy: From Groundwater Flow to Saltwater Intrusion
Training materials for the three-day [Pre-Conference Modelling Seminar](https://swim2027-okinawa.org/preseminar.html) offered at the [29th Salt Water Intrusion Meeting (SWIM 2027)](https://swim2027-okinawa.org/) in Okinawa, Japan.

## Location and Dates
* University of the Ryukyus 50th Anniversary Memorial Hall, Nishihara, Okinawa, Japan
* June 2–4, 2027 (provisional), 9:00 AM to 5:00 PM each day
* The short course takes place immediately before SWIM 2027, which will be held June 7–11, 2027, at the Okinawa Convention Center in Ginowan, Okinawa.
* The short course requires separate registration. See the [SWIM 2027 registration page](https://swim2027-okinawa.org/registration.html) for details.

## Course Description
MODFLOW 6 is the current version of MODFLOW released and supported by the U.S. Geological Survey. This three-day short course introduces participants to MODFLOW 6 and the Python FloPy package, with an emphasis on simulating saltwater intrusion in coastal aquifers. Each session combines a short lecture on the underlying concepts with hands-on exercises in Jupyter Notebooks that use FloPy to create, run, and post-process MODFLOW 6 simulations.

The course progresses from groundwater flow and solute transport on Day 1, to variable-density flow and saltwater intrusion on Day 2, to a three-dimensional saltwater intrusion problem on Day 3. The course concludes with short presentations on special topics.

The following topics will be covered during the short course.
*   Getting started with MODFLOW 6 and FloPy
*   Gridding concepts and model discretization
*   Solute transport simulation
*   Variable-density flow concepts and measures of head
*   Analytical approaches to saltwater intrusion
*   Sharp-interface modeling of saltwater intrusion
*   Coupled variable-density flow and transport
*   Development of a three-dimensional saltwater intrusion model
*   Special topics: tidal effects, saltwater upconing, aquifer storage and recovery, geochemistry with PHREEQC, and AI for groundwater modeling

## Intended Audience
This course is suited for groundwater modelers, researchers, and students interested in learning how to use MODFLOW 6 and FloPy to simulate groundwater flow, solute transport, and saltwater intrusion. Participants should have a basic understanding of groundwater concepts. No previous experience with FloPy is required. Participants will need to bring a laptop computer (Windows, Mac, and Linux operating systems will be supported) with the required software installed.

## Course Format
* Three days, 9:00 AM to 5:00 PM, with a one-hour lunch and three 15-minute breaks each day (6 hours 15 minutes of instruction per day, 18 hours 45 minutes in total).
* Each half-day pairs a short lecture with hands-on exercises in Jupyter Notebooks.
* The exercises build on one another: participants develop a groundwater flow and transport model on Day 1, extend it to saltwater intrusion on Day 2, and apply these skills to a three-dimensional coastal aquifer problem on Day 3.
* Each day ends with a 20-minute discussion period for questions and review.

## Python Preparation
The exercises are written in Python. The course includes a brief orientation to the software and Jupyter Notebooks, but not an introduction to the Python language. Participants without any Python experience should work through a Python primer before the course. The [Python introduction notebooks](https://github.com/DOI-USGS/python-for-hydrology/tree/main/notebooks/part0_python_intro) from the USGS [python-for-hydrology](https://github.com/DOI-USGS/python-for-hydrology) course are a good place to start. At a minimum, participants should be comfortable with:
* Python basics: variables, lists, dictionaries, loops, and functions
* Running code in Jupyter Notebooks
* Working with arrays using NumPy
* Making plots with Matplotlib

## Instructors
* Joseph Hughes, INTERA Incorporated
* Christian Langevin, S.S. Papadopulos & Associates, Inc.
* Vincent Post

## Agenda

The following tentative agenda is based on a start time each morning of 9:00 AM and an ending time each day of 5:00 PM.

### Day 1: Groundwater Flow and Solute Transport

#### Morning: Getting started with MODFLOW 6 and FloPy

| Time | Session |
|---|---|
| 09:00–09:20 | Welcome, introductions and course overview |
| 09:20–10:00 | Course software and Python environment: installation check and Jupyter basics |
| 10:00–10:15 | *Break* |
| 10:15–10:45 | Introduction to MODFLOW 6: program structure, models, packages and solutions |
| 10:45–11:30 | Exercise: build and run a first FloPy model of simple groundwater flow |
| 11:30–12:00 | Gridding concepts: structured and unstructured discretization (DIS, DISV and DISU) |
| 12:00–13:00 | *Lunch* |

#### Afternoon: Solute transport

| Time | Session |
|---|---|
| 13:00–13:45 | Lecture: solute transport concepts (advection, dispersion, sorption and decay) |
| 13:45–14:30 | Exercise: add a groundwater transport (GWT) model to the flow model |
| 14:30–14:45 | *Break* |
| 14:45–16:00 | Exercise, continued: transport boundary conditions, sources and observations |
| 16:00–16:15 | *Break* |
| 16:15–16:40 | Reading, plotting and interpreting flow and transport results |
| 16:40–17:00 | Discussion: Day 1 review and questions |

---

### Day 2: Variable-Density Flow and Saltwater Intrusion

#### Morning: Concepts and analytical approaches

| Time | Session |
|---|---|
| 09:00–09:45 | Lecture: variable-density groundwater flow concepts |
| 09:45–10:30 | Measures of head in variable-density systems (Vincent Post) |
| 10:30–10:45 | *Break* |
| 10:45–12:00 | Analytical approaches to saltwater intrusion: lecture and exercises |
| 12:00–13:00 | *Lunch* |

#### Afternoon: Numerical models of saltwater intrusion

| Time | Session |
|---|---|
| 13:00–13:30 | Lecture: sharp-interface modeling with the SWI approach |
| 13:30–14:30 | Exercise: simulate a freshwater–saltwater interface with SWI |
| 14:30–14:45 | *Break* |
| 14:45–16:00 | Exercise: coupled variable-density flow and transport (GWF, GWT and the BUY package) |
| 16:00–16:15 | *Break* |
| 16:15–16:30 | Comparing sharp-interface and variable-density results |
| 16:30–16:40 | Introduction to the 3D saltwater intrusion problem for Day 3 |
| 16:40–17:00 | Discussion: Day 2 review and questions |

---

### Day 3: Three-Dimensional Saltwater Intrusion Modeling and Special Topics

#### Morning: Building a 3D model

Participants receive the domain outline, recharge rates and hydraulic properties for a 3D coastal aquifer. They first build a sharp-interface (SWI) model and then a coupled variable-density model (GWF, GWT and BUY).

| Time | Session |
|---|---|
| 09:00–09:30 | Problem setup: domain outline, recharge and hydraulic properties |
| 09:30–10:30 | Exercise: build and run the 3D SWI model |
| 10:30–10:45 | *Break* |
| 10:45–12:00 | Exercise: build and run the 3D variable-density model (GWF, GWT and BUY) |
| 12:00–13:00 | *Lunch* |

#### Afternoon: Completing the 3D model and special topics

| Time | Session |
|---|---|
| 13:00–14:30 | Exercise, continued: complete the 3D model and compare SWI and variable-density results |
| 14:30–14:45 | *Break* |
| 14:45–15:00 | Special topic: tidal effects in coastal aquifers |
| 15:00–15:15 | Special topic: saltwater upconing beneath pumping wells |
| 15:15–15:30 | Special topic: aquifer storage and recovery (ASR) |
| 15:30–15:45 | Special topic: geochemistry and reactive transport with PHREEQC |
| 15:45–16:00 | *Break* |
| 16:00–16:15 | Special topic: AI for groundwater modeling |
| 16:15–16:40 | 3D model wrap-up: compare and discuss results |
| 16:40–17:00 | Discussion: course review, Q&A and closing |

## Software Installation and Course Materials

This short course consists of Jupyter Notebooks that use FloPy to create, run, and post-process MODFLOW models. In order for participants to follow along and run the notebooks, software must be installed prior to the course. Instructions for setting up the class environment will be provided in [setup.md](./setup.md).

## SWIM 2027

This short course is part of the [29th Salt Water Intrusion Meeting (SWIM 2027)](https://swim2027-okinawa.org/), June 7–11, 2027, Okinawa, Japan.

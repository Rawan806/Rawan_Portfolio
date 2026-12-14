# Jibo — Vision Feasibility, Group Awareness & Human–Robot Interaction

[← Back to my portfolio](../README.md)

**KACST–MIT research collaboration · 2026**  
**My contributions:** Independent vision demo · real-robot experiments · experimental design · behavioral measurement · session analysis

## The project

During my internship at KACST, I worked on a research collaboration involving **Jibo**, a social robot used in classroom activities with children. The team was exploring how robot interactions relate to social behavior and collaboration during group puzzles.

I ended up working on **two sides of the project**: the robot's vision capabilities and the methods we used to observe children's interactions. I took ownership of the work I describe below, from planning the tests and building the demo to writing the behavioral research materials and analyzing session observations.

---

## Part 1 — I built and presented a Jibo vision feasibility demo

### The question I wanted to answer

In a classroom with several groups, each with its own Jibo, how could a robot **recognize which people belong to its group and avoid reacting to everyone else**?

Before proposing another computer vision model, I wanted to know what Jibo could already do. A working built-in tracker would save us from building an unnecessary perception stack.

### Exploring Jibo's actual perception system

I investigated the robot's camera and **Local Perception Space (LPS)** services, inspected the live output, and tested the behavior on the physical robot.

The interfaces exposed more than a camera feed: I could inspect **face detections, face tracks, motion tracks, predicted positions, range measurements, and entity IDs**. I also mapped how the LPS, media service, and robot-control interfaces could be used together for the group-awareness idea.

### The tests I ran

| Experiment | What I tested | Result |
| --- | --- | --- |
| **Live perception** | Camera views and live LPS updates as the scene changed | Face/motion tracking updated at approximately **12–13 FPS** in my test. |
| **One person, three positions** | Moved a person to different positions and checked the entity ID and distance | The same `entity_id` stayed with the person while the measured ranges changed **0.91 m → 1.08 m → 0.63 m**. |
| **Short exit and re-entry** | Had the tracked person leave the view briefly, then return | The same ID appeared again in that test. |
| **Two-person position swap** | Had two people swap sides in front of Jibo | The tracked IDs followed the **people**, not the original left/right screen positions. |

**The position-swap test was my favorite result.** It answered a practical question I needed to settle before moving forward: were those identifiers just attached to screen locations, or were they useful for tracking people as they moved? Seeing the IDs move with the people gave me a solid starting point.

Jibo's identity layer still displayed `UNKNOWN / NOT TRAINED`, so I separated **short-term entity tracking** from **recognizing a specific person's identity**. That distinction helped me decide what to test next instead of treating every vision problem as the same problem.

### The group-awareness design I proposed

I designed a simple first version around the robot's existing output:

```text
Jibo cameras + Local Perception Space
                ↓
     Face / person detections
       entity_id + direction + range
                ↓
       Assign known group IDs
                ↓
         Person in MY_GROUP?
           /           \
         Yes            No
          ↓              ↓
     Attend/respond   Lower priority
```

The idea was to assign tracked entities to **MY_GROUP**, then use that membership to guide which people Jibo attends to. I also sketched a fallback using an external detector/tracker and a group whitelist if the built-in system turned out to be unreliable in crowded scenes.

For the next round I planned to test **3–5 people, crossing paths, occlusions, group-ID persistence**, and later audio localization. I treated those as the next technical questions, building directly on the results I'd already verified.

### Presenting it to the researchers

I built the demo and prepared the entire technical presentation myself, then presented it to the **lead researcher and the MIT team**. The response was extremely positive. They asked me to investigate additional ideas and expand the work, which was an exciting outcome for a project I'd taken from an open-ended question to a working, tested demo.

My internship ended before I could start that next phase, but I completed the feasibility investigation, documented the experiments, and presented a concrete technical direction the team could build on.

---

## Part 2 — I designed the behavioral research tools

Alongside the vision work, I independently developed the **behavioral observation protocols, coding framework, and session analyses** for the classroom study. My goal was to make concepts like cooperation, inclusion, and social awareness observable and measurable instead of leaving them as vague impressions.

### Designing the observation protocol

I wrote the structured protocols for **Group A's pilot and two experimental sessions**, including session information, observer roles, timing, video evidence, WoZ prompt logs, and ways to record unexpected interventions or technical issues.

I also worked through a repeated **With-Jibo / Without-Jibo (ABAB)** study design, keeping the same groups and using standardized warm-ups and puzzle activities to make the conditions easier to compare. I developed the reasoning behind the design and documented the measurement rules that would be used throughout the sessions.

### Building my behavioral coding framework

I used the **CASEL SEL competencies** and relevant **SSIS-aligned constructs** to build a **researcher-developed group observation framework** with six indicators:

| Domain | Indicators I defined |
| --- | --- |
| **Social awareness** | Noticing peer needs and participation gaps; responding supportively to others |
| **Relationship skills** | Turn-taking and inclusion; cooperation and sharing; collaborative communication and helping; handling disagreement and conflict |

I wrote **observable definitions and scoring anchors** for each indicator, using a **0–3 rating** and an **N/O (not observable)** option. I also developed **three separate self-awareness event codes** to capture explicit statements about children's own feelings, difficulties, or needs.

A big part of the work was defining the difference between **an observed action and an interpretation**. For example, being excited about Jibo wasn't automatically evidence of collaboration. That distinction shaped the indicators, scoring rules, and how I wrote my findings.

### Turning sessions into analyzable evidence

I designed the process for linking **video/audio observations to Wizard-of-Oz (WoZ) logs**, including robot prompts, timing, and technical deviations. This was especially important when the robot responded but the children didn't, or when a teacher stepped in and changed the group's behavior.

For the pilot and two experiments, I recorded and revised the observation notes, then brought the patterns together into a **cross-session behavioral synthesis**. I examined how the groups shared materials, helped one another, divided work, reacted to Jibo, and stayed engaged with the puzzle.

**A pattern that stood out to me:** attention to the robot and attention to the task were not always the same thing. Some children were highly engaged with Jibo while participating less in the group puzzle; others collaborated effectively without responding much to his verbal prompts. I also documented how adult help, uneven participation, language, and recording limitations affected what we could see in each session.

The result was a set of observation and coding materials that could support consistent review of the sessions rather than relying only on general impressions.

---

## What I delivered

**Robot vision and feasibility**

- The complete **Jibo Vision Feasibility Demo**, built and presented by me.
- Live tests of **face/motion tracking, entity-ID behavior, and spatial estimates** on the physical robot.
- A **two-person position-swap experiment** and a proposed **group-awareness pipeline**.
- A next-step testing plan for multi-person tracking and group persistence.

**Behavioral research and analysis**

- Observation protocols for the **pilot and two experimental sessions**.
- A **six-indicator group behavior framework**, **three self-awareness event codes**, and detailed scoring anchors.
- Procedures linking video evidence with **WoZ prompts and timestamps**.
- Revised observation notes and a **cross-session behavioral synthesis** focused on collaboration, engagement, and contextual effects.

## Tools & skills

**Robotics and vision:** Jibo Local Perception Space (LPS) · Camera/Media Services · Face & Motion Tracking · `entity_id` · Spatial Measurements · Feasibility Testing · ROSbridge/MCP context

**Research:** Human–Robot Interaction · Experimental Design · CASEL-informed Behavioral Measurement · Operational Definitions · Coding Rubrics · Structured Observation · WoZ Log Alignment · Behavioral Analysis

**Communication:** Technical Demonstrations · Presenting Findings to KACST/MIT Researchers · Cross-disciplinary Problem Solving

**What this project taught me:** I enjoy the moment when an ambiguous request becomes a specific, testable engineering problem. For Jibo, I got to do that on a real robot *and* build the research tools needed to study what happened in the classroom. Those two parts made the project especially memorable for me.

[← Back to featured work](../README.md#featured-work)

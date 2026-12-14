# Jibo — Robot Vision & Human–Robot Interaction Research

[← Back to my portfolio](../README.md)

**KACST–MIT research collaboration · 2026**  
**My work:** Vision feasibility demo · real-robot testing · behavioral measurement design · research protocols · session analysis

## The project

During my internship at KACST, I worked on a research collaboration involving **Jibo**, a social robot used in classroom group activities. My work brought together two things I was interested in exploring: **what Jibo could understand about the people around it**, and **how we could measure the interactions happening during the activities**.

I built the vision feasibility demo, tested it on the physical robot, and developed the observation protocols and behavioral coding materials for my study group. Both parts of the work required turning fairly open-ended research questions into something we could test and document.

---

## 1. Building a vision feasibility demo on Jibo

### Starting with the robot's existing capabilities

The technical question was straightforward: **how could Jibo focus on the children in its assigned group rather than respond to everyone in the classroom?**

Before bringing in an external computer vision model, I investigated what Jibo's own perception system could already provide. I explored its camera and **Local Perception Space (LPS)** interfaces, connected to the physical robot, and inspected the live data exposed by its services.

That gave me access to more than a camera feed: **face and motion detections, tracked entities, spatial estimates, and live perception updates**. I also explored how the media, perception, and robot-control services could fit together in a group-awareness workflow.

### The demo and tests

I put together a working feasibility demo and tested the behaviors most relevant to group awareness:

| Test | What I investigated |
| --- | --- |
| **Live perception** | Camera output, face/motion detection, and how the perception data updated in real time. |
| **Movement tracking** | Whether a tracked entity remained consistent as a person changed position. |
| **Exit and re-entry** | How the tracker handled a person briefly leaving and returning to the camera view. |
| **Two-person position swap** | Whether tracking followed the people as they moved, rather than simply following screen position. |

These experiments helped me evaluate **short-term person tracking** as a starting point for group awareness and identify the next questions to test in a more crowded classroom setting.

### Designing the next step

Based on the demo, I mapped out a lightweight approach that would use Jibo's existing perception data to assign people to a group and guide the robot's attention:

```text
Jibo cameras + Local Perception Space
                 ↓
     Tracked entities + spatial data
                 ↓
         Group assignment
                 ↓
        Attention priority
```

I also outlined an alternative using an external detector/tracker if the built-in capabilities needed reinforcement, along with follow-up tests for multiple people, occlusion, and group continuity.

### Presenting the work

I prepared and presented the demo to the **lead researcher and the MIT team**, walking through the real-robot tests, what I learned from them, and the direction I recommended exploring next. The feedback was very encouraging, and the team asked me to investigate additional ideas. My internship ended before I could continue that next phase, but the feasibility demo and technical presentation were complete.

---

## 2. Designing the behavioral research framework

The other side of my work focused on the **human–robot interaction (HRI)** study itself. We were looking at group activities involving Jibo, and I wanted a structured way to capture behavior that could otherwise be described too subjectively.

### Observation protocols and experimental design

I developed observation materials for the pilot and experimental sessions, covering **session setup, observer roles, timing, evidence collection, and procedures for recording technical or procedural deviations**.

I also worked on a repeated **With-Jibo / Without-Jibo** comparison design, including decisions about group consistency, standardized activities, and how to distinguish the effects of the activity from the effects of the robot's presence.

### From broad concepts to measurable behavior

Using **CASEL social-emotional learning competencies** and **SSIS-related behavioral constructs** as references, I created a study-specific coding framework with **six group-level behavioral indicators** and **three self-awareness event codes**.

The framework included:

- **Operational definitions** for behaviors such as cooperation, inclusion, communication, and responses to peers.
- **Anchored 0–3 ratings** and an **N/O** option when a behavior could not be meaningfully observed.
- Separate event coding for children's **explicit self-referential statements**, rather than guessing what they felt from appearance or gestures.
- Guidance for making coding decisions consistently across recorded sessions.

What mattered to me was making the framework usable: someone reviewing a session should know **what to look for, what counts as evidence, and how to record it**.

### Session documentation and analysis

I wrote and revised the observation notes, organized the evidence, and developed a **cross-session descriptive analysis**. I also designed procedures for matching recorded observations with **Wizard-of-Oz (WoZ) logs and timestamps**, so robot prompts and other relevant events could be examined in context.

This involved identifying useful behavioral measures, documenting the conditions around each session, and checking data quality before interpreting patterns. The work brought together **research methodology, structured behavioral data, and analysis**—not just note-taking.

**The team is preparing the research for publication, so I’m keeping detailed session findings and additional results confidential.**

---

## What I delivered

**Robot vision**
- A working **Jibo Vision Feasibility Demo**, tested on the physical robot.
- A technical presentation covering the experiments, observations, and proposed group-awareness direction.
- A follow-up testing plan for more complex tracking scenarios.

**HRI research**
- Observation protocols and experimental documentation.
- A behavioral coding framework with **six group indicators**, **three self-awareness codes**, and scoring guidance.
- Revised session notes, WoZ/evidence-alignment procedures, and a cross-session analysis.

## Tools & methods

**Robotics & vision:** Jibo LPS · Camera/Media Services · Face & Motion Tracking · Entity Tracking · Spatial Data · ROSbridge/MCP interfaces · Feasibility Testing  
**Research & analysis:** Human–Robot Interaction · Experimental Design · CASEL-informed Measurement · Behavioral Coding · Observation Protocols · WoZ Log Alignment · Descriptive Analysis · Data Quality  
**Communication:** Technical Demos · Research Presentations · Cross-disciplinary Collaboration

This project gave me the chance to work on both sides of an HRI experiment: **testing a robot's capabilities firsthand and building the research tools needed to make sense of human interaction around it**.

[← Back to featured work](../README.md#featured-work)

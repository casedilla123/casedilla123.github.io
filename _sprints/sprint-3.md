---
title: "Sprint 3: Podium"
excerpt: "Virtual reality: a public-speaking simulator where a virtual audience reacts to your eye contact and voice in real time."
order: 3
header:
  teaser: /assets/images/sprint-3.svg
---

<!-- TODO: replace with a screenshot or photo of Podium (the auditorium view, or someone wearing the Cardboard headset) -->
![Podium VR public speaking simulator](/assets/images/sprint-3.svg)

**Modality:** Virtual reality (Three.js on an iPhone + Google Cardboard) &nbsp;·&nbsp; **My role:** TODO

## Summary

Practicing alone or in front of roommates doesn't feel like presenting to a real audience. **Podium** is a VR simulation where you give a talk in a room you choose, from a three-person interview panel up to a 65-seat auditorium. The audience reacts live to your eye contact and speaking volume, and you get a data report at the end.

## Abstract

After reviewing past projects to understand what we could realistically build with limited VR experience, we built Podium in Three.js. We used Claude to help write and debug code so we could spend our time on the experience itself. We kept the graphics simple on purpose so Podium runs on an iPhone in a Google Cardboard headset instead of expensive hardware. The central design goal was a **closed loop**: the user's behavior changes the room. Audience members you look at become more attentive. The ones you ignore look down, talk to each other or check their phones. Microphone input detects silences. Four environments, adjustable audience attitude and adjustable talk length let one tool serve both a job interview and a lecture. At the end, a report shows eye contact percentage, pauses and audience engagement over time. In testing, classmates liked the core mechanics and getting feedback both live and at the end. One tester said the dark room full of staring avatars felt **creepy**. Next steps would be more realistic environments and an audience-perspective replay so speakers can see themselves.

## Process highlights

TODO: Add 2–3 screenshots (room selection, audience reacting, end-of-talk report) or a short screen recording.

<!-- To embed a YouTube video: {% raw %}{% include video id="VIDEO_ID" provider="youtube" %}{% endraw %} -->

## Full write-up

<!-- TODO: if your group published Sprint 3 on Medium, uncomment the button below and paste the link. Otherwise this summary is the published version. -->
<!-- [Read the full Sprint 3 post on Medium →](TODO){: .btn .btn--primary} -->

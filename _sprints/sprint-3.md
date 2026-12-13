---
title: "Sprint 3: Podium"
excerpt: "Virtual reality: a public-speaking simulator where a virtual audience reacts to your eye contact and voice in real time."
order: 3
header:
  teaser: https://miro.medium.com/v2/resize:fit:1400/1*1rnaIvuik2Mte459B2kj1Q.png
---

**Modality:** Virtual reality (Three.js on an iPhone + Google Cardboard) &nbsp;·&nbsp; **Read time of full post:** 8 min

**In short:** Practicing alone or in front of roommates doesn't feel like presenting to a real audience. **Podium** is a VR simulation where you give a talk in a room you choose, from a three-person interview panel up to a 65-seat auditorium. The audience reacts live to your eye contact and speaking volume, and you get a data report at the end.

[Try Podium →](https://casedilla123.github.io/podium/){: .btn .btn--primary}
[Watch the demo →](https://drive.google.com/file/d/1NRRFvLTEKkog4p8Xy37Aff001bZuDQ2s/view){: .btn .btn--inverse}
[Original post on Medium →](https://medium.com/@damartinezbecerra/design-sprint-3-design-for-another-world-4a6b4ca7119f){: .btn .btn--inverse}

---

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1252/0*wK_smL0kSd7wwDUY.jpg" alt="Person wearing a VR headset">
  <figcaption>Image from <a href="https://www.magnific.com/premium-ai-image/immersive-gaming-experience-incorporating-vr-accessories_174296607.htm">Immersive gaming experience incorporating vr accessories | Premium AI-generated image</a></figcaption>
</figure>

## Introduction

For many students, one of the hardest parts of taking classes is when you have to give a presentation. Not because you don’t know what to say, but because you have to do some public speaking. Most of this anxiety around public speaking comes from the difficulty of practice. Rehearsing by yourself or practicing with roommates isn’t quite the same as being in front of your classmates. The only time you get some real feedback is in a public speaking class, which is up to the opinion of the professor with no real data points.

We developed Podium during this virtual reality design sprint. Podium is a virtual reality simulation where you give a speech to a room of your choosing, from a three person panel to a sixty-five person auditorium. During the presentation, the virtual avatars will show how attentive they are based on your eye contact and speaking volume. The goal for this design was to give a more immersive experience to make practicing for a presentation as realistic as possible. We hope that by taking advantage of the two most important aspects of a good presentation, paired with an immersive environment, Podium can be a good tool in the future for those who struggle with speaking to an audience. Even further, at the end of your talk, you get numerical data on things like eye contact percentage, how many pauses you took, how engaged the audience was, and more. You can’t get these from a professor or teacher who just gives you notes rather than pure data, which makes Podium even more helpful.

## Ideation

We began our brainstorming process by looking over past projects for this particular design sprint. We wanted an idea of what was possible to create with a limited amount of time and limited amount of knowledge in the tools used to create VR simulations. After looking at past projects, we began listing down our ideas such as an arboretum tour, a zombie apocalypse, and a campus tour guide. Once we had a good amount of ideas written down, we discussed the possibility of creating a product that was aesthetically pleasing while taking into consideration our limits. We settled on a VR experience that could help people strengthen and practice their public speaking skills.

### Sketching

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*8daYTYoe2sZMLUNFyBBBvQ.jpeg" alt="Image of Sketch #1">
  <figcaption>Image of Sketch #1</figcaption>
</figure>

We discussed that the most common place for public speaking was a classroom. A lot of people can relate to the experience of speaking in front of their class to present their project or give a speech. This is often their first experience with public speaking and where a fear of it can stem from. In this sketch, there is a classroom full of students staring at the speaker. From the bottom, you can see the speaker’s notes. We envisioned being able to simulate the classroom setting and at the same time have the speaker’s note on the screen. The speaker would be allowed to look at their notes while presenting, but their eyes would also be tracked to make sure they are engaging in eye contact with the crowd. We were also thinking of tracking their eye movements across the crowd and they could receive warnings if they weren’t maintaining that eye contact.

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*wyWCPtkRNY8SCJtY8Po9Vw.jpeg" alt="Image of Sketch #2">
  <figcaption>Image of Sketch #2</figcaption>
</figure>

For our second sketch we thought about higher level education where there can be classrooms of up to 100 students. While this is not the case at Davidson, where it is similar to the small classrooms students experienced growing up, at large public institutions classroom sizes are very large. This can also be applied out in the world where there are intellectuals who present their findings or discuss their work at conferences and seminars with large audiences. We thought that several individuals would agree that this could be a very intimidating experience, but once they had practice, any public speaking would be easier. In the second sketch, there is a visible change in the amount of people in the audience. There are several individuals drawn that would potentially be in a lecture hall or auditorium. The speaker is on a higher surface with a podium and a clear view of everyone. Similar to the first sketch, the speaker’s notes are included.

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*rM6cK8LDUniAfK8MDtf32w.jpeg" alt="Image of Sketch #3">
  <figcaption>Image of Sketch #3</figcaption>
</figure>

For our last sketch we were thinking of more one on one public speaking/ presenting, which would occur in interview situations. When applying to internships and jobs, individuals are sometimes interviewed to see if they are qualified to be offered the position. Even if the individual has a great resume, this interview can make or break their chances of being offered the position. In the sketch, there is a singular individual in view, which would be an interviewer. There are no speaker notes because this is not allowed in the real life. This experience would be focused on the speaker talking continously without looking at any notes and engaging in eye contact.

## Building Process

Once we settled on the idea of public speaking and had our sketches, we began figuring out how to turn our concept into a working VR simulation. We used Three.js JavaScript library for creating 3D environments, to build the different rooms, audience members, and other visual elements of the simulation. We also used Claude to help write and troubleshoot much of the code, which allowed us to focus more on the design and functionality of the experience rather than spending all of our time figuring out the technical side. We settled on the name Podium for our public speaking VR simulation.

One of our biggest goals was to make Podium accessible and adaptable to different users. In our sketches, we came up with different scenarios, but instead of choosing only one, we chose all of them. Someone preparing for a job interview is a different experience than someone practicing a presentation for a large lecture hall. Selecting only one sketch minimizes our audience reach and limits how this simulation can be used. This influenced our decision to create four different environments, along with options to adjust the audience’s attitude and the length of the presentation.

While attempting to create our simulation, we ran into a problem with our graphics. It was hard to create in depth graphics of individuals such as making each one different with different facial features. Even with the guidance of Claude, it was difficult to produce a good enough product that could run relatively well under our limited resources and capabilities. We ended up having to keep our graphics simple so the simulation could run on an iPhone using a Google Cardboard headset, rather than requiring more equipment. However, this did not mean that we kept the whole simulation simple. We added features such as, an eye-tracking menu, sound effects, and visual changes in the audience that notified the user how well they were doing, to make up for the simplicity in graphics. We also had to scrap our idea of including speaker notes due to the low graphics.

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*1rnaIvuik2Mte459B2kj1Q.png" alt="Screenshot of Podium simulation">
  <figcaption>Screenshot of Podium simulation</figcaption>
</figure>

Another major part of our design process was making sure the experience was closed loop, meaning the user could actually influence what happened in the simulation and receive feedback based on their actions. We didn’t want Podium to just be a virtual room where someone could practice speaking without any real interaction. To accomplish this, we developed a system where audience members react to the direction the user is looking and whether or not they are speaking. For example, an audience member who receives eye contact becomes more attentive, while someone who gets ignored might start looking down, talking to others, or checking their phone. We also incorporated microphone input to recognize periods of silence and adjust the audience’s engagement accordingly. Beyond these real-time reactions, we wanted users to have something useful to take away from each practice session. This led us to create an end-of-presentation report showing statistics like eye contact, pauses, and audience engagement over time. By combining immediate audience reactions with measurable feedback afterward, we hoped to make Podium more than just a place to rehearse, but a tool that could actually help users identify weaknesses and improve between presentations.

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*eKMEJDZF7VtO_aQsMgEaug.png" alt="Screenshot of Podium showing color changes in audience">
  <figcaption>Screenshot of Podium showing color changes in audience</figcaption>
</figure>

Demo video on how to use Podium: [Podium.mov — Google Drive](https://drive.google.com/file/d/1NRRFvLTEKkog4p8Xy37Aff001bZuDQ2s/view)

Access to VR experience: [Podium](https://casedilla123.github.io/podium/)

## Presentation & Feedback

We presented our working product to our classmates and professor individually. The main criticisms we received were small typos such as “practise” instead of practice, lighting issues, and ideas for future aspects we could add. The lighting got highlighted when a peer said that the simulation felt creepy because the environment was a dark room with everyone staring at the user. Coming into the presentation we had some ideas to enhance the experience such as adding a mode where you can be a viewer and watch the speech from that perspective. In order to implement this, we would first need to actually record what the user is saying rather than how loud the volume from the microphone was. Then we would need to overlay that onto an avatar at the front of the room and create a perspective from the audience to use. Overall, this feature would further help students by understanding how they look along with the statistics.

Some positive feedback we received from peers was happiness with the core mechanics, ending feedback, and real time criticisms such as the characters changing color and crossing their arms or looking down. A theme amongst testers was enjoyment with multiple versions of feedback, being adaptive to various preferences students hold.

## Conclusion

Overall, we were able to achieve our goal of creating a public speaking VR simulation that users could immerse themselves in and interact with. Though we had limited time and no knowledge of how to code a VR simulation, we were able to present a final product that worked using the Google Cardboard headset. We were worried we would run into complications with the code running and would have to present on a laptop screen. We also worried about the approach we took with the prompt. We approached it thinking of a practical VR experience that could help people in the real world on a daily basis, which is a less creative approach. We were glad our simulation was well received by our classmates and that there were few issues with it. Throughout this design sprint, we gained several new skills and reinforced others. With more time, we could definitely improve our simulation to better achieve our goal and reach an even wider audience.

---

*Originally published on [Medium](https://medium.com/@damartinezbecerra/design-sprint-3-design-for-another-world-4a6b4ca7119f) by our Design Sprint 3 team.*

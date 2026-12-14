---
title: "Design Manifesto"
permalink: /manifesto/
excerpt: "Casey O'Keefe · CSC 363: Human-Computer Interaction"
read_time: true
toc: true
toc_sticky: true
toc_label: "Contents"
header:
  overlay_color: "#2b2622"
---

## 00. Introduction

This course was my first exposure to the formal design process. While I had unknowingly practiced many of its fundamental principles, I had given little thought to what it meant for a design to be good. The quality of a design had always seemed to me to be a relatively obvious property of it, though I came to learn that was far from true. Going through the design process myself helped me appreciate the intentionality behind seemingly simple design decisions while also encouraging me to reconsider the relative importance of certain design objectives, particularly the role of user satisfaction in determining a design’s success. Through reflecting on my experiences across the four design sprints, I developed my own set of principles for approaching design and explore them below. Central to these principles is the idea that **good design is not simply a matter of identifying and satisfying user needs, but rather of intentionally shaping the relationship between people and technology to accomplish a meaningful goal.**

## 01. Start with a Goal

> "If I had asked people what they wanted, they would have said faster horses"
>
> — Attributed to Henry Ford

For our first homework assignment, we were asked to identify examples of good and bad design in our own lives. My example of bad design was largely uncontroversial: a cheap couch that falls apart when you lean too far back. My example of good design was less unanimously agreed upon: the placement of the charging port on the Apple Magic Mouse.

<figure>
  <img src="/assets/images/manifesto/magic-mouse.jpg" alt="Apple Magic Mouse turned upside down with a charging cable plugged into its underside">
  <figcaption>Apple Magic Mouse via The Verge</figcaption>
</figure>

The charging port is positioned such that the mouse cannot be used while charging. From a user's perspective, this seems like poor design. However, if Apple's goal was to create a mouse that would be used exclusively wirelessly, this decision makes much more sense. It encourages users to develop charging habits that allow them to experience the product as intended. Whether or not this was Apple's actual intention, it illustrates how the merits of a design decision depend on what the designer is trying to accomplish.

This became particularly apparent during our [second design sprint](/sprints/sprint-2/), in which we created analytical and persuasive data visualizations of global tech layoffs. Despite working with the same data, our differing goals warranted fundamentally different design decisions. A decision that made our persuasive visualization more effective could have detracted from the effectiveness of our analytical visualization, and vice versa.

<figure>
  {% include video id="CwGpckm7F5k" provider="youtube" %}
  <figcaption>Demo of Our Visualisations (<a href="/sprints/sprint-2/">Sprint 2</a>)</figcaption>
</figure>

I believe that the design process should be guided by both an understanding of user needs and a clearly defined goal. As Amy Ko notes in [*How to Define Problems*](https://faculty.washington.edu/ajko/books/design-methods/problems), "different designs may serve different goals," so understanding which goal we are designing for is critical. While this goal will often emerge naturally from the identification of a user problem, this need not always be the case. The two should inform one another throughout the design process, allowing us to evaluate our decisions based on both how well they address user needs and how effectively they accomplish what we set out to do.

## 02. Design for Context, Not Just the User

> "Always design a thing by considering it in its next larger context– a chair in a room, a room in a house."
>
> — Eliel Saarinen

When considering the needs of users, it is equally important to consider the context in which those needs arise. The same person interacting with the same service may have vastly different needs depending on the circumstances. Good design is therefore dependent not only on *who* we are designing for, but also *when, where, and how* they will interact with our design.

During our [first design sprint](/sprints/sprint-1/), we redesigned the Carrburritos website across multiple interfaces. While our overarching goal was to encourage users to place an order, how we accomplished that goal differed considerably. When designing for a desktop, we accounted for the possibility that users were unfamiliar with Carrburritos. Providing information about the restaurant, its atmosphere, and its food could help them make the decision to order. For the smartwatch, however, we assumed users were already familiar with the restaurant. Consequently, our smartwatch home page was relatively bare-bones, with the order button occupying much of the screen. In one context, accomplishing our goal meant helping users arrive at the decision to order, while in the other, it meant making the act of ordering itself as easy as possible.

<figure class="half">
  <img src="/assets/images/manifesto/ds1-desktop.jpg" alt="Carrburritos desktop home page with an Order Now button, hours, happy hour and a review quote">
  <img src="/assets/images/manifesto/ds1-watch.jpg" alt="Carrburritos smartwatch home page with large Order and Contact buttons">
  <figcaption>Desktop and smart watch home screens (<a href="/sprints/sprint-1/">Sprint 1</a>)</figcaption>
</figure>

Even when the goal of a design remains constant, the means by which we accomplish it should be responsive to the context of its use. In many cases, what we choose to leave out of a design is just as important as what we choose to include.

## 03. Embrace Constraints

> "Design depends largely on constraints"
>
> — Charles Eames

Making these decisions about what to prioritize is not always easy, particularly when we have ambitious visions for our designs. However, I have come to appreciate that constraints can actually be quite conducive to good design. Being unable to incorporate everything we would like forces us to think more critically about what is most important to include.

During our [third design sprint](/sprints/sprint-3/), which challenged us to design for virtual reality, my imagination initially ran wild. I had aspirations of making a simulator that almost perfectly encapsulated the feeling of public speaking. That didn't quite happen though. We ultimately developed [Podium](https://casedilla123.github.io/podium/), a virtual reality simulation intended to help people practice public speaking. Knowing we could not fully replicate the experience of standing before a real audience, we had to consider which aspects of that experience were most important. We prioritized making the audience responsive to the speaker's eye contact and speaking volume, capturing fundamental elements of public speaking despite the simplicity of our virtual environment.

<figure>
  <img src="/assets/images/manifesto/podium-vr.jpg" alt="Podium in VR: a lecture hall audience seen from the podium, with a 3:33 timer and microphone level meter">
  <figcaption>Screenshot of Podium (<a href="https://drive.google.com/file/d/1NRRFvLTEKkog4p8Xy37Aff001bZuDQ2s/view?usp=sharing">Demo Link</a>)</figcaption>
</figure>

While more resources would have allowed us to improve Podium, our constraints were beneficial in forcing us to establish our priorities as designers. It is easy to get caught up in what we are capable of incorporating into a design rather than what actually contributes to its goal. Even when afforded an abundance of resources, we should exercise the same intentionality in deciding what warrants our attention.

## 04. Challenge Your Assumptions

> "The first principle is that you must not fool yourself—and you are the easiest person to fool."
>
> — Richard Feynman

Regardless of how intentional we are in establishing our priorities and making design decisions, their merits are often dependent on the validity of our underlying assumptions. During our [fourth design sprint](/sprints/sprint-4/), we redesigned the websites of Andy's Frozen Custard and Carolina Cones. One of our initial approaches to designing the Andy's menu required users to select a category before viewing individual menu items. While this seemed like a logical way to organize the menu, feedback on our sketches helped us recognize that we were operating under the assumption that users already had some idea of what they wanted. For somebody simply browsing the menu, displaying popular items upfront could be considerably more helpful.

<figure class="half">
  <img src="/assets/images/manifesto/andys-menu-sketches.jpg" alt="Three hand-drawn sketches of the Andy's menu page organized by category">
  <img src="/assets/images/manifesto/andys-menu-final.jpg" alt="Final Andy's menu design leading with three popular items under 'The Heavy Hitters'">
  <figcaption>Initial Sketches vs. Final Design for Andy's Frozen Custard (<a href="/sprints/sprint-4/">Sprint 4</a>)</figcaption>
</figure>

Having a well-articulated justification for a design decision does not necessarily make it a good one. In [*A Guide to Giving and Receiving Feedback*](https://www.aiga.org/resources/how-to-survive-a-critique-a-guide-to-giving-and-receiving-feedback), Karen Cheng encourages designers to listen without getting defensive and to ask directly what the least successful part of their design is. What I find particularly valuable about this approach is that it frames feedback as an opportunity to challenge our own thinking rather than validate our designs. I believe that as designers, we should be just as intentional in seeking evidence that challenges our decisions as we are in making them in the first place.

## 05. Recognize Your Influence

> "You are responsible for what you put in the world."
>
> — Mike Monteiro

In critically evaluating our design decisions, I believe it is equally important to consider the broader implications of what we are trying to accomplish. One of the things that struck me throughout this course was how much influence we can exercise over people's behavior and perceptions through seemingly small design decisions.

Thinking back to our second design sprint and its tech layoff visualizations, I found it particularly interesting that we could present the exact same data in two ways and potentially leave users with very different impressions of what that data conveyed. Similarly, in our first design sprint, where we redesigned the Carrburritos restaurant website, we made intentional decisions about what information to present and how prominently to present it in an effort to encourage users to place an order. In both cases, we were doing more than simply accommodating the needs of users; we were actively shaping their experiences and decisions.

<figure class="half">
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*OYNpOaYQfzwwdBKQZ7_A0Q.png" alt="Analytical dashboard: a packed bubble chart of tech layoffs by country">
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*0B0g1e47btaHAyAzo39t9Q.png" alt="Persuasive visualization: an interactive 3D globe of tech layoffs">
  <figcaption>Analytical vs. Persuasive Visualizations of the Same Data (<a href="/sprints/sprint-2/">Sprint 2</a>)</figcaption>
</figure>

I believe that this ability to influence people carries with it a degree of responsibility. As designers, we should not only critically evaluate how effectively our designs accomplish their intended goals, but also whether those goals and the means by which we accomplish them are ones we can stand behind. In [*Disrupting the Gospel of Tech Solutionism*](https://ssir.org/articles/entry/disrupting_the_gospel_of_tech_solutionism_to_build_tech_justice), Greta Byrum and Ruha Benjamin warn that technology "working just fine for some of us" can still harm or exclude others, and that this deserves our attention "even when the stakes seem trivial."

This is also where my defense of the Magic Mouse falls short. I argued that the placement of its charging port makes sense if Apple's goal was a mouse used exclusively wirelessly, and I still think that's true. What I never asked was whether that goal was worth the inconvenience it puts on users. Judging a design only by how well it achieves its goal leaves out the question of whether that goal deserved to be achieved at all. Answering that question is the designer's responsibility.

## 06. Looking Forward

What I ultimately took away from this course was not just an understanding of the design process, but a fundamentally different understanding of what it means to design something. While the formal design process provides a valuable framework, it cannot substitute for the judgment of the designer. Good design requires a clear sense of purpose, an appreciation for the context in which a design will exist, a willingness to embrace constraints, and an openness to challenging one's own assumptions. Underlying all of these principles is the recognition that design is an inherently intentional act through which we exercise considerable influence over how people experience the world around them. Moving forward, whether I am working within the traditional realm of design or otherwise, I hope to be as thoughtful about what I am trying to accomplish and why as I am about how I go about accomplishing it.

---

### Course readings referenced

- Amy J. Ko, [“How to Define Problems”](https://faculty.washington.edu/ajko/books/design-methods/problems), *Design Methods*, Chapter 4.
- Karen Cheng, [“How to Survive a Critique: A Guide to Giving and Receiving Feedback”](https://www.aiga.org/resources/how-to-survive-a-critique-a-guide-to-giving-and-receiving-feedback), AIGA.
- Greta Byrum & Ruha Benjamin, [“Disrupting the Gospel of Tech Solutionism to Build Tech Justice”](https://ssir.org/articles/entry/disrupting_the_gospel_of_tech_solutionism_to_build_tech_justice), *Stanford Social Innovation Review*, 2022.

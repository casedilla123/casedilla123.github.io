---
title: "Sprint 2: Visualizing Global Tech Layoffs"
excerpt: "Data visualization: an analytical dashboard and a persuasive interactive globe showing tech layoffs from 2020 to 2025."
order: 2
header:
  teaser: https://miro.medium.com/v2/resize:fit:1400/1*0B0g1e47btaHAyAzo39t9Q.png
---

**Modality:** Data visualization (analytical + persuasive) &nbsp;·&nbsp; **Method:** Five Design Sheets

**In short:** Many of our classmates are about to enter the tech job market, so we visualized five years of global tech layoffs in two ways. An analytical dashboard lets viewers explore the data on their own, and a persuasive 3D globe argues that layoffs are a worldwide problem and not just a few company headlines.

[Try the globe →](https://datavis-sprint.netlify.app/){: .btn .btn--primary}
[Try the dashboard →](https://datavis-sprint.netlify.app/analytical){: .btn .btn--inverse}
[Original post on Medium →](https://medium.com/@abkamran_80399/visualizing-global-tech-layoffs-understanding-an-industry-in-crisis-2020-2025-3fa4848f747d){: .btn .btn--inverse}

---

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/0*dkiO8qtuH_d9XSh_.jpeg" alt="">
</figure>

Every day, we encounter enormous amounts of information, but numbers alone do not always help us understand the scale or significance of an issue. A headline announcing that a technology company has laid off thousands of employees might capture our attention, but it tells us little about how that event compares to layoffs elsewhere or how it fits into broader employment trends. When information is presented in isolation, it becomes easy to overlook patterns and underestimate the magnitude of an issue. Data visualization is a powerful tool for making complex information more accessible, revealing relationships and trends that might otherwise remain hidden in large datasets. Data visualization can be analytical, allowing users familiar with traditional charts to explore information through clear, detailed, and relatively unbiased representations. Alternatively, data visualization can be persuasive, using visual storytelling and interactive elements to communicate information in a compelling way. Persuasive visualizations aim not only to inform audiences but also to leave a lasting impression on how they understand an issue.

## Project Context

For this project, we aimed to create visualizations exploring global technology layoffs from 2020 to 2025. Our dataset allowed us to examine layoffs across different companies, countries, and time periods, revealing how workforce reductions varied geographically and over time. We utilized the Five Design Sheet (FdS) methodology to brainstorm, develop, and refine our visualization designs, progressing from initial ideas to final implementations. Our analytical visualization focused on presenting the data through multiple charts that would allow users to explore patterns and comparisons, while our persuasive visualization explored more interactive approaches, including a three-dimensional globe, to communicate the global scale of technology layoffs. Below, each design sheet is discussed in detail, outlining our thought process, alternative concepts, and the decisions that shaped our final designs.

## The Data: Global Tech Layoffs

Our group sought to create analytical and persuasive data representations about technology layoffs across the world. We obtained the Global Tech Layoffs Dataset, which provided information about layoffs at technology companies from 2020 to 2025. To see the complete dataset, use this link:

[Global Tech Layouts Dataset](https://www.kaggle.com/datasets/blixture/global-tech-layoffs-analysis-dataset)

We felt this data would be compelling to our classmates because many of us are preparing to enter the workforce, and technology companies represent major employment opportunities for college graduates. Further, layoffs vary across companies and countries, so highlighting global trends and outliers helps viewers understand the broader scope of employment instability in the technology industry. For our classmates interested in pursuing careers in technology, these trends are particularly relevant as they consider their future employment opportunities.

The data included the number of employees laid off during individual events, as well as the company, headquarters city, country, industry, and date associated with each event. Additionally, some categories recorded companies’ funding stages and classified layoffs according to their size. Another area of interest was how layoffs changed over time. The dataset included the year, quarter, month, and week of each event, allowing us to identify periods with particularly high numbers of layoffs. Separate summary files also recorded the number of layoff events, employees laid off, and companies affected by country, industry, and year. All of this data could be compared across geographic regions and time periods, allowing us to examine both individual layoff events and broader global trends.

## Ideation for Analysis Visualization

### Design Sheets #1 and #2: Initial Ideation and Geographic Bubble Chart

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*p7nnaJwQJP-dzI5RqOIiiQ.png" alt="Images of Design Sheets #1 and #2.">
  <figcaption>Images of Design Sheets #1 and #2.</figcaption>
</figure>

**Description:** We began by brainstorming different ways to visualize global technology layoffs from 2020 to 2025, focusing on how bubble charts could communicate differences in the scale of layoffs across countries. Our initial sketches explored representing countries as circles of different sizes, with larger bubbles indicating greater numbers of layoffs. We considered arranging these bubbles geographically, using colors to distinguish regions, and incorporating interactive features such as hovering over individual bubbles to reveal additional information. We also explored combining the bubbles with a timeline to show how layoffs changed over time.

**Discussion:** We felt that bubble charts offered a visually engaging alternative to traditional bar charts, making differences in magnitude immediately noticeable. However, arranging bubbles geographically presented challenges, particularly when countries had significantly different layoff totals. Larger bubbles could dominate the visualization, while smaller countries might become difficult to identify or compare. We also recognized that although bubble sizes were effective at communicating broad differences, they were less precise for comparing exact values.

### Design Sheets #3, #4, and #5: Exploring Interactivity and Final Realization

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*JSfgo8mOl8sAazlab3XLcg.png" alt="Images of Design Sheets #3, #4, and #5.">
  <figcaption>Images of Design Sheets #3, #4, and #5.</figcaption>
</figure>

**Description:** Building on our initial ideas, we explored how a timeline and interactive filtering could make the visualization more informative. We considered allowing users to select specific years, highlight countries, and observe changes in layoffs between 2020 and 2025. Our final design combined these ideas into a bubble scatterplot, with years represented on the horizontal axis and the total number of layoffs on the vertical axis. Bubble size represented the size of each country’s technology sector, while color distinguished geographic regions. We also incorporated a timeline slider and interactive bubbles to allow users to explore individual countries and compare changes over time.

**Discussion:** Combining the bubble chart with a timeline allowed us to communicate both the geographic distribution and historical development of technology layoffs. However, we recognized that excessive bubble movement could distract users and make comparisons difficult. We therefore favored a more structured layout that maintained visual clarity while still allowing interaction. Our final design balanced visual engagement with analytical readability, although comparing bubble areas remained less precise than comparing values along a common axis. Ultimately, these design choices helped us create a visualization that communicated the scale of global technology layoffs while encouraging users to explore the data themselves.

## Final Analysis Visualization

In our final analysis visualization, [linked here](https://datavis-sprint.netlify.app/analytical), we focused on presenting global technology layoffs from 2020 to 2025 through three distinct charts examining geography, industry, and time. Our first visualization uses a packed bubble chart in which each circle represents a country, with its area proportional to the number of employees laid off and darker shades of red indicating higher layoff totals. Users can move through different years or play an animation to observe how layoffs change geographically. Our second visualization uses a ranked bar chart to compare the total number of employees laid off across industries, while our third uses a quarterly trend chart to highlight changes in layoffs over time, including the three largest spikes. Users can switch between these three views, allowing them to explore different aspects of the same dataset.

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*OYNpOaYQfzwwdBKQZ7_A0Q.png" alt="By Country Data (circle-packed bubbles).">
  <figcaption>By Country Data (circle-packed bubbles).</figcaption>
</figure>

If we had more time and resources to complete the project, there are several features we could have added to the visualization:

1. **Side-by-Side Country Comparisons:** Allowing users to select multiple countries and compare their layoff totals directly could make differences easier to interpret than comparing bubble areas alone.
2. **Additional Filtering Options:** Introducing filters for individual companies or specific date ranges could allow users to investigate layoffs in greater detail.
3. **Linked Visualizations:** Connecting the three charts so that selecting a country or industry automatically updates the other views would help users explore relationships between geography, industry, and time.
4. **Percentage-Based Comparisons:** Including layoffs as a percentage of a country’s technology workforce could provide additional context, since countries with larger technology sectors may naturally have higher absolute layoff totals. This would require reliable additional workforce data.
5. **More Detailed Timeline:** Allowing users to switch between monthly, quarterly, and yearly views could help identify shorter periods of significant layoffs that might be less visible in the current quarterly chart.

## Ideation for Persuasion Visualization

We felt that the part of our data with the most impactful implications was the geographic distribution of technology layoffs. If our visualization could demonstrate how layoffs affected countries around the world and how their severity changed between 2020 and 2025, then it could persuade viewers to recognize the global scale of employment instability in the technology industry. We wanted to move beyond individual company headlines and show how widespread the problem was, so the first step in our ideation process was to consider what visualizations could communicate both geographic differences and changes over time.

We also used the Five Design Sheets methodology to create low-fidelity sketches of potential data visualizations. We began by considering several ideas in Design Sheet #1. We then focused on three principle designs, which we developed in Sheets #2, #3, and #4. For Design Sheet #5, we combined elements from these designs to create a sketch of our final visualization.

### Design Sheet #1: Ideation

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*gUhcWKPrZdYkFjnyv4KQNA.png" alt="Design Sheet #1">
  <figcaption>Design Sheet #1</figcaption>
</figure>

As we can see above, our first design sheet for the persuasion visualization was primarily a brainstorming of potential ideas for our final website. We began with an interactive world map where countries would be highlighted according to their layoff totals. We also considered a traveling character whose posture or expression would change depending on the number of layoffs in each country. Another idea was a tree diagram that would organize countries according to the scale of layoffs, allowing users to move between larger and smaller values. Our final idea was an old-fashioned job application website that would display employment-related headlines for different countries. After comparing these ideas, we decided to focus on a geographic visualization that could communicate the global reach of layoffs without introducing too many additional elements.

### Design Sheet #2

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1084/1*fa-Onx24llrVWrQTRROCuA.png" alt="Design Sheet #2">
  <figcaption>Design Sheet #2</figcaption>
</figure>

Our first principle design was an interactive world map that allowed users to explore layoffs in different countries. The map would display country borders, and users could move a cursor around the world to highlight individual locations. We also considered making the cursor resemble a student or businessperson to encourage exploration. Hovering over a country would display information about its layoffs, while clicking on a region would expand it to show more specific details. The main advantage of this design was that it provided a familiar geographic layout and allowed users to investigate countries individually. However, we recognized that smaller countries could be difficult to hover over or select, particularly when several countries appeared close together.

### Design Sheet #3

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:874/1*j8jR8C1enrIwpViPkj-45Q.png" alt="Design Sheet #3">
  <figcaption>Design Sheet #3</figcaption>
</figure>

Our third design sheet explored the idea of replacing the flat world map with a three-dimensional globe. We wanted users to select a year from a dropdown menu and rotate the globe to see how many employees were laid off in different countries during that period. Countries would be distinguished using different shades and patterns, with a legend explaining the number of layoffs represented by each. Clicking on a country would open additional information about its layoffs. We felt that this design was relatively simple and allowed users to focus on the geographic distribution of layoffs without overwhelming them with information. However, we questioned whether rotating the globe would be as intuitive as navigating a conventional map.

### Design Sheet #4

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:794/1*YzSg9i3MI_1XtWhEvX5-Zw.png" alt="Design Sheet #4">
  <figcaption>Design Sheet #4</figcaption>
</figure>

Our fourth design sheet built upon the globe concept by introducing a timeline slider and a color gradient to represent layoff severity. Rather than selecting a year through a dropdown menu, users would move a slider between 2020 and 2025 to observe how the number of layoffs changed across countries. Countries would be highlighted using different shades of red depending on their layoff totals. We felt that this design was more effective at communicating changes over time because users could move directly between years while remaining on the same visualization. However, we recognized that the color gradient might be difficult to distinguish against the globe’s background, particularly for countries with relatively small layoff totals.

### Design Sheet #5

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:880/1*G3zL5yOsxVxDusmJufukDg.png" alt="Design Sheet #5">
  <figcaption>Design Sheet #5</figcaption>
</figure>

Our final design sheet captures what we envisioned for our persuasive visualization. Since our goal was to communicate the global scale of technology layoffs rather than simply provide data for analysis, we wanted to create an experience that encouraged viewers to explore how layoffs changed across the world. We decided to combine the three-dimensional globe from Design Sheet #3 with the timeline and color gradient from Design Sheet #4.

Our final concept featured a globe where countries would be highlighted according to their layoff totals, with darker shades representing more severe layoffs. A timeline at the bottom would allow users to move between 2020 and 2025, while a play button would automatically advance through the years. Users would also be able to rotate the globe and hover over individual countries to see more information. We hoped this would help viewers understand both the worldwide reach of technology layoffs and how their distribution changed over time.

## Final Persuasion Visualization

Using the FdS as a guide, we developed our interactive globe. The link to our persuasive visualization can be found [here](https://datavis-sprint.netlify.app/).

The visualization allows viewers to move through the years 2020 to 2025, guiding them toward an understanding of how technology layoffs affected countries around the world. First, viewers see the global distribution of layoffs through countries highlighted in different shades of red. They can then use the timeline to observe how the distribution changes over time and select individual countries to examine the companies and events contributing to those totals. Overall, we feel that the visualization communicates the scale of technology layoffs effectively, although we have several reflections on how our original sketches changed during implementation.

### Persuasion Visualization: Interactive Globe

<figure>
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*0B0g1e47btaHAyAzo39t9Q.png" alt="Final Visualization: Interactive Globe">
  <figcaption>Final Visualization: Interactive Globe</figcaption>
</figure>

Our final visualization displays a three-dimensional globe with countries highlighted according to the number of employees laid off during the selected year. The goal is to demonstrate that technology layoffs are not isolated incidents affecting only a few major companies, but a global phenomenon that changes over time. Users can rotate the globe, move the timeline slider between 2020 and 2025, or press play to watch the changes automatically. A counter displays the total layoffs recorded worldwide for the selected year. Clicking on a country opens a panel showing its number of employees laid off, total layoff events, and some of the companies associated with those layoffs. For example, in 2020, the visualization records 80,998 layoffs worldwide, including 50,380 in the United States across 455 events.

**Changes from FdS sketches to implementation:**

- In Design Sheet #2, we originally considered a flat world map with a character-shaped cursor that would highlight countries when users hovered over them. We decided to use the three-dimensional globe explored in Design Sheets #3 and #4 because it provided a more engaging way to explore the geographic distribution of layoffs.
- Our third design sheet proposed a dropdown menu for selecting individual years. We instead implemented the timeline slider and play button from our later sketches, allowing viewers to observe changes over time more continuously.
- Our final design sheet included a globe, color gradient, and timeline. We expanded upon this by adding a country information panel, an option to jump directly to a country, and compressed and linear color scales. These additions provided more detailed information and gave users greater control over how they explored the data.

**Feedback and reflection:**

- One limitation we identified in our initial sketches was that smaller countries could be difficult to select. Although the globe makes the visualization more engaging, this issue remains relevant. The option to jump directly to a country helps address this problem.
- We also recognized that differences in layoff totals between countries could make the color gradient difficult to interpret. The compressed and linear scale options help users examine these differences, although the compressed scale changes how strongly differences between countries appear visually.
- In our final design sheet, we questioned whether the play button might encourage users to passively watch the animation rather than interact with the globe. We still recognize this limitation, but the ability to rotate the globe, select countries, and examine individual company data provides opportunities for further exploration.

## Demo Video of Both Visualizations

{% include video id="CwGpckm7F5k" provider="youtube" %}

*Tech Layoffs Visualization Website Demo*

Through our demo video, we demonstrate how persuasive and analytical visualizations have different strengths. Our analytical visualization presents viewers with three different charts examining technology layoffs by country, industry, and time, giving them the flexibility to explore specific aspects of the dataset. This allows users to identify patterns and make their own comparisons, but it also means that their understanding depends on how they choose to interact with the data. Our persuasive visualization, on the other hand, uses an interactive globe to guide viewers through the global distribution of layoffs from 2020 to 2025. The use of color, animation, and a timeline draws attention to the geographic scale of layoffs and how it changes over time. However, focusing on this particular story means that other relationships, such as differences between industries, receive less attention.

Our visualizations complement each other because the analytical dashboard allows viewers to investigate broader trends and comparisons, while the persuasive globe encourages them to consider the worldwide impact of technology layoffs. Together, these visualizations offer a more complete understanding of the dataset by allowing viewers to both explore the information independently and experience a more guided interpretation. By combining analytical and persuasive visualization, we hope to encourage conversations about employment instability in the technology industry and how layoffs affect workers across the world.

---

*Originally published on [Medium](https://medium.com/@abkamran_80399/visualizing-global-tech-layoffs-understanding-an-industry-in-crisis-2020-2025-3fa4848f747d) by our Design Sprint 2 team.*

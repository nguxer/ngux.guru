<p align="center">
  <img src="assets/banner.gif" alt="Nitin Gupta. Websites people stop scrolling for." width="100%">
</p>

<!-- Fill in before publishing (kept as comments so nothing unverified renders):
     YEARS: [?] years designing products and brands
     LINKEDIN FOLLOWERS: [?]
     PAST TEAMS / COMPANIES: [?] -->

I build brands and websites that get talked about, and I open-source the machine that builds them.

Co-founder of [NitiBhav Creative Consulting](https://nitibhav.com) with Bhavna Negi. We make logos, packaging, social feeds, street campaigns and websites for startups in Delhi, Noida, Bengaluru and Toronto. Every price is on our website, and every client gets every file.

I write about UX, AI and product design on [LinkedIn](https://linkedin.com/in/beingniting) as @beingniting.

---

## The work clients paid for

| Client | What we did | What happened |
|---|---|---|
| Nivika ChemoPharma | Website design | "A stunning website that truly reflects our values." Satyan Vipul Mangalbhai Patel, CEO |
| Tax Partner App | Social media | Followers tripled in three months |
| ZivComms | Social strategy | Leads up 40% |

Also on the shelf and on the street: brand identity and packaging for Mahe Fragrances, and the logo and campaign for HEAD Lifestyle.

---

## Most AI motion prompts are one line long

We read 245 public prompts people use to make Claude a motion designer. Every one of them. Then we scored each one on a single question: does this prompt teach the model anything?

| Score | Prompts | Share |
|---|---|---|
| 1 to 2 out of 5: a one-liner, usually "make a 15-second showreel, go all out" | 187 | 76% |
| 3 out of 5: some direction, no system | 31 | 13% |
| 4 to 5 out of 5: a full production spec | 27 | 11% |

The top 11% do the same few things. They commit to one concept and one continuous world. They run on a beat grid. They ban the tells: particles, glows, crossfades, bouncy easing. They write every frame as a pure function of time, render with real motion blur, and check the frames before they render the film.

The other 89% leave all of that to chance.

So I turned the top 11% into a skill.

---

## scroll-film-site

A Claude skill that builds $3,000 to $5,000 websites: a cinematic film scrubbed by scroll, with the copy, the shop and the story built around it. It also makes the films.

What it ships with. Not described. Shipped and tested.

- A page template for a pinned full-screen film, step copy that fades in over it, a step rail, a rolling numeral and tasting cards, then shop, story and subscribe sections. It works on mobile, with reduced motion, with keyboard only, and with JavaScript off.
- A film pipeline. It stitches the clips, cuts WebP frames and samples the backdrop colour. A checker flags colour drift and seams before you ship. On a live reference site it caught a camera jump at frame 118 that a visual skim misses.
- A motion engine. You write the film as code and render it at 60 fps, with subframe motion blur and a soundtrack generated in code, normalised to -14 LUFS. The banner above was rendered with it.
- Browser QA that must print PASS. It checks that every step fires in order on desktop and on mobile, with no errors and no failed requests. Anchors have to land clear of the nav, and hidden buttons have to stay out of the tab order.
- A design hard pass before anything ships, run through Emil Kowalski's design-engineering skills and UI UX Pro Max.
- The prompt library: all 245 prompts, credited to their creators, each with our summary, lesson, techniques and score.
- The client playbook: intake questions, a 10-day timeline with sign-off gates, a one-page proposal, and the $3,000 and $5,000 packages.

Three ways to make the hero, chosen by product:

```mermaid
flowchart LR
    B[Brief: 5 lines] --> R{Product}
    R -->|physical| A[Video-model film: Veo, Omni]
    R -->|digital| C[Code-made film: seek of t]
    R -->|type and UI| D[Live motion on scroll, no frames]
    A --> F[Frames + film check]
    C --> F
    F --> P[Page]
    D --> P
    P --> Q[QA: PASS]
    Q --> H[Design hard pass]
    H --> S[Ship]
```

It's live and MIT licensed: [nguxer/scrollbased-animation-website](https://github.com/nguxer/scrollbased-animation-website)

```bash
npx skills add https://github.com/nguxer/scrollbased-animation-website --skill scroll-film-site
```

---

## Work with us

You want the site, not the skill? NitiBhav builds it. Brief signed off on day one, a preview on day two, live in ten working days.

[nitibhav.com](https://nitibhav.com) · [nitibhavcc@gmail.com](mailto:nitibhavcc@gmail.com) · [LinkedIn](https://linkedin.com/in/beingniting)

<sub>The 245 prompts belong to their creators. The library credits and links every one, via <a href="https://prompt-motion.com">prompt-motion.com</a>.</sub>

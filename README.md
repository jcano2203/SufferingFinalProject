# On the Bottom

An interactive scrolling website about suffering, made as the creative final project for HNSM 465 (Senior Honors Seminar) at Dominican University.

The reader scrolls down through four levels: the Book of Job, Shakespeare's *King Lear*, Primo Levi's *Survival in Auschwitz* and Nathanael West's *Miss Lonelyhearts*. Each level shows what the character loses and what is left at the bottom.

## How it's built

- One static `index.html` file: HTML, CSS and vanilla JavaScript. No frameworks, no build step.
- An `IntersectionObserver` starts each effect (counters, strike-throughs, fade-ins) when its section scrolls into view.
- Counters animate with `requestAnimationFrame` and an easing curve.
- Lear's knight counter is a sticky scrollytelling panel: whichever quote is in the middle of the screen sets the number.
- A text-scramble effect turns Primo Levi's name into his prisoner number.
- A depth gauge maps scroll position to depth and highlights the current level.
- Responsive layout, with a top progress bar on phones.
- Accessible: real headings, readable contrast, and support for `prefers-reduced-motion` (every animation is replaced by its final state).
- Hosted on GitHub Pages.

## Sources

The Book of Job (KJV) · Shakespeare, *King Lear* (Folger) · Dante, *Inferno* XXVI · Primo Levi, *Survival in Auschwitz* · Nathanael West, *Miss Lonelyhearts*. The Levi and West material is paraphrased, except for one marked quote.

## Author

Jorge Cano

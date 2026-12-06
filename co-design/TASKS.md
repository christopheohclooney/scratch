# co.design rebuild: tasks

How to use: save as TASKS.md next to CLAUDE.md. Every session prompt is the same shape: "Read CLAUDE.md and TASKS.md. Plan mode. Do Phase N only, then tick the tasks off." Check each phase in the browser before starting the next.

Priority key: P1 ships before launch. P2 and P3 only after launch.

## Phase 0: Prep (you)

- [ ] Unzip the Webflow export into webflow-export and treat it as read-only
- [ ] content/projects.csv in place
- [ ] Full-page screenshots of every live page at 1440 and 390 wide, in reference
- [ ] Screen recordings of a slow top-to-bottom scroll of every page at 1440, plus the homepage at 390, in reference/video (Cmd+Shift+5 on a Mac). Screenshots can't show motion, so these are the ground truth for the animation work.
- [ ] CLAUDE.md saved from the v2 brief, with the Motion block at the bottom of this file added

## Phase 1: Audit (session 1, no building)

- [ ] 1.1 Extract design tokens from the exported CSS: fonts, colours, type scale, spacing, breakpoints
- [ ] 1.2 Motion inventory. Webflow keeps interactions in the exported JS and tags animated elements with data-w-id in the HTML. Write motion-inventory.md as a table: page, element, trigger (page load, scroll into view, scrubbed while scrolling, hover, click), effect, duration, easing, start and end offsets, mobile behaviour, and priority P1 to P3. Cross-check against the recordings and flag anything the code doesn't explain.
- [ ] 1.3 Check for third-party animation in embeds or custom code: Lottie, GSAP, smooth scroll libraries, marquee scripts
- [ ] 1.4 Group the inventory into reusable effects (reveal, parallax, scrub, pin, marquee, hover, menu) and propose one approach per effect. Wait for my approval before Phase 2.

## Phase 2: Foundation (session 2)

- [ ] 2.1 Scaffold Astro, folder structure, vercel.json stub
- [ ] 2.2 Base layout, tokens, self-hosted fonts
- [ ] 2.3 Header, mobile menu, footer
- [ ] 2.4 Motion module: one small shared file driven by data attributes (for example data-motion="reveal"), covering every effect type from 1.4
- [ ] 2.5 Selected works strip, built on the motion module
- [ ] 2.6 Temporary test page showing every effect at 1440 and 390 (delete before launch)

## Phase 3: Pages (one session each)

- [ ] 3.1 Homepage: layout, content and motion from the inventory
- [ ] 3.2 Case study template and Designit: layout, CSV copy, CMS images, and the motion every case study shares
- [ ] 3.3 LIFTED and GAMESTAKE
- [ ] 3.4 MR.SEO and THE ACCESS GROUP (YouTube embeds)
- [ ] 3.5 About
- [ ] 3.6 Contact and form handler

## Phase 4: Motion QA (one session)

- [ ] 4.1 Compare every page to the recordings and tune timing, easing and offsets
- [ ] 4.2 Mobile at 390 and 768, and a check on a real iPhone in Safari (address bar resizing affects scroll positions)
- [ ] 4.3 Reduced motion: every animation off or simplified
- [ ] 4.4 No-JS and slow-load: content is visible without JS, and nothing stays hidden if a script fails
- [ ] 4.5 Performance: transform and opacity only, no scroll listeners, no layout shift from animated images, Lighthouse 95 or above
- [ ] 4.6 Recalculate scroll positions after fonts and lazy images load

## Phase 5: Launch (one session)

- [ ] 5.1 SEO tags, sitemap, favicon, Open Graph
- [ ] 5.2 vercel.json redirects, link check, alt text
- [ ] 5.3 Push to GitHub, import into Vercel, preview URL, I check it
- [ ] 5.4 DNS cutover (find where DNS is managed first)
- [ ] 5.5 Confirm it is live on the domain, then cancel Webflow

## Motion block (add to CLAUDE.md)

- Approach: native CSS scroll-driven animations (animation-timeline with view and scroll) for simple reveals and parallax. GSAP with ScrollTrigger for pinned, scrubbed or sequenced scenes. GSAP is free for commercial use. Load it only on pages that need it, and ask me before adding it.
- Fallback: where scroll-driven animations aren't supported, use an IntersectionObserver that adds a class.
- Default visible: content is visible by default. Hidden-until-revealed styles only apply after JS adds a class to the html element.
- Performance: animate transform and opacity only. No scroll event listeners.
- Accessibility: respect prefers-reduced-motion everywhere.
- Mobile: gate heavy effects with matchMedia, and give mobile the simpler version where the inventory says so.
- Reuse: define each effect once and apply it through data attributes. No one-off per-page scripts.

## Scope control

Animation is the biggest risk to the date. P1 effects, the ones that define the feel (hero, selected works strip, menu, section reveals, any pinned or scrubbed scene on the homepage), ship at launch. Small hovers, secondary parallax and polish are P2 and P3 and go in after launch. A site that is right and live by the 11th beats a perfect one that misses the 13th.

## Suggested schedule

- Sun 6: Phases 0 and 1
- Mon 7: Phase 2
- Tue 8: tasks 3.1 and 3.2
- Wed 9: tasks 3.3 to 3.6
- Thu 10: Phase 4
- Fri 11: Phase 5, live on the domain
- Sat 12: buffer

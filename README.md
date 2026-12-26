# THI-Green-Portal
GreenPrompt - THI GreenAI Portal prototype
Module 3, Task 6 (AI-Assisted Prototyping) - UXDM_VCUX, TH Ingolstadt, WS 26
GreenPrompt is a mobile app concept for the THI GreenAI Portal. It helps students see what their AI use costs (energy, CO2, water, money) and nudges them to use AI more mindfully. Its core feature is Prompt Pfand, based on the German bottle deposit: asking AI costs a virtual token deposit, and you get it back once you actually use the answer. No real money is involved.
Problem
Students use AI tools many times a day, but each request feels free and invisible. They rarely think about its energy use, cost or environmental impact, or whether they need AI at all.
Users
Mia, 2nd-semester UX student: uses chatbots for every summary and generates many images per moodboard.
Jonas, computer science student: runs API calls for a project and doesn't know what model size he needs.
Secondary: lecturers who want guidance on AI use in their courses.
Key features
AI footprint (Home): this week's AI use as estimated energy, CO2, water and cost, shown in everyday terms.
Prompt Pfand: before asking, choose to solve it yourself (+2 tokens), use a small model (deposit 2) or a big model (deposit 6). The bottle fills to show the deposit.
Return the bottle: confirm you used the answer to get the deposit back; share it to the shelf for +1 token.
Answer shelf: reuse answers other students already asked for, instead of generating them again.
Learn and Wrapped: 2-minute lessons, a higher-or-lower quiz, a Responsible AI certificate and a shareable semester recap.
Rewards are for solving tasks yourself, using what you ask for and sharing helpful answers. They never reward using more AI.
User flow
![User flow](docs/user_flow.png)
Home: see the weekly footprint, tap "Ask with Prompt Pfand".
Before you ask: type the task, pick solve myself / small model / big model, or reuse a matching answer from the shelf for free.
Return the bottle: "Did you use this answer?" Yes returns the deposit; the share toggle adds the answer to the shelf. "I didn't need it" keeps the deposit.
Answer shelf: reuse shared answers, flag wrong or private ones.
Side flows: Learn (lessons, quiz, certificate) and Semester Wrapped (slide to open the box).
Lo-fi wireframes
Greyscale mobile wireframes (390 x 844). Dashed outlines mark the 3D objects planned for hi-fi.
![Lo-fi screens 1-3](lofi/overview_1-3.png)
![Lo-fi screens 4-6](lofi/overview_4-6.png)
High-fidelity prototype
Style based on our inspiration (a Cosmic checkout UI, 3D product cards and a reward modal from Pinterest): soft lavender-grey background, white rounded cards, purple accent with a touch of orange, glassy 3D objects and black pill buttons.
Interactive parts: the bottle fills as you pick a model, the share toggle changes the refund, the quiz gives feedback, and the slider opens the Wrapped box.
![Hi-fi screens 1-3](hifi/overview_1-3.png)
![Hi-fi screens 4-6](hifi/overview_4-6.png)
Interactive prototype: [add the shared prototype link here]
Iteration log
Version	What changed
v1	Lo-fi wireframes generated as desktop web screens. Rejected: the concept is a mobile app.
v2	Lo-fi rebuilt as 6 mobile screens. Campus tree idea removed. Pfand bottle, sphere and box shown as placeholders.
v3	Hi-fi in the reference style, with working interactions.
v4	Fixes after review: loading errors in the bottle and box animations, unreadable faint stats on the closed Wrapped box.
AI prompts used
Ideation (Task 5), course Divergent Thinking template, filled in:
> Task: Generate a wide range of divergent ideas for a UX design challenge. Focus on quantity and variety, not refinement.
> Actor: You are a creative ideation assistant helping UX Design students break out of idea blocks.
> Context: THI GreenAI Web Portal - make students aware of the energy, cost and environmental impact of their AI use and teach responsible use, with a gamified experience. Target users: THI students. Goal: turn awareness into lighter AI habits without guilt-tripping. Stage: early ideation.
> Output: at least 30 sticky-note ideas in 5 themes, practical and wild.
Prototyping (Task 6), main prompts in order:
"Generate lo-fi wireframes for the three remaining concepts (footprint dashboard, Prompt Pfand with a bottle visual, Learn and Wrapped). Use the attached inspiration. Remove the campus tree concept."
"Not website screens - make mobile app screens, in the style of the inspiration."
"Now make the hi-fi prototype for the same screens, using the design style from the inspiration."
Open questions
Students could claim they used an answer just to get tokens back.
Shared answers may contain private or wrong information.
Energy figures are estimates and need cited sources.
The concept has not been tested with users yet.
Files
`lofi/` - lo-fi screens, single and overview
`hifi/` - hi-fi screens, single and overview
`docs/` - user flow, ideation board images, the ideation summary (PDF) and the demo slides (PDF)
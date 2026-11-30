# Chapter 7 updates: Fields and Quanta

This file tracks the work on chapter 7: the page `docs/qft.md`, and later its script, deck and video.

Each round of work is an iteration with a letter. Each item in it has a number, so an item is referred to as, for example, A3. A new round gets a new letter, and old items are never renumbered.

Status words: **Done** (applied), **Open** (waiting for a decision or for work), **Kept** (decided to leave as is), **Noted** (for the record, no action).

Rules carried over from chapter 6: Claude doesn't start the script until Hanh says the page is final and it is committed. Open items go on the dev page with three choices (unresolved, accept suggestion, other), through `python3 updates/refresh_links.py 07-qft`; only open items show there. Run it with `--strip` before a commit. Reviews run as one fresh agent per dimension, in parallel. Material that only a later chapter needs is cut from this one. Pushes go to `main`.

## What is left to resolve

### Waiting for Hanh

| ID | The question | Claude's suggestion |
| --- | --- | --- |
| A1 | Is the outline of iteration E the right structure for the chapter? | Not yet: readers 6.5 and 6, see F. |
| G11 | Chapter 6's page says Fields and Quanta takes up the negative-energy wave functions; that is now the chapter after. Change the page? Is the new page chapter 8? | Change the two sentences on the page; call it chapter 8. |
| A3 | Which system shows what a field is? | A stretched string, then light. |
| A4 | Where does the positron go? | Section 9, after the tool exists; its two-step algebra in a box. |
| A6 | What happens to the material the outline leaves out? | Park it on a reference page and repoint the later chapters' links, as for chapter 6. |

### Waiting for work

A first draft of the page exists (iteration G). It is unreviewed, too long (G4) and has eight figures to draw (G5).

---

## A. Outline (2026-11-28)

Hanh: "let's do chap 7", then "work on the structure only. create an outline".

### Where the reader stands

- **Chapter 3** gave the quantum spring: its energy comes in rungs, two operators step up and down the ladder, and there is a lowest rung.
- **Chapter 5, section 10** said a wave function can't count particles that come and go, and promised that a field can: each wave of the field is a spring, and the rung it is on is the number of particles.
- **Chapter 6** left two of the four wave functions with negative energy.
- **The page as it stands** is 4,900 words in the older style. Its first section is the positron section moved from chapter 6, which states three things a way out of negative energies has to do: stop the fall, account for positrons and pairs, keep the equation. The rest covers the field operator, three field types and their transformation laws, the free scalar field's modes, second quantization, the two pictures of time evolution, and why the Heisenberg picture is used.

### The chapter's question

How can a theory count particles that come and go, and does that deal with the negative energies?

### The line of the chapter

A pair of particles can appear out of light, and chapters 5 and 6 couldn't say how. A field is a collection of springs, one for each wave pattern. Chapter 3 put a spring's energy in equal lumps, and the number of lumps can change by one. A lump in a field's wave pattern has a particle's energy and a particle's momentum, so there the count of lumps is a count of particles. Then the electron's negative-energy waves stop being states to fall into and become the making of positrons.

### Sections

| # | Section | What it does | What the reader has at the end | Figure |
| --- | --- | --- | --- | --- |
| | Opening | States the question and the three requirements. Shows where the chapter ends up: a table of "wave function" against "field" (what it is a function of, what it gives, how many particles it can hold). | The goal. | |
| 1 | The puzzle left open: a pair out of light | Picks up where chapters 5 and 6 stopped. A packet of light goes in, and an electron and a positron come out: the count went from none to two. Chapter 5 said a wave function has no place to put "two more", and chapter 6 left two negative-energy wave functions unexplained. The section sets out both loose ends and the three requirements as what the chapter has to deliver. | The unresolved issue, restated as a task. | The pair: before and after, with the counts. |
| 2 | A classical field, taken apart into springs | Ordinary physics, with no quantum mechanics yet, and the section says so at its start. First what a field is: something with a value at every point, such as the height of a string at each place along it, or the electric field at each point of space. Then how it moves. The string is joined into a loop, so that waves can travel round it. Any motion is a sum of travelling wave patterns, each with its own wavelength and its own frequency, and each going its own way without disturbing the others. The amount of one pattern obeys the equation of chapter 1's spring. Light is the same, with the electric and magnetic field in place of the string. | What "a field" and "a pattern" are, classically. That each pattern has one wavelength, one direction of travel and one frequency. | The loop of string with two or three travelling patterns, each beside its spring, with its frequency. |
| 3 | The quantum step: one pattern gets its ladder | This is where the field is quantized, and the section says so. It works with a single pattern, and so a single frequency ω, and states that before anything else. Chapter 3's quantum spring replaces that one classical spring: its rungs are evenly spaced, ħω apart for this ω, so the rung number counts identical lumps of energy, which chapter 3 called quanta, and it can go up or down by one. Only then: do the same for every pattern. Each has its own ω and so its own step, larger for shorter wavelengths. The section says plainly that this is a count of lumps of energy and not yet of particles: a lump in a molecule's bond has an energy and no momentum, and it goes nowhere. | What is being counted, for one frequency at a time, and that the count can change. | One ladder for the one pattern, with its step marked ħω and the rung number read as a number of lumps. |
| 4 | When a lump is a particle | Again one pattern first, of wavelength λ and frequency f, travelling one way. A lump in it has the energy hf and also the momentum h/λ, because the pattern travels. For light those are a photon's energy and momentum, tied together as chapter 4's rule requires. A lump with a particle's energy and momentum, that comes in whole numbers, is what we call a particle. So the count of lumps in this pattern is the count of photons with this momentum. All lumps in one pattern are identical, which is why every photon of one kind is exactly alike; lumps in different patterns differ, as blue light's photons carry more energy than red light's. The state of the whole field is a list: how many in each pattern. The section closes on the list with every entry zero: the state with no particles, the vacuum. Nothing is below it, which meets the first requirement for light. Chapter 3's lowest rung still has energy; one sentence, the rest in a box. The section states the photon's energy and momentum itself, since chapter 2a gave them only in a box. | Particles as rungs, earned. The vacuum as the lowest state. | A row of ladders, one per pattern, drawn with different steps, wider for shorter wavelengths, with a few rungs filled. |
| 5 | The field makes and removes particles | The field's value at a point becomes an operator built from every pattern's step down and step up. For one pattern it has two parts. The part whose phase turns the usual way goes with the step down: it removes a lump. The part whose phase turns the other way goes with the step up: it adds one. So a wave that turns "the wrong way" in time is not a state with negative energy. It is the mark of adding a particle. This is what "the wave function becomes a field" means: one was the amplitude to find the one particle at a point, the other adds or removes a particle there. | The field operator, how it differs from a wave function, and what a phase turning the other way means in it. | The same point x under a wave function and under a field. |
| 6 | The electron's wave, treated as a field | The chapter's assumption, stated as one. Light is a wave that turned out to come in particles. The electron is a particle that turned out to come with a wave. So treat Dirac's ψ as a field like light's, take it apart into patterns, and give each its ladder. This is a new step and not a consequence of chapter 6, and its results are what justify it. The lumps of the positive-energy patterns have an electron's energy and momentum. The negative-energy patterns are the ones whose phase turns the other way, and by section 5 they go with adding a particle: a second kind, with the electron's mass and the opposite charge, which is the positron. Its properties come from the conjugation, in a box. | That the electron's field is an assumption, why it is a reasonable one, and what the negative-energy patterns turn into. | Two ladders per pattern, one for electrons and one for positrons; the existing figure of what is reversed, with the box. |
| 7 | The pair, and what is still owed | Section 1's event in the new terms: one step up on an electron's ladder and one on a positron's, with the light's ladder going one step down. Then the three requirements, one by one. Keep the equation: met, since the patterns are the Dirac equation's own. Account for positrons and pairs: the positron is there, and a pair fits as two steps; how light causes them is owed to the chapter on quantum electrodynamics. Stop the fall: shown for light in section 4; for the electron it needs the rule that no pattern holds two electrons, which is owed to Field Quantization. The section says plainly which parts are shown and which are owed. | The answer to the chapter's question, with an honest account of what waits. | The pair as three ladders, before and after. |
| | Where this comes back | Action and Lagrangians: the rule for how a field moves. Field Quantization: why two electrons can't share a pattern, and the energy coming out positive. QED: how light makes a pair. | | |

Target length: about 3,000 words of main text, close to chapters 4 and 5.

### What leaves the page

By the rule from chapter 6, each of these is introduced by the later chapter that uses it, or not at all.

| Material on the page now | Why it leaves |
| --- | --- |
| The notation box on spacetime points, components and value spaces | Nothing in the outline uses it. |
| Scalar, vector and spinor fields, their transformation laws, and the three free equations | Action and Lagrangians builds these. |
| The Fourier expansion and the Hamiltonian of the free scalar field | The string does the job in words; the algebra belongs to Field Quantization. |
| The lattice picture of local oscillators coupled to their neighbours | A second picture of the same idea. One box at most. |
| "Second quantization" and "operator-valued distributions" | A name and a caution, neither needed to follow the chapter. |
| The Schrödinger and Heisenberg pictures, and "Why Heisenberg" | Needed when fields are given equations of motion, which is the next chapter. |
| "Building one-particle states" | Folded into section 6 as one sentence. |
| The Dirac mode expansion with its integral and its u and v columns | Section 7 states what each part does; the formula is on the reference page. |
| The positron section's two-step derivation | It becomes a box in section 7. |

### Decisions in the outline

- **A2, the puzzle.** Decided by Hanh: "i prefer to continue on the pair. we left on an unresolved issue". Claude had proposed an atom giving off a photon. The chapter now opens on the pair and section 7 closes on it: with the field, making a pair is a step up on the electron's ladder and a step up on the positron's. The photon stays as section 4's first example of a rung that is a particle.
- **A3, the system.** A string can be seen, and its wave patterns are the standard picture of modes. Light follows as the first real field. The alternative is to start with light in a box, which is closer to the physics and harder to picture.
- **A4, the positron.** It comes last, when the reader has the tool that makes the positron reading legitimate. The opening states the three requirements so the reader knows what the chapter is heading for. This answers Hanh's objection to the section in chapter 6: it said what was found without saying what would count as a fix.
- **A5, the vacuum.** Closed in A11: it is the end of section 4, where the first requirement is met for light. The zero-point energy is one sentence and a box.
- **A6, the leftovers.** Later chapters link into this page (`qft.md#fields` and others). Parking the cut text on a reference page and repointing those links keeps the site whole until those chapters are rewritten.

### Risks

- **The chapter can't fully meet its first requirement for the electron.** That the electron's field has a lowest state depends on a rule this chapter doesn't derive (no pattern holds two electrons). Section 7 says which parts are shown and which are owed. No restructuring removes this; it is the same shape as the problem Hanh found in chapter 6b, handled by saying it at the start and at the end.
- **Section 6 is an assumption, and has to read as one.** If it reads as a deduction, the reader is misled; if it reads as arbitrary, the chapter loses its point. The reason given (light and the electron as the same kind of thing seen from two sides) has to carry it.
- **Section 5 is the most abstract section.** "A phase turning the other way is the mark of adding a particle" is the idea section 6 depends on, and it has to land with one pattern and one picture.
- **Sections 2 to 4 could read as one idea said three times.** Each has to add one thing: what a field is, what is being counted, and why the thing counted deserves the name particle.
- **The string is not a relativistic field.** One sentence has to say the picture carries over and the details differ. The string is a loop so that its patterns travel and carry momentum; a string fixed at both ends has standing patterns, which don't.

### Changes to the outline

| ID | Change | Status |
| --- | --- | --- |
| A7 | Hanh on the opening puzzle: "i prefer to continue on the pair. we left on an unresolved issue". Section 1 now opens on the pair made from light and the two loose ends of chapters 5 and 6. Section 7 is retitled "The electron's field, and the pair" and returns to it. A2 is closed. | Done |
| A8 | Hanh on the old section 2 ("If a particle were one rung of something..."): "how do you work this in? it was the rungs of energy. not number of particles". Claude: the outline claimed the conclusion before the field existed. The honest route has three steps: equal rungs mean equal lumps of energy (chapter 3 already calls one a quantum); a lump in an ordinary spring is not a particle; a lump in a field's wave pattern has a particle's energy and momentum. Hanh: "yes, update the outline". Sections 2 to 4 are reordered and rewritten: the field first, then the lumps, then when a lump is a particle. | Done |
| A9 | Hanh on section 2: "are you talking about quantized fields already?" No: section 2 is classical. It is retitled "A classical field, taken apart into springs", and section 3 "The quantum step: one pattern gets its ladder", so the titles mark where the field is quantized. | Done |
| A10 | Hanh on "its ladder of evenly spaced rungs": "for a given w. right?", then "you need to precise somewhere that you are working with a single w". Section 3 now works with one pattern and one frequency and says so first; the rungs are evenly spaced for that frequency; only then is the same done for every pattern, each with its own step. Section 4 also takes one pattern first. Section 4's figure draws the ladders with different steps. | Done |
| A11 | Hanh: "rate this outline". Claude: 7 out of 10. Five faults: the leap from the electron's wave function to a field was hidden in one clause; section 7 had four jobs; a standing pattern has no momentum, so section 4's claim needed travelling patterns; the chapter can't fully meet its first requirement for the electron; the vacuum section was thin. Hanh: "yes, update the outline and rerate". Changes: the string is a loop with travelling patterns; the vacuum closes section 4; the field operator is section 5 and gains the point that a phase turning the other way marks adding a particle; a new section 6 states the electron's field as an assumption; section 7 is the pair and the account of what is owed. Claude's rating after the change: 8.5. | Done |

## B. Three independent ratings of the outline (2026-11-28)

Hanh: "was it rated by an independent agent?" It wasn't: the 7 and the 8.5 of A11 were Claude's own. Three fresh agents then rated a clean copy of the outline, with no history and no earlier rating in it. Nothing in the outline has been changed in response yet.

| Rater | Rating | In one line |
| --- | --- | --- |
| Claude, of its own revision | 8.5 | (A11) |
| Structure | 7 | The spine is sound and light-first is right. The chapter's answer sits in one overloaded section and a box, and the headline requirement is met only for light, where nobody doubted it. |
| Physics | 7 | The skeleton is the standard one. The step from section 5 to section 6 claims more than it proves, and the electron's ladder is drawn like light's. |
| Reader | 6 | Follows sections 1 to 4 and 7. Lost in sections 5 and 6. |

All three put the weakness in sections 5 and 6, which are the two Claude added or strengthened in A11 and rated most highly.

### What two or three raters found

| ID | Where | Finding | Raised by |
| --- | --- | --- | --- |
| B1 | 5 to 6 | "By section 5 the negative-energy patterns add a particle: a second kind" does not follow. Light's field is a real number, so its other-way part is the mirror image of the usual part and adds the same lump. Dirac's field is complex, so its other-way patterns are independent and need their own count. The outline dropped the difference between a real and a complex field, and the argument needs it. | Physics, structure, reader |
| B2 | 6 | "Give each its ladder" is false for the electron. A pattern holds none or one. With ladders like light's, each added positron would lower the energy and the fall would come back. The two-rung rule is the point, and chapter 5 section 9 already taught the exclusion principle, so section 6 can state it and owe only the reason. | Physics, structure |
| B3 | 5 | The phase rule is asserted. "The phase of what? Why does the usual way pair with removing?" Chapter 3's main text has the hook: the classical spring as a spinning arrow of fixed length, which became the step-down operator. The arrow can be the thread through sections 2, 3 and 5. | Structure, reader, physics |
| B4 | 2 | "The amount of one pattern obeys the equation of chapter 1's spring" is wrong for a travelling pattern, whose amount is constant. It matches chapter 3's turning arrow. The reader asks the same from the other side: "what swings?" | Physics, reader |
| B5 | 4, 7 | Light never had a fall, so "meets the first requirement for light" is empty. Present the vacuum as what a lowest state looks like. | Physics, structure, reader |
| B6 | 6 | Section 6 makes three or four moves at once. Split it: the assumption and the electrons; then the patterns that turn the other way. | Structure, reader |
| B7 | 4 | Section 4 carries seven things. Split off "the whole field: a list of counts, and the vacuum". | Structure |
| B8 | 4 | The momentum of a lump holds for light, where a wave of energy E carries momentum E/c. It does not hold for a real string. Make the claim for light only, and put the classical fact in section 2. | Physics, structure |
| B9 | 1, 7 | What is owed is learned only in section 7. Say in section 1 that this chapter delivers the counting and the new reading of the negative-energy patterns, and that two things are owed. State the requirements once. | Structure, reader |

### Raised by one rater

| ID | Where | Finding | Raised by |
| --- | --- | --- | --- |
| B10 | 5, 6 | "Where did the chance go?" If the field is not an amplitude, what gives the odds now. The outline never plans an answer. | Reader |
| B11 | 3 | Chapter 3 said a single rung does not move. So what does a pattern with exactly two lumps look like, and where is the wave. | Reader |
| B12 | 7 | Chapter 5 dropped the sea because it "depends on the exclusion principle, which not every particle obeys", and this chapter brings exclusion back. One sentence resolves it: antiparticles don't need exclusion; only spin-half fields need it for a positive energy. | Physics |
| B13 | 4 | A lump in one pattern is spread over the whole loop. A particle found somewhere is one lump shared among many patterns. | Physics, reader |
| B14 | 7 | The handover skips Action and Lagrangians: nothing in section 7 creates a need for the next chapter. | Structure |
| B15 | 4 | Claude told Hanh that chapter 2a gives a packet of light's energy and momentum only in a box. They are in the main text of chapter 2b section 8 and chapter 4 section 5. | Reader |
| B16 | small | Light's two polarizations; the loop's uniform shift is not a spring; the summed lowest-rung energy is infinite; one photon alone can't make a pair (keep chapter 5's nucleus); "this is what the wave function becomes a field means" sits in a section about light. | Physics |

### What all three say to protect

Light before the electron, and classical before quantum, each flagged. One pattern and one frequency before all patterns. Section 3's "lumps, not yet particles", with the molecule's bond as the lump that goes nowhere (the reader's strongest step, and it came from Hanh's question). The electron's field stated as an assumption. Section 7's account of what is shown and what is owed. The cuts.

## C. The outline, revised for the reader (2026-11-28)

Hanh, on the ratings of B: "i am ok with more sections, the rating i value the. most is the reader". The outline below replaces the section table of A. It has nine sections. Each row names the question the reader will be asking at that point, taken from the reader's report where it had one, and what the section plans in answer.

### The chapter's question

How can a theory count particles that come and go, and what does that make of the negative energies?

### The line of the chapter

A pair of particles can appear out of light, and chapters 5 and 6 couldn't say how. A field, taken apart into wave patterns, can hold a count that changes: each pattern has chapter 3's ladder, and for light a rung is a photon. In a field, a wave whose phase turns the other way is no longer a state. It is the part that adds a particle. Treat the electron's wave as a field, with at most one electron per pattern, and its negative-energy patterns become the adding of positrons.

### The thread

Chapter 3's spinning arrow runs through the chapter. In section 2 a travelling pattern's amount is that arrow. In section 3 the arrow becomes the step-down operator. In section 6 the field's value at a point is the arrow plus its mirror image, which turn opposite ways. In section 8 the electron's arrow is not its own mirror image, which is why it has a second kind of particle.

### Sections

| # | Section | The reader is asking | What the section plans | Figure |
| --- | --- | --- | --- | --- |
| | Opening | What is this chapter for? | The question. A table of "wave function" against "field": what it is a function of, what it gives, how the number of particles enters. | |
| 1 | The puzzle left open: a pair out of light | What exactly was left unresolved? | A packet of light passes a nucleus, and an electron and a positron come out: the count went from none to two. Two loose ends: chapter 5 said a wave function has no place for "two more", and chapter 6 left two negative-energy wave functions unexplained. The three things a way out has to do, stated once, each with its reason: stop the fall, account for positrons and pairs, and keep the equation, because it gave the spin and the magnet. Then what this chapter delivers (a way to count, and a new reading of the negative-energy waves) and what it leaves owed (why the positron's energy comes out positive, and how light causes the pair). | The pair, before and after, with the counts. |
| 2 | A classical field, taken apart into patterns | What is a field, and what is waving? | Ordinary physics, said at the start. A field is something with a value at every point: the height of a string at each place, or the electric field at each point of space, which is what waves in light. Why patterns and not points: each point pulls on its neighbours, but the wave patterns go their own way. The string is a long loop, so that patterns travel round it and can be counted; the loop is a way of counting, not a claim about space. What swings in a travelling pattern: at any one place the value goes up and down at the pattern's frequency, and the pattern's amount is chapter 3's spinning arrow, with a fixed length for how big the wave is, turning steadily. One classical fact for later: a light wave that carries the energy E also carries the momentum E/c. | The loop of string with one travelling pattern, the up-and-down at one place, and the arrow turning beside it. |
| 3 | The quantum step: one pattern gets its ladder | Is the field quantum yet? What is being counted? | This is where the field is quantized, said at the start. One pattern, one frequency, stated first, with ħω and hf shown to be the same step. Chapter 3 turned the arrow into the operator that steps down the ladder, and its rungs are evenly spaced for this one frequency. So the rung number counts identical lumps of energy and can change by one. Then the same for every pattern, each with its own step. Not yet particles: a lump in a molecule's bond has an energy and no momentum and goes nowhere. And the question chapter 3 raised: a single rung doesn't swing, so a pattern with exactly two lumps is not a wave you could watch; an ordinary wave is a mix of many rungs, as chapter 3's swinging spring was. | One ladder, its step marked, the rung number read as a number of lumps. |
| 4 | When a lump is a particle | Why call a lump of energy a particle? | One pattern of light, of wavelength λ and frequency f. A lump has the energy hf. By section 2's classical fact it has the momentum hf/c, which is h/λ. Those are the energy and momentum of the packet of light from chapters 2b and 4, which the section recognises and says so. A thing with a particle's energy and momentum that comes in whole numbers is what we call a particle: the photon. All lumps in one pattern are identical, which is why all photons of one kind are alike. An honest limit: a lump in one pattern is spread round the whole loop; a photon found in one place is one lump shared among many patterns, as chapter 2b built a bump out of many wavelengths. | The pattern with its ladder, and the lump labelled with its energy and momentum. |
| 5 | The whole field: a list of counts | Where did the chance go? What is the state now? | The state of the field is a list: how many lumps in each pattern. Chances have not gone: chapter 2a's amplitudes now belong to lists, one amplitude for each possible list, in place of one for each position. The list of all zeros is the state with no particles, the vacuum, and it shows what a lowest state looks like: nothing is below it. Back to the pair for the first time: the light's count going from one to none is one step down on one ladder, so a third of the puzzle can already be written. | A row of ladders with different steps, a few rungs filled, and the list beside it. |
| 6 | The field at a point adds and removes | What is a phase turning the other way, and why would it add a particle? | Opens on chapter 5's negative-energy wave, said in the main text: it is a wave whose phase turns the other way in time. Then one pattern of light. Its value at a point is an ordinary number, and an ordinary number needs the arrow and its mirror image together, one turning each way. Chapter 3 made the arrow the step down and its mirror image the step up. So the value of the field at a point becomes two parts: the part turning the usual way removes a lump, and the part turning the other way adds one. For light the two parts concern the same lumps, because the mirror image is forced. What carries over: in a field, a wave turning the other way is not a state at all. States are lists of counts. | One pattern: the arrow and its mirror, each labelled with what it does to the count. |
| 7 | The electron's wave, treated as a field | A wave function was a chance. How can it be a field? | Two assumptions, each stated as one. First: treat Dirac's ψ as a field. The reason: light is a wave that turned out to come in particles, and the electron is a particle that turned out to come with a wave. Each solution of chapter 6 already turns steadily like an arrow, so each is a pattern with a ladder. One difference from light is said outright: there is no electron wave you could watch. Second: each pattern holds none or one, the exclusion principle of chapter 5's section 9, so its ladder has two rungs; the reason is owed. The positive-energy patterns then give lumps with an electron's energy and momentum. Where the chance went: for the lists with one electron, the amplitudes are chapter 6's wave function again. | A pattern of ψ with its two-rung ladder, beside light's ladder with no top. |
| 8 | The patterns that turn the other way: positrons | Why a different particle here, when light's other part added the same one? | Light's value is an ordinary number, so its other-way part was only a mirror image. The electron's ψ is not its own mirror image, because it carries charge. Each time ψ acts it lowers the charge by one electron's worth. Its usual part does that by removing an electron. Its other-way part has to do the same to the charge, so it adds a particle of the opposite charge. That particle has the electron's mass, and its momentum and spin are reversed: the figure, in the main text, and the match with chapter 5's hole, which the reader already has. The two-step algebra is the box. Then what the two rungs are for: with a ladder like light's, each added positron would lower the energy and the fall would come back as endless positrons; with two rungs the energy comes out positive, and that step is owed. One sentence on chapter 5's objection to the sea: antiparticles don't need the exclusion principle, and only fields like the electron's need it for a positive energy. | The existing figure of what is reversed; two two-rung ladders per pattern, electron and positron. |
| 9 | The pair, and what is still owed | So is the puzzle solved? | Section 1's event in the new terms: one step down on light's ladder, one step up on an electron's and one on a positron's, with the nucleus nearby. In this chapter's fields nothing changes a count by itself; what makes the steps happen is owed. The three requirements, one by one. Keep the equation: met, the patterns are its own solutions. Positrons and pairs: the positron is there and a pair can be written down; its cause is owed to the chapter on quantum electrodynamics. Stop the fall: the negative-energy patterns are no longer places an electron can be; that the energy has a floor is owed to Field Quantization. Both debts need the energy of a field and a way to join two fields, which is what the next chapter, on the action, supplies. | The three ladders, before and after. |
| | Where this comes back | | Action and Lagrangians: the energy of a field and how fields are joined. Field Quantization: where section 3's step comes from, why no pattern holds two electrons, and the positive energy. QED: how light makes a pair. | |

Target length: about 3,800 words of main text, a little more than chapter 5, for nine sections.

### What leaves the page, updated

As in A, with two changes. The difference between a real and a complex field stays, in plain words (section 8's "its own mirror image"). The current page's box relating the phase to the change in energy stays, as section 6's box. Light's two polarizations, the loop's uniform shift and the infinite sum of lowest-rung energies are each one clause or a line in a box.

### What changed from A, and why

| ID | Change | Answers |
| --- | --- | --- |
| C1 | Nine sections. Old section 4 is split into "When a lump is a particle" and "The whole field: a list of counts". Old section 6 is split into "The electron's wave, treated as a field" and "The patterns that turn the other way: positrons". | B6, B7 |
| C2 | Chapter 3's spinning arrow is the thread through sections 2, 3, 6 and 8. Section 2 no longer says a travelling pattern obeys the spring's equation. | B3, B4 |
| C3 | Section 8 says why the electron has a second particle and light does not: light's value is an ordinary number, and the electron's field carries charge. | B1 |
| C4 | The electron's ladder has two rungs, stated as an assumption taken from chapter 5, with what goes wrong otherwise. | B2 |
| C5 | The vacuum is "what a lowest state looks like", not a requirement met. | B5 |
| C6 | The momentum of a lump is claimed for light only, from the classical fact that a wave of energy E carries momentum E/c, placed in section 2. | B8 |
| C7 | Section 1 says what the chapter delivers and what it leaves owed. The requirements are stated once. | B9 |
| C8 | Planned answers to the reader's two unplanned questions: "where did the chance go" (sections 5 and 7) and "what does a pattern with exactly two lumps look like" (section 3). | B10, B11 |
| C9 | A column for the question the reader is asking at each section. | Hanh: the reader's rating matters most. |
| C10 | The smaller points: chapter 5's objection to exclusion (section 8), a lump spread round the loop (section 4), the handover to the action (section 9), the nucleus (sections 1 and 9). | B12 to B16 |

## D. Four independent ratings of outline C (2026-11-28)

Four fresh agents rated the outline of iteration C from a clean copy, with no history and no earlier ratings. Two were readers, because the reader's rating is the one Hanh weighs most.

| Rater | Rating of A | Rating of C |
| --- | --- | --- |
| Reader, attentive (read chapters 1 to 6 with care) | 6 | 6.5 |
| Reader, hurried (kept the main results, never opens a box) | | 6.5 |
| Physics | 7 | 7.5 |
| Structure | 7 | 7 |

All four place the weakness in the same sections as in B: the field's value at a point (C's section 6) and the positron (C's section 8). Sections 1 to 5 hold, and both readers name the step from a lump to a photon as the strongest part. **The charge argument for the positron has now failed twice**, as B1 and again here as D1, so iteration E replaces the argument and does not reword it.

### Found by three or four raters

| ID | Section of C | Finding | Raters |
| --- | --- | --- | --- |
| D1 | 8 | "ψ carries charge" and "each time ψ acts it lowers the charge" rest on nothing the reader has, and "lowers" has the wrong sign for the electric charge: removing an electron raises it. Both readers are LOST here. The reason both parts change the charge alike is never given. | all four |
| D2 | 6 | The value of a field is a number, and the outline never says when it becomes something that adds and removes, or what it acts on. | both readers, physics |
| D3 | 2 | Nobody tells the reader that one wave pattern behaves like a spring, so chapter 3's arrow arrives unannounced, and section 3's step is an unlabelled assumption. | both readers, structure, physics |
| D4 | 8 | "With two rungs the energy comes out positive" is bare, and "each added positron would lower the energy" contradicts section 6's own box, which says the other-way part raises the energy. | both readers, physics, structure |
| D5 | 8 | The section carries four or five ideas. Split it at "what the two rungs are for". | attentive reader, structure |

### Found by two raters

| ID | Section of C | Finding | Raters |
| --- | --- | --- | --- |
| D6 | 6 | "An ordinary number needs the arrow and its mirror image together": the reader needs to see two arrows turning opposite ways whose sum stays on a line. That position is the arrow's across-part is only in chapter 3's boxes. | both readers |
| D7 | 6 | Chapter 5's main text never says a negative energy is a phase turning backwards. Plant it before section 6 uses it. | both readers |
| D8 | 8 | The outline says the reader already has the hole's reversed momentum and spin. Chapter 5's hole has only the opposite charge and a positive energy. | both readers |
| D9 | 7 | "Each solution of chapter 6 turns like an arrow, so each is a pattern with a ladder" mixes the pattern with its amount, and gives ladders to the negative-energy solutions, which section 8 then takes back. | physics, structure, hurried reader |
| D10 | 4, 5 | "One lump shared among many patterns" needs section 5's amplitudes for lists. Move it there. | hurried reader, structure, physics |
| D11 | 7 | "There is no electron wave you could watch" follows from the two rungs and comes before them; the reader remembers the stripes of the two-slit experiment. | attentive reader, physics |
| D12 | 8 | The sentence on chapter 5's objection to the sea is too compressed. | both readers |
| D13 | "What leaves" | The table puts the positron's two-step box in section 7; the section table puts it in section 8. | hurried reader, physics, structure |

### Found by one rater

| ID | Section of C | Finding | Rater |
| --- | --- | --- | --- |
| D14 | 2, 6 | "Turning the other way" in time reads as "travelling the other way round the loop". Separate the two with a figure. | attentive reader |
| D15 | 6 | "A wave turning the other way is not a state at all" is as true of the waves turning the usual way. Say that no wave is a state now. | physics |
| D16 | 6 | Light had no negative-energy waves in chapter 5, so the reader doesn't see why light's pattern says anything about Dirac's. Restate the result for any field before going back to chapter 5. | attentive reader |
| D17 | 1 | "Couldn't say how" promises a cause that section 9 defers. State the puzzle as "the theory has nowhere to write the after". | structure |
| D18 | 2 to 5 | About 1,700 words pass without the pair. Add a roadmap at the end of section 1 and a first return where the photon is named. | structure |
| D19 | 2 | A travelling pattern's arrow is not one spring's position and momentum. Claim the behaviour only. The momentum E/c is for light, and the patterns go their own way only for an ideal string. | physics |
| D20 | 7 | Open on the requirement to keep the equation. Say the two-rung ladder is not chapter 3's. Say outright that the step is a leap by analogy, with light and the electron side by side. | structure, hurried reader |
| D21 | 9 | With five debts, the reader asks what is settled. | attentive reader |
| D22 | 1, 9 | "With the nucleus nearby" is never explained. | hurried reader |
| D23 | handover | `qft-action.md` doesn't yet build the field types or the pictures, so "Action and Lagrangians builds these" isn't true yet. Chapter 3's "Where this comes back" credits Field Quantization with "one quantum is one particle" and needs repointing. | structure |

### What the raters say to protect

Light before the electron. The molecule's bond as a lump that is not a particle. The vacuum as "nothing below it". The account of the three requirements one by one. The assumptions named as assumptions. The cuts.

## E. The outline, rebuilt around the two weak steps (2026-11-28)

This outline replaces C's. It has eleven sections. The first six are C's first five with one split. The last five rebuild C's sections 6 to 9.

### The chapter's question

How can a theory count particles that come and go, and what does that make of the negative energies?

### The line of the chapter

A pair of particles can appear out of light, and chapters 5 and 6 had nowhere to write the "after". A field, taken apart into wave patterns, can hold a count that changes: each pattern behaves like chapter 3's spring, so it has a ladder, and for light a rung is a photon. Once a pattern has a ladder, the field's value is no longer a number. It is made of the two steps, the one that removes a lump and the one that adds one, and they turn opposite ways in time. Treat the electron's wave as a field in the same way, and the half of it that turns backwards, which was the negative energies, is the part that adds a positron.

### The thread

Chapter 3's spinning arrow runs through the chapter. Section 3 shows that a pattern behaves like the spring and so has the arrow. Section 4 turns the arrow into the step down. Section 7 writes the field's value as the arrow plus its mirror image. Section 9 shows that the electron's field is one arrow plus the mirror image of a different arrow, and the different arrow belongs to the positron.

### Sections

| # | Section | The reader is asking | What the section plans | Figure |
| --- | --- | --- | --- | --- |
| | Opening | What is this chapter for? | The question. A table of "wave function" against "field": what it is a function of, what it gives, how the number of particles enters. | |
| 1 | The puzzle left open: a pair out of light | What exactly was left unresolved? | A packet of light passes a nucleus, and an electron and a positron come out: the count went from none to two. The nucleus is there because light alone can't balance both energy and momentum; it takes up the difference and is otherwise unchanged. Two loose ends: a wave function has nowhere to write "two more", and chapter 6 left two negative-energy wave functions unexplained. A reminder with two clock faces: the energy sets how fast the phase turns, so a negative energy is a phase turning backwards. The three things a way out has to do, each with its reason. What the chapter delivers (a place to write the after, and a new reading of the backwards-turning waves) and what it leaves owed (what causes the pair, and why the energy has a floor). A two-line roadmap: the pair contains light, and light is the field we know best, so the chapter learns to count on light and then carries the method to the electron. | The pair, before and after, with the counts. |
| 2 | What a field is | What is a field, and what is waving? | Ordinary physics, said at the start. A field is something with a value at every point: the height of a string at each place, or the electric field at each point, which is what waves in light. The string is a long loop, so that its wave patterns can be listed; the loop is a way of counting, not a claim about space. Any shape of the string is a sum of patterns, each with its own wavelength and frequency, and on an ideal string each pattern carries on as if the others weren't there. Light gets the same treatment. | The loop with two patterns and their sum. |
| 3 | One pattern is a spring | Why would chapter 3 apply to a wave? | Follow one pattern in time. The string is pulled back towards flat, overshoots and comes back, and its energy passes between stretch and motion as the spring's did between its two bars. So the pattern behaves like chapter 3's spring and has its arrow: the length says how big the wave is, and the arrow turns steadily at the pattern's frequency. The up-and-down at one place is the arrow's shadow on a line. Two directions that must not be confused, shown side by side: which way the pattern travels round the loop, and which way its arrow turns in time. One fact about light for later: light travelling one way with energy E carries the momentum E/c. | One pattern, the up-and-down at one place, and the arrow with its shadow. A small second panel: direction round the loop against direction of turning. |
| 4 | The quantum step: one pattern gets its ladder | Is the field quantum yet? What is being counted? | This is where the field is quantized. It is an assumption and is called one: what chapter 3 did to the spring, do to the pattern. Where it comes from is owed to Field Quantization. One pattern, one frequency, with ħω and hf shown to be the same step. The arrow becomes the operator that steps down the ladder, and the rungs are evenly spaced for this one frequency. So the rung number counts identical lumps of energy and can change by one. Then the same for every pattern, each with its own step. Not yet particles: a lump in a molecule's bond has an energy and no momentum and goes nowhere. A single rung doesn't swing, so a pattern with exactly two lumps is not a wave you could watch; an ordinary wave is a mix of many rungs, as chapter 3's swinging spring was. | One ladder, its step marked, the rung number read as a number of lumps. |
| 5 | When a lump is a particle | Why call a lump of energy a particle? | One pattern of light, of wavelength λ and frequency f. A lump has the energy hf and, by section 3's fact, the momentum hf/c, which is h/λ. Those are the energy and momentum of the packet of light from chapters 2b and 4. A thing with a particle's energy and momentum that comes in whole numbers is what we call a particle: the photon. All lumps in one pattern are identical, which is why all photons of one kind are alike. First return to the pair: the packet of light in section 1 is one lump. | The pattern with its ladder, and the lump labelled with its energy and momentum. |
| 6 | The whole field: a list of counts | Where did the chance go? What is the state now? | The state of the field is a list: how many lumps in each pattern. Chance has not gone: an amplitude now belongs to each possible list, in place of each position. Two lists are shown with their amplitudes. A photon found in one place is a mix of lists that each hold a single lump, in different patterns, as chapter 2b built a bump out of many wavelengths. The list of all zeros is the state with no particles, the vacuum, and nothing is below it. Second return to the pair: the light's count going from one to none is one step down on one ladder. | A row of ladders with different steps, a few rungs filled, and the list beside it. |
| 7 | The field's value becomes two steps | How can a value, which is a number, add or remove anything? | Starts from chapter 3's spring. Its position is the shadow of the arrow, and a shadow on a line is half the arrow plus half its mirror image: the picture shows the two turning opposite ways while their sum stays on the line. When the spring went quantum, the arrow became the step down and the mirror image the step up, so the position became their sum and stopped being a number. The value of the field at a point is that position, for each pattern. So the value is now a tool with two parts: a part turning the usual way that removes a lump, and a part turning backwards that adds one. It is shown at work on one list from section 6. It doesn't act by itself; it is what the theory uses to write a change of count. The box relates the turning to the energy: the usual-way part lowers the energy by one step, and the backwards part raises it. Stated for any field: its formula holds both turnings, no wave is a state any more, and states are lists of counts. For light, the two parts concern the same lumps, because the second arrow is the mirror image of the first. | Two arrows turning opposite ways and their sum on a line; under each, what it does to the count. |
| 8 | The electron's wave, treated as a field | A wave function was a chance. How can it be a field? | Opens on the third requirement: keep Dirac's equation, and change what ψ is. First assumption, called a leap by analogy: light is a wave that turned out to come in lumps, and the electron is a particle that turned out to come with a wave, so treat ψ as a field. A side-by-side table of light's pattern and the electron's: what the pattern is, what its amount is, what a rung counts. ψ is a sum of chapter 6's solutions, each times an amount, and the amounts become the operators. This section gives ladders to the positive-energy solutions only. Second assumption: each pattern holds none or one, chapter 5's exclusion principle, so this ladder has two rungs and is not chapter 3's; the reason is owed. Because a watchable wave needs many rungs, there is no electron wave to watch, and the stripes of the two-slit experiment were the amplitude of one electron. Where the chance went: for lists with one electron, the amplitudes are the positive-energy wave function of chapter 6. The section ends on the question it leaves: half of ψ turns backwards. | A pattern of ψ with its two-rung ladder, beside light's ladder with no top. |
| 9 | The half that turns backwards: positrons | What is the backwards half, if it isn't a negative energy? | By section 7, a backwards-turning part adds a lump, and its amount is the mirror image of some arrow. For light that arrow was the pattern's own. For the electron it can't be, and the section shows why with the existing page's result: take the mirror image of a negative-energy solution and it obeys Dirac's equation with a positive energy and the opposite charge (the two-step algebra is the box). So the arrow belongs to a different particle, with the electron's mass and the opposite charge: the positron. The figure shows the electron's field as one arrow plus the mirror image of a different arrow. Momentum and spin come out reversed, which is new here and is shown with a numeric example, then matched to chapter 5's hole: take an electron of momentum p out of the sea, and the sea is short by p. The four-row table answers chapter 6's closing table: what each of ψ₁ to ψ₄ now describes. Last, as a check: ψ either removes an electron or adds a positron, and a small table of the charge before and after shows the total rises by the same amount both ways. | The arrow and the mirror image of a different arrow; the existing figure of what is reversed. |
| 10 | What keeps the energy positive | Hasn't the fall come back? | Section 7's box says the backwards part raises the energy. On a ladder with no top, that part would have to be the step down, so every lump on it would count as negative energy and nothing would stop the fall. With two rungs there is a way out, and it is chapter 5's arithmetic of the hole: taking away a negative energy adds energy, so "empty" can be renamed "one positron present", and the same step is then a step up that adds a positron of positive energy. A ladder with no top has no top rung to rename. That is what the second assumption was for. The full argument, with the energy written out, is owed to Field Quantization. One plain sentence on chapter 5's sea: nothing here needed a sea that is full, only the rule of none or one. | Two two-rung ladders for one pattern, with "empty" and "full" renamed on the second. |
| 11 | The pair, and the account | So is the puzzle solved? | Section 1's event in the new terms: one step down on light's ladder, one step up on an electron's and one on a positron's, with the nucleus taking up momentum. What is settled, said first: there is a place to write the after; the negative-energy waves are no longer places an electron can be; the positron has its charge, mass, momentum and spin; and Dirac's equation is kept. What is owed, in two items: in this chapter's fields nothing changes a count by itself, so what makes the three steps happen together is owed to the chapter on quantum electrodynamics; and section 10's full argument is owed to Field Quantization. Both need the energy of a field and a way to join two fields, which is the next chapter's subject. | The three ladders, before and after. |
| | Where this comes back | | Action and Lagrangians: the energy of a field and how fields are joined. Field Quantization: where section 4's step comes from, why no pattern holds two electrons, and the positive energy. QED: how light makes a pair. | |

Target length: about 4,300 words of main text for eleven sections, which is close to chapter 6.

### What leaves the page, corrected

As in A, with these changes. The positron's two-step derivation is section 9's box. The four-row table of the existing positron section stays, in section 9. The difference between a real and a complex field stays in plain words, as "an arrow plus its own mirror image" against "an arrow plus the mirror image of a different arrow". The box relating the turning to the change in energy stays, as section 7's box, and says that the operator carries the turning. Light's two polarizations, the loop's uniform shift and the sum of lowest-rung energies are one line each in a box, or go.

Debts that pass to later chapters and need recording when the page is written (D23): the field types and their spin, the two pictures of time evolution, the free scalar field, and chapter 5's promise that the Klein-Gordon density is a charge. `qft-action.md` doesn't build these yet. Chapter 3's "Where this comes back" needs repointing to this chapter for "one quantum is one particle".

### What changed from C, and why

| ID | Change | Answers |
| --- | --- | --- |
| E1 | The positron no longer comes from "ψ carries charge". It comes from the result the page already has: the mirror image of a negative-energy solution obeys the equation with the opposite charge. The rule about charge follows as a check, with a table and the right sign. | D1 |
| E2 | Section 7 builds the field's value from chapter 3's spring: position is the arrow's shadow, the shadow is arrow plus mirror image, and both became steps. It says the value is a tool and shows it on one list. | D2, D6, D15, D16 |
| E3 | A new section 3 shows that one pattern behaves like a spring before the arrow is used, and separates the two directions. Section 4 calls the quantum step an assumption. | D3, D14, D19 |
| E4 | A new section 10 holds what the two rungs are for, argued from chapter 5's hole arithmetic and consistent with section 7's box. | D4, D5, D12 |
| E5 | Section 8 gives ladders to the positive-energy solutions only, separates the pattern from its amount, opens on the third requirement, and puts "no electron wave to watch" after the two rungs. | D9, D11, D20 |
| E6 | The reversed momentum and spin are presented as new, with a numeric example and the argument from the hole. | D8 |
| E7 | Section 1 says a negative energy is a phase turning backwards, explains the nucleus, states the puzzle as "nowhere to write the after", and ends on a roadmap. Section 5 makes the first return to the pair. | D7, D17, D18, D22 |
| E8 | "One lump shared among many patterns" moves to section 6, after amplitudes for lists. | D10 |
| E9 | Section 11 says what is settled before what is owed, and the debts are two. | D21 |
| E10 | The box's place is corrected, and the debts passed to later chapters are listed. | D13, D23 |

## F. Four independent ratings of outline E (2026-11-28)

Four fresh agents rated the outline of iteration E from a clean copy.

| Rater | A | C | E |
| --- | --- | --- | --- |
| Reader, attentive | 6 | 6.5 | 6.5 |
| Reader, hurried | | 6.5 | 6 |
| Physics | 7 | 7.5 | 7 |
| Structure | 7 | 7 | 7 |

The rebuild did not raise any rating. Sections 1 to 6 hold for every rater in every round. **The reader's rating has stayed between 6 and 6.5 for three rounds, and the trouble has been in the electron half each time.** Claude's reading: this is structural. The chapter carries two things, what a quantum field is and why the negative energies become positrons, and the second needs machinery the reader doesn't have. The decision is Hanh's (F12).

| ID | Section of E | Finding | Raters |
| --- | --- | --- | --- |
| F1 | 9, 10 | The two sections are one argument in the wrong order. Section 9 says the backwards part "adds" a positron, on the strength of light's case only, and section 10 then says that part "would have to be the step down". Both readers are lost or stuck there. Suggested order: the fall returns when the negative-energy patterns get ladders; a ladder with no top fails; two rungs allow the renaming; then what the step adds, the positron. | all four |
| F2 | 10 | "On a ladder with no top, that part would have to be the step down" is false as a general claim: light's ladder has no top and its backwards part steps up. The claim holds for Dirac's field because its backwards half has an amount of its own, which section 8's rule turns into a step down. Chapter 5 already said particles without exclusion have antiparticles too, so the outline owes a sentence on them. | physics, attentive reader, structure |
| F3 | 7 | "A part that turns" is not understood: in chapter 3 a state's phase turned, and the step was a tool. That the backwards part raises the energy sits in a box, yet sections 9 and 10 stand on it. Put the statement in the main text and say whether the turning sits on the tool or on the state. | all four |
| F4 | 9 | The Dirac equation the reader learned has no charge in it. Charge entered in chapter 6's section 5. "Obeys the equation with the opposite charge" needs a reminder. | both readers |
| F5 | 9 | The reason the second arrow can't be the electron's own is charge: ψ would both remove and add the same charge. The conjugate solution says whose arrow it is. So the "check" at the end is the reason and belongs first. | physics |
| F6 | 10 | "Nothing here needed a sea that is full" is misleading. The renaming is the hole picture: the state with no positrons is the state the old names call full. What goes is the belief in an infinity of real electrons. | physics, attentive reader |
| F7 | 3, 5 | Section 3 argues from energy passing between stretch and motion, which describes a standing pattern, while section 5's momentum needs a travelling one. Readers ask when the pattern started travelling. | physics, structure, both readers |
| F8 | 8 | "ψ is a sum of chapter 6's solutions": chapter 6 showed four solutions at rest, so the reader asks where the wavelengths are. Section 8 carries too much. | hurried reader, structure, attentive reader |
| F9 | 6 | "A photon found in one place is a mix of lists" is hazy, and nothing later uses it. Give it a three-pattern example or a box. | both readers, physics |
| F10 | 1 | The section does seven jobs. Shorten the nucleus and the clock faces, or move the requirements to where they are used. | both readers, structure |
| F11 | 7, thread, handover | "No wave is a state any more" clashes with section 4's ordinary wave as a mix of rungs. The thread has no arrow to point at once the electron's ladder has two rungs. The handover promises more than `qft-action.md` contains. The returns to the pair cover only the light. | physics, structure |

| ID | Decision for Hanh | Claude's suggestion |
| --- | --- | --- |
| F12 | Keep both halves in one chapter with sections 9 and 10 reordered as in F1, or split the chapter after section 7 so that the electron's field and the positron get a chapter of their own. | Split. |

## G. First draft of the page (2026-11-28)

Hanh: "update the page to follow the new structure so that we have something concrete to discuss". `docs/qft.md` is rewritten in one pass to outline E, with the corrections from F that all raters agreed on. Nothing has been reviewed yet, and F12 (one chapter or two) is still open.

| ID | What was done | Status |
| --- | --- | --- |
| G1 | Eleven numbered sections, as in outline E. Sections 9 and 10 are in F1's order: "The backwards half: the fall returns, and what stops it", then "What the step adds: the positron". | Done |
| G2 | Corrections from F written in: the rule "backwards raises the energy" is in section 7's main text (F3); the no-top claim is limited to Dirac's field, with the spinless case owed (F2); the renaming is said to keep the sea's arithmetic and drop its picture (F6); the charge check comes with its reason (F5); section 3 argues from one place on a travelling pattern (F7); the located photon is a box (F9). | Done |
| G3 | The old page's sections from "Spacetime, components, and value spaces" on are parked unchanged on `docs/fields-reference.md`, unlisted, and the links from `field-quantization.md`, `qft-action.md`, `qed.md` and `dirac-reference.md` are repointed. The build passes and no link or anchor is broken. This settles A6 the way chapter 6 did; Hanh has not confirmed it. | Done |
| G4 | Length: 7,600 words in all, 6,600 outside the boxes. The outline's target was 4,300. The draft is too long and needs cutting once the structure is agreed. | Open |
| G5 | Figures: two existing ones are used (`oscillator-ladder.png`, `electron-positron-flip.png`). Eight more are marked on the page with "Figure to come" lines and are not drawn. | Open |
| G6 | Still owed outside this page: chapter 3's "Where this comes back" credits Field Quantization with "one quantum is one particle"; `qft-action.md` opens as if this page had introduced field operators and their algebra. | Open |
| G7 | Hanh, on the loop of string: "'Take a loop of length L' is a strange hypothesis", and on letting it grow: "i can't help thinking i am being cheated like a magic trick ... and that's not a box anymore!" Hanh agreed to a ring of glass fibre, then: "ok, say it plainly then". Sections 2 to 6 are rewritten in one pass. Patterns are introduced on a long string, with any wavelength. The numbered patterns come from a real device, a closed ring of fibre. Section 4 says the lumps don't come from the ring. Section 6 ends with "From the ring to open space", which says the step is an argument from physics and not a proof, that nobody makes the ring endless, what gap remains, and that the theory has been built directly in open space (box: wave packets, how many particles and their wave function, and the open problem for fields that act on one another). | Done |
| G8 | The page is now 8,650 words, 7,500 outside the boxes. G4's cutting is more pressing. | Open |
| G9 | Hanh: "add the new section 7 and split there". Section 6 keeps the list, the chance, where the photon is, the vacuum and the light's half of the pair. The new section 7, "From the ring to open space", holds the step to open space with its box. The later sections move up by one, so the page has twelve: 8 the field's value, 9 the electron's field, 10 the backwards half, 11 the positron, 12 the pair and the account. References in the page and anchors in three other pages are renumbered. Iterations A to F use the old numbers. | Done |
| G10 | Hanh: "split into 2 pages after section 7". This settles F12. `docs/qft.md`, "Fields and Quanta", keeps sections 1 to 7 and is about light: about 3,950 words, 3,650 outside the boxes. The new `docs/electron-field.md`, "The Electron's Field", has six sections: 1 What is still open (new: the pair's table, the negative energies, the phase turning backwards, the three requirements, the plan), 2 The field's value becomes two steps, 3 The electron's wave, treated as a field, 4 The backwards half, 5 What the step adds: the positron, 6 The pair, and the account. It is about 5,300 words, 4,500 outside the boxes. The three requirements and the fact about a phase turning backwards moved from chapter 7's section 1 to the new page's section 1. The sidebar, the figure registry and the links from three other pages are updated; the build passes with no broken link. | Done |
| G11 | Chapter 6's page says in two places that the next chapter, Fields and Quanta, takes up what the two negative-energy wave functions describe. That is now the chapter after. Chapter 6 is final and its video says the same, so the page is left alone until Hanh decides. Whether the new page is "chapter 8", and whether it gets its own tracking file, is also Hanh's call. | Open |
| G12 | Hanh on section 2's "Patterns" paragraph: "there are two kinds of patterns here?", then "what's the relation with the vibration at a single point of the string?", and that the paragraph before defines a field by its value at each point with nothing joining the two. Hanh: "yes and add a diagram". Section 2 now runs: a value at every point; the values change and neighbours are tied together, so shapes move; a pattern as every point swinging alike, each a little later; any motion is a sum of patterns, with the flicked bump as the example; the ring. New figure `pattern-on-string.png` (scene `PatternOnString`). Section 3 says the spring is the pattern, not the point. | Done |

## H. Five independent reviews of the chapter 7 page (2026-11-28)

Hanh: "rate this page with the independent reviewers". Five fresh agents read `docs/qft.md` as it stood after G12, with no history. They were barred from `updates/`, the second page and later chapters. Section numbers are the page's own, 1 to 7.

| Reviewer | Rating |
| --- | --- |
| Reader, attentive | 7 |
| Reader, hurried (never opens a box) | 7 |
| Physics | 7.5 |
| Prose and legibility | 7 |
| Structure | 6 |

Both readers followed the thread from start to finish and both name section 5 as the strongest passage. Nothing below is applied yet.

### Found by three or more reviewers

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| H1 | 7 | Too heavy for the main text. It answers doubts the reader didn't have and then says they can't be settled here. Keep what used the ring, the state in open space and the kilometre example; box the rest. | both readers, structure, prose | Done, see I |
| H2 | 7 | The bold summary says the state "gives their wave function". The chapter opened by saying a wave function can't do this job, and the explanation is only in the box. | both readers, prose | Done, see I |
| H3 | 4, 5 | A lump against a wave: section 4 says a pattern on one rung is not a wave that could be watched, and section 5 calls one lump a particle that carries energy from place to place. The paragraph "What a pattern on one rung looks like" also breaks the hand-off to section 5. | both readers, structure | Done, see I |
| H4 | 6 | "Where the photon is": which waves add up and cancel? The reader has amplitudes as single numbers on lists. The attentive reader was lost here. Physics adds that a photon can't be placed more finely than about its wavelength. | both readers, physics | Done, see I |
| H5 | 3 | "Two directions that are easy to mix up" serves the next chapter. Cut it here. | both readers, structure, prose | Done, see I |
| H6 | 2, 4, 6, 7 | The page says four times that only the numbered list needs the ring. Structure: the ring arrives in section 2, four sections before anything uses it, and belongs at the start of section 6. | prose, structure, hurried reader | Done, see I |

### Found by one or two reviewers

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| H7 | end | MUST: the chapter ends on a defence of method. Add a short closing section that says where the pair stands, with section 1's table and the light column marked as written. | structure | Done, see I |
| H8 | 6 | MUST: the count never changes on the page. The opening promises a number that goes up and down, but the adding and removing tools never act on a list; that went to the second page. Section 7 then speaks of "adding and removing parts" as if set up. | structure, both readers, physics | Done, see I |
| H9 | 7 | WRONG: "Any real beam of light covers a far wider range of wavelengths". Lasers are far narrower. The true statement is about duration: light watched for less than one lap covers many neighbouring patterns. | physics | Done, see I |
| H10 | 7, 2 | The ring is glass. Light covers about 200 metres in a millionth of a second, not 300. Colour goes with frequency, not wavelength. The count of wavelengths and the spacing need consistent figures. | physics | Done, see I |
| H11 | 5, 2 | Polarization: two photons of one colour and direction can differ. Say once that it exists and is left aside, and write "photons in the same pattern". | physics | Done, see I |
| H12 | 2 | What the electric field's value is a value of is never said, and light is a wave in the electric and magnetic fields together. | attentive reader, physics | Done, see I |
| H13 | 3 | What the arrow's up part stands for in a pattern; what plays the spring's position for a travelling pattern. | both readers | Done, see I |
| H14 | 1 | Section 1 restates the opening: the scope is given three times. Drop the negative energies from its summary. | structure, prose, hurried reader | Done, see I |
| H15 | 2 to 4 | Motivation: the plan should say that chapter 3's ladder is the only thing so far that counts in whole numbers, so we look for a spring in light. The arrow needs a why-line. | structure | Done, see I |
| H16 | all | Words doing more than one job: "packet" (photon, bump, wave packet), "step" (rung spacing, the quantum step, ring to space, a change of count), "mix" (used in section 4 before section 6). "Lump" is never tied to chapter 3's "quantum" or the title's "Quanta". | prose, both readers | Done, see I |
| H17 | all | Idioms and agentless passives: "two loose ends", "come and go", "leak into", "where the chance went", "word for word", "it has to be said", "are built and used", "is left to". Ease words: "easiest to see", "easy to mix up", "ordinary physics". | prose | Done, see I |
| H18 | 4, 5 | The worked numbers sit in running text. Move them to displayed equations or a small table. | prose | Done, see I |
| H19 | 6 box, table, end | "Only differences of energy are measured" holds with gravity left out. The opening table's "one particle" should be "a fixed number". The line about the old-style reference page should go or be reworded. The pair needs 1.022 MeV while every number here is for green light. | physics, structure, prose | Done, see I |

### What the reviewers say to protect

Sections 3 to 5 as a sequence. "The spring is the pattern, not the point." "The values change, and neighbours are tied together." "A lump isn't a particle yet." "The lumps don't come from the ring." Section 5's discovery that the lump is chapter 2a's packet. Section 6's table of amplitudes on lists. The vacuum tied to chapter 5's missing lowest state. The quantum step labelled as an assumption. The kilometre-ring example.

## I. The page revised for the reviews (2026-11-28)

A potential reader's five questions, passed on by Hanh: is the pattern a wave with a single frequency; does it move in a ring or stand like a guitar string; why switch from psi(x) to a single wave of frequency f; shouldn't there be many waves; what does the amplitude mean. Claude: the page never said that a pattern is not a wave function. Hanh: "yes, you need to be clear that this chapter switched to classical fields". `docs/qft.md` is rewritten in one pass for that and for H1 to H19. It has eight sections and about 5,000 words, 4,700 outside the boxes.

| ID | Change | Answers | Status |
| --- | --- | --- | --- |
| I1 | The opening says the chapter changes subject: it puts the wave function aside, starts from a classical field, and only then makes it quantum. Section 2 is "A classical field and its patterns" and opens by saying it holds no quantum mechanics. It has a paragraph and table "A field is not a wave function". Section 3 says it is still classical; section 4 opens "Up to here everything was classical". | Hanh; the reader's question 3 | Done |
| I2 | Section 2 says what the electric field's value is (the push on a charge), that light is a wave in the electric and magnetic fields together, that a pattern has a single wavelength and frequency, and that a field holds many patterns at once. Section 3 names the wave's "size" and keeps "amplitude" for chances. Section 6 says light in the ring runs round and doesn't stand as on a guitar string. | The reader's questions 1, 2, 4, 5; H12 | Done |
| I3 | The ring of fibre moves to the start of section 6, where the list needs it. The page says once in section 6 ("Two different whole numbers") and once in section 7 what depends on the ring. | H6 | Done |
| I4 | Section 7 keeps in its main text what used the ring, the kilometre example, the sentence that the ring stays finite, "an argument from physics and not a proof", and the state in open space. The supporting argument, what is left open and the theory with no ring are one box. The main text now says how the wave function comes back, so the summary follows from it. | H1, H2 | Done |
| I5 | New section 8, "Where the pair stands": section 1's table with a row for the theory, the light's part, and what is still open. | H7 | Done |
| I6 | Section 6 has "The count can change": the pattern's two tools take (1, 0, 0) to (0, 0, 0) and to (2, 0, 0). | H8 | Done |
| I7 | Section 4's paragraph on a single rung now says what a pattern with one lump has and doesn't have, in a small table, and comes before "A lump isn't a particle yet". Section 5's test for a particle no longer says "from one place to another". | H3 | Done |
| I8 | "Where the photon is" says which waves add: each one-photon list stands for a wave, weighted by the list's amplitude. It says the stretch can't be much shorter than a wavelength. | H4 | Done |
| I9 | Facts corrected: the false sentence about real beams is replaced by the statement about a flash shorter than one lap (box); 200 metres in glass; colour goes with frequency; nearly three million wavelengths in a one-metre ring; polarization named and left aside; "photons in one pattern"; gravity caveat in the vacuum box. | H9, H10, H11, H19 | Done |
| I10 | "Two directions that are easy to mix up" is cut. The second page will need it where it speaks of turning backwards. | H5 | Done |
| I11 | Section 1 states the scope once and its plan says why the chapter looks for a spring. Section 3 opens with why the arrow is wanted and says what its up part records. | H13, H14, H15 | Done |
| I12 | Words: "packet of light" only for chapter 2a's term; a located wave is a "bump"; "step" is gone and the rung spacing is a "gap"; "mix" is defined in section 6 and not used before it; "lump" is tied to chapter 3's "quantum" and the title. Idioms, ease words and agentless passives listed in H17 are replaced. Worked numbers are in a displayed equation and a table. The line about the old-style reference page is gone. | H16, H17, H18, H19 | Done |
| I13 | The second page, `docs/electron-field.md`, is not revised. Its section 2 now overlaps I6, it still speaks of "chapter 7's quantum step", and it needs the note cut in I10. | | Open |
| I14 | Hanh: "if we move 7 to after 3, we have 2 parts - classic and quantum fields?", then "yes". The page now has a classical part and a quantum part. Classical: 2 A classical field and its patterns, 3 One pattern is a spring, 4 Numbering the patterns: a ring of fibre (the ring from old section 6 and the large-ring argument from old section 7, with its box). Quantum: 5 Making one pattern quantum (now also holds "Two different whole numbers"), 6 When a lump is a particle, 7 The whole field: a list of counts (ends with "Outside the ring", the quantum half of old section 7, and a box on the theory with no ring). Section 1 and section 8 frame them. This partly reverses I3, on Hanh's decision: the ring comes before the list that uses it, as a classical topic of its own. The second page's references to chapter 7's sections are updated. | | Done |

## J. Five independent reviews of the two-part page (2026-11-28)

Hanh: "do the independent reviews". Five fresh agents read `docs/qft.md` as it stood after I14 (eight sections, a classical part and a quantum part). Section numbers are the page's own.

| Reviewer | H (before the rewrite) | J (two-part page) |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 7.5 | 8 |
| Structure | 6 | 7 |
| Prose and legibility | 7 | 7 |

Both readers always knew which part they were in and could say how a classical field differs from a wave function. Neither was lost anywhere. The reader rating has not moved. **The readers' stuck points are the same family in H and in J: what a quantum pattern is once it has a set number of lumps, and how the wave function comes back.** This is the second fresh review to say so. Nothing below is applied yet.

### Found by three or more reviewers

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| J1 | 4 | The ring interrupts the run from the spring (section 3) to the quantum step (section 5). The reader carries it through two sections that don't use it. Structure's fix keeps the two parts: swap sections 3 and 4, shrink the ring section to about 250 words, and box the large-ring argument. | both readers, structure, prose | Done, see K |
| J2 | 5 | The table of what a one-lump pattern has and doesn't have. "No definite size of swing" contradicts section 3, where the energy fixes the size; what is missing is the timing (the arrow's direction). Both readers ask what has a wavelength if nothing swings. | both readers, physics, structure (box it), prose | Done, see K |
| J3 | 7 | "Each list stands for a wave ... Add those waves together": a wave of what? Section 5 has just said a one-lump pattern is not a wave. They are amplitudes, not field values. | both readers, structure | Done, see K |
| J4 | 7, 2 | "So the wave function has not gone" after section 2 left it behind. Whose wave function, and how does it relate to the electric field? Physics: a photon has no position wave function in chapter 2b's strict sense; keep the hedge in the summary. | both readers, physics, prose | Done, see K |
| J5 | 8 | "Each pattern in the mix goes down in the same way" reads as every pattern losing a lump. In each list, the one pattern holding the lump goes down, so every list ends as the vacuum. | both readers, physics, prose | Done, see K |

### Found by one or two reviewers

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| J6 | 2 | Chapters 5 and 6 told the reader that psi would be turned into a field. This page says a field is not a wave function and leaves the wave function behind, then section 8 says the next chapter treats psi as a field. Say how these fit: light goes first because its field is familiar and measurable, and the next chapter does to psi what chapter 5 announced. | attentive reader, structure | Done, see K |
| J7 | 7 | MUST: "The count can change" answers the chapter's opening question and is a four-sentence paragraph, fourth of six topics. Split the section: the list, amplitudes, the count changing and the vacuum stay; "Where the photon is" and "Outside the ring" become a short section "Where the wave function went". | structure | Done, see K |
| J8 | 8 | The ending is flat. State the gain first: the theory can now say "one fewer". The table repeats section 1's; use prose. The "still open" list and "Where this comes back" repeat each other. | structure, prose | Done, see K |
| J9 | all | The page narrates its own structure, which chapter 6 never does. "Classical up to a point" is said seven times; what depends on the ring four times; "a wave function fixes the number" four times; "this chapter doesn't say what causes the change" five times. | prose | Done, see K |
| J10 | 3, 4 | What plays the spring's position for a pattern; "the equations ... have the spring's form" is taken on trust; "a single shape" is undefined; the ring section's caveats ("not a proof (box)", "an argument about a line", "an endless ring would not be a ring") answer objections the readers didn't have, and the box doesn't discuss proof. | both readers, prose | Done, see K |
| J11 | 7 | Momentum in the glass ring: section 6's h/lambda is for empty space. Say "what wavelength and energy each has". "Sections 5 and 6 ... hold in open space as they stand" clashes with the box, where no photon is in one exact pattern. | physics | Done, see K |
| J12 | 5, 6 | Cut or box: "Why photons in one pattern are alike" (used only later); the arrow's "up part" and "a place a little further along" (unused). "Bright light is like that, which is why ..." is loose. | structure, physics, prose | Done, see K |
| J13 | all | Terms: after section 6 use "photon", not "lump"; chapter 3 said "step" for what this page calls "gap"; "shadow" is new here, not chapter 3's; "size" and "arrow" each have a second use. Idioms and passives: "in its own right", "as they stand", "a matter of chance", "carries on as if", "some 440,000", "it is pulled back". | prose | Done, see K |
| J14 | 6, 1, 2 | Small: f lambda = c and MeV come from nowhere; the nucleus "is the same" though it recoils; "understood before 1900"; the ideal string needs small swings; the factor in front when a tool acts; "the last five chapters". | readers, physics, prose | Done, see K |

### What the reviewers say to protect

Section 1's plan (only the ladder counts, so look for a spring). The classical and quantum markers at the section openings, though fewer of them. "A pattern" seen two ways. "The spring is the pattern, not the point." "Two different whole numbers." "A lump isn't a particle yet." "Amplitudes belong to lists" with its table. The assumption named as one. "Nothing in this chapter makes a count change."

## K. The page revised for the second round of reviews (2026-11-28)

Hanh: "yes" to one more whole pass aimed at the readers' shared stuck points. `docs/qft.md` is rewritten in one pass. It has nine sections and about 5,450 words, 5,000 outside the boxes. No reviewer has read this version.

| ID | Change | Answers | Status |
| --- | --- | --- | --- |
| K1 | The classical part runs patterns (2), the ring (3), the spring (4), so the spring leads straight into the quantum step (5). The ring section is about 330 words of main text; the large-ring argument, why the numbering doesn't show and what the argument leaves out are its box. The main text keeps Hanh's two points: the ring never has to be endless, and this is a physical argument and not a mathematical proof. | J1, J10 | Done |
| K2 | Section 4 gives the pattern's arrow a length (the wave's size) and a direction (its timing). Section 5's passage on a single rung is rebuilt on that: the size is set because the energy is set, and the timing is completely undecided. The has/doesn't-have table is gone. | J2 | Done |
| K3 | Section 7 keeps the list, the amplitudes on lists and the vacuum, and ends on "The count can change", marked as the answer to the chapter's question, with a table of the tools acting on lists. | J7 | Done |
| K4 | New section 8, "Where the wave function went". It separates the electric field from the amplitudes on lists, says the wave function comes back in the amplitudes, and shows with a table against chapter 2b that amplitudes are being added and not heights of the field. "Outside the ring" is here, hedged: the amplitudes do the job of a wave function. | J3, J4, J11 | Done |
| K5 | Section 2 says how this page fits what chapters 5 and 6 announced: treating psi as a field is the next chapter's move, and this chapter makes the same move first for light. Section 2 opens with why the search for a spring starts with a field. | J6 | Done |
| K6 | Section 9, "The light's part of the pair", states the gain first, then the pair's light (in each list, the one pattern that holds the photon goes to its lowest rung), then what is open. Prose in place of the table. The cause of the event is said once here and once in section 1. | J5, J8 | Done |
| K7 | Signposts cut: the classical and quantum parts are marked in the opening, at the start of section 2 and at the start of section 5. What depends on the ring is said in section 5 and section 8. | J9 | Done |
| K8 | Cut: "Why photons in one pattern are alike", the arrow's "up part" bullet. "Photon" is used from section 6 on. Terms and idioms from J13 replaced; chapter 3's "step" is tied to "gap"; "shadow" is introduced as this chapter's word. Small points of J14 fixed: f lambda = c is derived in a sentence, MeV is given in joules, the nucleus is "pushed a little", "understood before 1900", small swings, the number in front, the tool on the vacuum. | J12, J13, J14 | Done |
| K9 | The page grew by about 400 words, mostly from the new section 8 and two small tables. | | Noted |

## L. Five independent reviews of the nine-section page (2026-11-28)

Five fresh agents read `docs/qft.md` as it stood after K. Section numbers are the page's own.

| Reviewer | H | J | L |
| --- | --- | --- | --- |
| Reader, attentive | 7 | 7 | 7 |
| Reader, hurried | 7 | 7 | 7 |
| Physics | 7.5 | 8 | 8 |
| Structure | 6 | 7 | 7 |
| Prose and legibility | 7 | 7 | 7 |

**The ratings have stopped moving.** Both readers have given 7 three times, on three different versions. Per the rule for late rounds, the next pass should add no content and fix only what is wrong. Nothing below is applied yet.

What the rewrite of K settled: both readers name section 7 (the list, the 0.8 and 0.6 table, the tools table) as the strongest passage and say the chapter's question is answered there; both can say that section 8 adds amplitudes and not heights of the field; neither was lost anywhere; physics found no false statement.

### Recurring, third time

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| L1 | 5, 4 | A pattern on one rung. "A size and no timing" is correct and neither reader can picture it; both ask what the lowest rung is like, and the attentive reader asks whether there is still an arrow once chapter 3 turned it into a tool. Structure: nothing later uses the passage, and it is the only user of section 4's "timing" and "shadow". Keep two sentences in the main text and box the rest; cut section 4's arrow to one paragraph. Physics: the scatter is not zero on the lowest rung. | both readers, structure, physics | Open |
| L2 | 3 | The ring. This is its fourth position and the fourth complaint: the J structure reviewer asked for it before the spring, and the L one asks for it after. Claude's reading: its position is not the problem, and it should stop moving. Its short main-text paragraph on open space raises a worry more than it settles one; the missing sentence is that a larger ring has its allowed wavelengths closer together. The two wavelengths of green light (370 billionths of a metre in glass, 5.4e-7 m in empty space) confuse both readers. | both readers, structure | Open |

### New in this round

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| L3 | 8, 9 | The page never says the electric field has become a tool (an operator). Section 8 says it "was a measurable value", and the attentive reader asks what a field meter reads in a state like (2, 0, 1). Section 9's account of the photon vanishing needs that tool: no single pattern's tool takes a mix of one-photon lists to the vacuum. That material is on the second page ("The field's value becomes two steps"). | physics, attentive reader | Open, Hanh |
| L4 | 2 | "This chapter makes the same move first for light" collides with the table above it, which says a field is not a wave function. Light had no wave function. Structure: delete the paragraph and put one clause in section 1's plan. | attentive reader, structure, physics | Open |
| L5 | 6 | "The pattern also runs through space at the speed of light, so its lump is not held in one place": the pattern fills the ring evenly, so what is travelling? Only section 8's located photon travels. | both readers, physics | Open |
| L6 | 7 | Put the chapter's answer in section 7's heading and order it list, vacuum, count can change. Move "Amplitudes belong to lists" to the head of section 8, its only user, and show a mix of (0,0,0) and (1,0,0) there. | structure | Open |
| L7 | 8 | h/lambda in glass differs from section 6's empty-space value; say section 6's values need no ring. The photon's amplitude over places is good only down to about a wavelength, as a matter of principle. "The number of photons is a separate part of the state" is loose. | physics | Open |
| L8 | 9 | "What has been gained" restates section 7's close. "Second rung" should be "the rung above the lowest". | structure, prose, readers | Open |
| L9 | all | Prose: the opening line is a rhetorical question; about twelve structural signposts against chapter 6's four; framing points repeated (the ring five times, "a wave function fixes the number" five times); five names for one object and four for a located wave; new idioms and passives ("a fair place to work", "stands in for", "fare differently", "what has been gained", "the point here is the move itself"); the pair's numbers in running prose; "Gives: Nothing" may be read as the vacuum. | prose, physics | Open |

## M. Hanh's read after the third round (2026-11-28)

| ID | Note and change | Status |
| --- | --- | --- |
| M1 | Hanh on section 3's paragraph "The ring": "need a diagram here". New figure `ring-patterns.png` (scene `RingPatterns`): six wavelengths fit and the wave closes on itself; six and a half don't, and the second lap is the opposite of the first. It sits under the paragraph and replaces the "Figure to come" note. | Done |
| M2 | Hanh on the paragraph after it ("Green light has a wavelength of about 370 billionths of a metre in glass ... a piece of equipment and not about space"): "why put this here?", then "i don't see the point of eq either". Claude read "eq" as the sentence about equipment. The paragraph is cut. Its number brought in the wavelength in glass, which confused both readers (L2); the new figure does its job. "Neighbouring patterns" is now explained in section 8, where it is used. | Done |
| M3 | Both AI readers found section 3's paragraph "The ring and open space" unsettling; Hanh had asked for it. Hanh: "i trust myself more than the AI readers". The paragraph stays in the main text. It gains one sentence, that a larger ring has its allowed wavelengths closer together, which answers the hurried reader's question. The comparison with chapter 2a's amplitudes is replaced by a plain statement of a crest meeting a trough, since section 2 says sections 2 to 4 have no amplitudes. | Done |
| M4 | Hanh: "section 4 is confusing. does it try to introduce terms like phase, amplitude, etc with common words?" Claude: yes, four at once (arrow, shadow, size, timing), and "timing" duplicates "phase", which chapter 2b already taught. Hanh: "shorten to what we need and add a diagram", and "at this point, i don't know what you need later". Section 4 now opens by saying what the next section needs from it and closes by saying how each thing is used. It keeps the spring-like motion, "the spring is the pattern, not the point", and one arrow whose length is the wave's size. The bullet list, "shadow", "timing", the stand-ins for position and momentum, and the fixed angle at another place are cut. New figure `pattern-is-spring.png` (scene `PatternIsSpring`). Section 5's passage on a single rung is two sentences in the main text and a box, which uses "phase". This also answers L1. | Done |
| M5 | Hanh: "it's a bit strange that you had exp(ixt), complex numbers, phase, etc. before but now it's a somewhat dumbed down vocab". Claude: a regression. Half the plain words were chapter 3's (arrow, ladder, rung, quantum); the rest were coined here (pattern, lump, size, list, gap), and the main text had almost no formulas, against the rule that the maths ramps up from chapter 2b. Hanh: "yes" to rewriting at the level of chapters 5 and 6. The page is rewritten in one pass with the same nine sections and the same figures. Standard terms and formulas are in the main text: a **mode** written as A cos(kx - wt + theta) and in complex form with one number a; "amplitude of the wave" (kept apart from chapter 2a's amplitude) and "phase"; the ring's condition k = 2 pi m / L; the mode's arrow a e^{-iwt} set beside chapter 3's z; the quantum step a to a-hat; E = hf(n + 1/2); **quanta** in place of lumps; kets for the states; p = h-bar k; the field as an operator; psi(x) = sum c_k e^{ikx} for the photon's wave function; and the field's removing part acting on a one-photon state in section 9. | Done |
| M6 | What M5 settles from L: the field as an operator is in section 5 and used in sections 8 and 9 (L3); the "same move" paragraph is gone and section 1's plan says what chapter 5 announced (L4); "its lump travels" is replaced by "spread along the whole wave", with section 8 building a located photon (L5); section 7 is "a count that can change" and superpositions open section 8, with a state whose number of photons is uncertain (L6); section 6's values are said to need no ring, and the wavelength limit is stated as one of the theory (L7); "what has been gained" is cut and section 9 shows the operator that removes the photon (L8, physics item 2); the opening is no longer a rhetorical question and the pair's numbers are in the table (L9). | Done |
| M7 | Figures re-rendered with "mode" and "amplitude of the wave". Section 4 is now "One mode is an oscillator", and the second page's link to it is updated. The second page still says "pattern" and "lump" throughout and needs the same treatment. The page is about 5,570 words, 4,950 outside the boxes. No reviewer has read this version. | Noted |
| M8 | Hanh, after a run of questions on the M5 page (what the state is, what a higher rung means, whether the frequency and the amplitude change, the amplitude for finding "a" photon, why the oscillator route): "via your path, i don't see why the mode can be eq to a quant harm osc. in the previous case, we said it because p, x didn't commute ... but here it's a field E", and then: "this is an important point to make. For me, it was a logical gap that was hiding in plain sight. No AI reader stumbled on it?" Claude: several touched it and none pressed it. The attentive outline reader asked "That worked because x and p don't commute. Is this an assumption?" (a BLINK); the outline physics reviewer said the step assumes the mode's two parts fail to commute; later readers asked what plays the spring's position and momentum; the structure reviewer said the step was "motivated only by analogy". Claude answered each by labelling the step an assumption and pointing to Field Quantization, and then cut the stand-ins for position and momentum in M4. | Noted |
| M9 | The page now makes the point its own section. Section 4 names the mode's pair, the two amounts X and P with a = X + iP, and shows their squares add to the energy; it also says one could start from an oscillator at each point and why the modes are used. New section 5, "The assumption: a mode is a quantum oscillator": what made chapter 3's oscillator quantum (x and p of a particle), the gap (a mode has no particle), the assumption (the same rule for X and P), the evidence (a crystal, where it can be derived; Planck's cavity; packets of light; the two amounts measured directly and squeezed light; consistency), and which fields it covers. Temperature is marked in section 2 as a field with no waves. | Done |
| M10 | Also added from Hanh's questions: section 6 "Quanta" (what a higher rung means, the same frequency, brighter against bluer, amplitude of the wave growing as the square root of n while no chance changes); section 8 an operator-against-state table and where the time dependence sits; section 9 the wave function for each number of photons; section 10 the amplitude for finding a photon among n, growing as the square root of n, and the classical wave as that amplitude. The page has ten sections and about 7,050 words, 6,400 outside the boxes, up from 5,570. It needs cutting, and no reviewer has read it. | Open |
| M11 | Hanh on section 6's "The mode holds n = 3, and there is no first, second and third": "?", and on a reader's earlier remark "I do not know why I am told this now": "me too". The sentence is cut from section 6. The point is made in section 9, where it is used, as the reason the two-photon wave function is unchanged when its positions are swapped. | Done |
| M12 | Hanh: "section 7 argues that anything that has a momentum and a position is a particle?" Claude: the section was a checklist and a label, and the checklist was loose. Hanh: "yes" to a rewrite. Section 7 is now "What a particle is, in a field theory". It says field theory redefines a particle as a quantum of a mode of a field, checks that against four things the earlier chapters asked of a particle (whole numbers; chapter 4's rule linking energy, momentum and one mass; taken whole by a detector; a wave function), uses chapter 4's rule to say why the molecule's quantum is not a particle, and says what the new meaning leaves out. | Done |
| M13 | Hanh on section 7's statement that a particle is a quantum of a mode of a field: "i think this is the main takeaway from the chapter", then "yes" to reframing. The opening now states it in bold as the chapter's one idea. The "where this ends up" table has a first row, "What a particle is". Section 1 says the chapter changes what a particle is, and its plan says the pair is then three ladders each moving one rung. Section 7 is marked as the main result. Section 8 opens on the changing count as its first consequence. Section 10 opens by restating it, and the summaries of sections 8 and 10 and the closing list carry it. No argument is added and the order of sections is unchanged. | Done |
| M14 | Hanh: "it makes things go full circle. 1st quant is about a particle treated as a wave. 2nd quant is defining a wave as a particle." Section 10 gains a closing passage, "Back where we started, from the other side": a two-row table of first and second quantization, the caveat that for light the wave was a classical field and never a wave function, the electron as the case where the circle closes, and the warning that nothing is made quantum twice. | Done |

## N. Six independent reviews of the ten-section page (2026-11-29)

Hanh: "do the multi reviewers". Six fresh agents read `docs/qft.md` as it stood after M14 (ten sections, about 7,700 words). The sixth is new: an argument check that writes out the chapter's chain of claims and labels each as established, derived, assumed and said so, asserted, or resting on an analogy. Section numbers are the page's own.

| Reviewer | L | N |
| --- | --- | --- |
| Reader, attentive | 7 | 6 |
| Reader, hurried | 7 | 6.5 |
| Physics | 8 | 7.5 |
| Structure | 7 | 6 |
| Prose and legibility | 7 | 7 |
| Argument check | | 6 |

Every rating that moved went down. **What the reviews agree on:** the parts that came from Hanh's read are the strongest on the page (section 5's gap, assumption and evidence; section 7's redefinition; "what a higher rung means"; "the oscillator is the mode, not the point"), and both readers can state the main result and why a mode may be treated as a quantum oscillator. The errors and the stuck points are in the passages Claude added quickly to answer follow-up questions. Nothing below is applied yet.

### Errors

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| N1 | 4 | X and P are defined as the parts of the constant a, so they never change, yet the text says each sets how fast the other changes. They belong on the turning arrow a e^{-iwt}. Energy proportional to X squared plus P squared is asserted with no source, and "the same h-bar" is loose without a scale. | physics, argument, both readers | Done, see O |
| N2 | 7 | WRONG: "it has an energy and no momentum, and that is why it is not a particle". Energy with zero momentum fits chapter 4's rule as a particle at rest. What the bond's quantum lacks is a family of modes: one mode, no wave number, so it can't move off. | physics | Done, see O |
| N3 | 5 | WRONG (history): Planck put the steps on the oscillators in the cavity's walls and treated the light classically. Steps for the light's own modes are Einstein 1905 and Debye 1910. Claude also said this to Hanh in conversation. | physics | Done, see O |
| N4 | 10 | "With many photons, the classical wave comes back": a state of exactly n photons has no classical wave by section 6's own box; the passage merges the two meanings of amplitude that section 2 keeps apart; its only support is that two things grow as the square root of n. Lost the attentive reader; weakest passage for both. Hanh had already asked "is this important to state?" and Claude recommended cutting it. | all six | Done, see O |
| N5 | 9 | "Unchanged by the swap because the photons can't be told apart": that fixes only the chances. Electrons can't be told apart and their wave function changes sign, so the next chapter would have to take the reason back. | physics | Done, see O |
| N6 | 6 | "A proportional to the square root of n" is a classical relation used for a state that has no wave; the same section then says the average field is zero, and the answer is only in the box. | argument, physics, both readers | Done, see O |

### Holes in the argument

| ID | Section | Finding | Status |
| --- | --- | --- | --- |
| N7 | 9, 10 | psi(x) = sum c_k e^{ikx} as "the amplitude for a detector to find the photon at x" rests on "do what chapter 2b did". Section 10 then names its result psi by citing section 9, so neither supports the other. Fix: say a detector at x acts through the removing part of the field at x, and define psi(x) as the number that comes out. The stretch "moves round the ring" though psi has no t. | Done, see O |
| N8 | 8 | The assumption was made for one mode. The page never says each mode gets its own pair of operators, that different modes' operators commute, and that energies add. Section 10 depends on it. | Done, see O |
| N9 | 7 | Row 2 is circular: chapter 4 got E = pc from m = 0, and the row concludes m = 0 from E = pc. Cite instead the classical fact that light of energy E pushes with momentum E/c. Row 3 assumes the quantum is the packet. "Chapter 1" never says particles are counted in whole numbers. | Done, see O |
| N10 | 5 | Of the evidence, only the squeezed-light row tests the non-commuting pair directly; the others confirm a consequence, steps of hf. The table should say which is which. | Done, see O |
| N11 | 3, 7 | The ring argument covers a ring of fibre against an open line of fibre. Section 7 then works "in empty space" while the box says light is slower in glass. | Done, see O |
| N12 | 8 | "Both give the same chances" is never shown, and both readers asked why they were told. | Done, see O |

### Length, structure and prose

| ID | Finding | Reviewers | Status |
| --- | --- | --- | --- |
| N13 | The main text carries about 2,000 words of answered side questions; 8% of the page is in boxes against chapter 6's 40%. Structure gives a cutting plan to about 5,000 words of main text and 1,000 in boxes that keeps every fixed point. Section 6 is where the page leaves its line: nine passages between the assumption and the main result, of which section 7 uses four. Do not split the page or merge sections. | structure, both readers | Done, see O |
| N14 | Repetition: the takeaway about ten times; "the field is not a wave function" seven; "the electron is next chapter" seven; the frequency is the same on every rung five times in one section; the page refers to itself in 25 lines against chapter 6's 5. | structure, prose | Done, see O |
| N15 | Symbols: m is the ring's number and then the mass; three ways of labelling modes; "n photons" in section 10 is not a mode's n. Section 1's "a particle is one rung" contradicts section 6; section 9's "partly up and partly down" contradicts chapter 2a; figure file names still say "pattern". | prose | Done, see O |
| N16 | Back-references to material that is only in boxes of earlier chapters: chapter 3's z(t) formula and its factor of the square root of n; "chapter 4 gave the amount E/c". | hurried reader, prose | Done, see O |
| N17 | Section 10's operator equations lost the hurried reader: two sums multiplied with the same index. Write three modes out first. Section 2's complex form of the mode arrives before anything uses it; give the arrow one home, in section 4. | readers, structure | Done, see O |

## O. The page revised for the six reviews (2026-11-29)

Hanh: "yes" to one pass that fixes the errors, closes the holes the argument check found and cuts to the structure reviewer's plan, with three cuts of material Hanh had asked for agreed one by one (the rung table, the sentences on where the change in time sits, "More photons" to a box). On "the classical wave is the amplitude for finding a photon", Hanh asked "is this important to state?" and Claude recommended cutting it. `docs/qft.md` is rewritten in one pass: ten sections, about 6,870 words, of which about 910 are in boxes (it was 7,720 with 620 in boxes). No reviewer has read this version.

| ID | Change | Answers | Status |
| --- | --- | --- | --- |
| O1 | Section 4: X and P are now the parts of the turning arrow, X(t) + iP(t) = a e^{-iwt}, with phi = X(t) cos kx - P(t) sin kx, and the text says how each sets the other's rate of change. The energy proportional to X squared plus P squared is said to be taken on trust. The complex form of the mode has one home, here. | N1, N17 | Done |
| O2 | Section 5: the assumption is stated as X-hat P-hat minus P-hat X-hat = i h-bar in units where the energy is half omega (X squared + P squared). The evidence table says which row tests the rule itself (squeezed light) and which test its consequence. Planck is corrected: the steps were on the walls' matter in 1900, and on the light's modes with Debye in 1910. The detail is in a box. | N3, N10 | Done |
| O3 | Section 6: the amplitude of the wave growing with the quanta is stated for a wave that can be watched, on average. The passage on a single rung is two sentences and a box. The rung table and the one-watt beam are cut. The molecule's quantum is said to lack a wave number, so it has no momentum of its own and can't move off. | N2, N6, N13 | Done |
| O4 | Section 7: the momentum of a quantum comes from the classical push of light (a wave delivering energy E delivers momentum E/c), so the row using chapter 4's rule is no longer circular. The row on detectors rests on the operator that removes one quantum. The column of sources is gone. | N2, N9 | Done |
| O5 | Section 8: the assumption is extended to many modes (each has its own pair of operators, different modes' operators commute, energies add). The field as an operator is here, as a sum over modes. The sentences on where the change in time sits are cut. | N8, N12 | Done |
| O6 | Section 9 is rebuilt. It states an assumption about detectors (a detector at x acts through the part of the field at x that removes photons), writes the three-mode case out term by term, and defines the photon's wave function psi(x, t) as the number that comes out, with the time in it. "More photons" and open space are one box, and the reason for the unchanged swap is light's rule and not that photons can't be told apart. | N5, N7, N17 | Done |
| O7 | Section 10: "With many photons, the classical wave comes back" is cut. The section is the pair's light (pointing to section 9's calculation), first and second quantization, and what is still open. | N4 | Done |
| O8 | The ring's whole number is j, so m is only the mass. Section 1 says a particle is a step, not a rung. Section 9 no longer says a spin is partly up and partly down. The takeaway is stated 7 times, down from about 10; "this chapter" or "this section" appears 6 times, down from 25; there are 13 tables, down from 15. The figure files are renamed `mode-on-string.png`, `ring-modes.png` and `mode-is-oscillator.png`. | N14, N15, N16 | Done |
| O9 | The page is still about 900 words over the structure reviewer's target for the main text. | N13 | Open |

## P. Hanh's read of the revised page (2026-11-30)

| ID | Note and change | Status |
| --- | --- | --- |
| P1 | Hanh on section 8: "this is about different modes with the same w?", "written as |2, 0, 1> how do we know which f?", "what are f1, f2, f3?", "so this is driven by v and L?", "but you said that the ring is not necessary before". Claude: the modes have different frequencies, f = j times the speed over L; the slots of a ket follow the ring's list of modes; those values are artefacts of the device and no result depends on them. A worked example with the ring's numbers was proposed and then dropped, because it would give the ring's values a weight they don't have. Section 3 now gives f = jc/L and says the frequencies are evenly spaced. Section 8 says the modes have different frequencies, that the slots follow the ring's list, and that nothing depends on the values of f1 and f3. Section 9 says what the ket with a 1 in mode k's slot is. | Done |
| P2 | Hanh: "we are talking about a ring L, and a wave of velocity v. But then you talk about light. how does it fit?", then "I want the example that can translate to qed as smoothly as possible, ie something that we don't need to revisit later when we talk about EM". The device changes from a ring of glass fibre to a ring of mirrors in empty space (the path of a ring laser). The light moves at c all the way round, so there is one wavelength for each colour and section 7's E = pc and p = h-bar k hold for the same photons that sections 8 and 9 count. This is the one-direction case of what QED does: travelling modes with k = 2 pi j / L and omega = ck, one pair of operators per mode. Section 3 says the ring has one direction and one polarization and that QED uses three directions and both, with each mode treated the same way. The box's example is 300 metres in a millionth of a second. The figure's subtitle is changed and re-rendered. | Done |
| P3 | For a smooth step to QED: QED's basic field is the potential, from which the electric and magnetic fields come, while this page follows the electric field. Hanh: "yes" to saying so. Section 2 now says the chapter follows the electric field because it can be pictured, that QED works with the potential (chapter 6's field of arrows A), and that a mode of light is a mode of both, with the same wave number and frequency. | Done |
| P4 | Hanh: "does it have to be a ring?" Claude set out four ways to number the modes and recommended dropping the device from the main line. Hanh chose the third: "A box whose opposite faces are imagined joined ... that's fine by me". This is QED's own device, so nothing has to be revisited there. Section 3 is now "Numbering the modes: a box with joined ends": a stretch of empty space of length L whose two ends are imagined joined, said outright to be a way of counting and not a claim about space, with the cube with joined faces named as QED's version. The mirrors and the ring are gone from the page. The plain statements stay in the main text: the box never has to be endless, and this is a physical argument and not a mathematical proof. The figure is reworded (join, setting out, coming back in) and its file is `box-modes.png`. Pointers to collapsible boxes now say "detail below", since "box" has a second meaning. This supersedes P2's ring of mirrors. | Done |

## Q. Six independent reviews of the page with the box (2026-11-30)

Six fresh agents read `docs/qft.md` as it stood after P4 and P3 (ten sections, about 7,060 words, the modes numbered by a stretch of space with joined ends).

| Reviewer | N | Q |
| --- | --- | --- |
| Reader, attentive | 6 | 7 |
| Reader, hurried | 6.5 | 7 |
| Physics | 7.5 | 8 |
| Structure | 6 | 7 |
| Prose and legibility | 7 | 7 |
| Argument check | 6 | 6.5 |

Every rating that moved went up. Both readers follow sections 1 to 7, which carry the argument and the main result, and both stop at the same two places in sections 8 and 9. Physics confirms the page matches QED's conventions and extends "without redoing" once Q1 and Q2 are fixed. Nothing below is applied yet.

### Errors and points that matter for QED

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| Q1 | 4, 5 | X and P are described as two parts of the wave's shape, and section 5 says they can't both be exact. As two features of one snapshot that is false, and later chapters say the field's values at one instant can all be known together. The pair is the amount of cos kx in the field and, up to the factor omega, the amount of cos kx in the field's rate of change. That also answers both readers' "why is an amount of a shape like a momentum?". With both directions present, one snapshot doesn't fix one mode's X and P. | physics, argument, both readers | Open |
| Q2 | 8 | The field operator arrives as "arrows times waves", a form no earlier section wrote (section 4 has X cos kx - P sin kx). The daggered term, the time inside the operator and the sum over k are unexplained, and every mode is given the same weight when each really carries a factor that depends on its frequency. The attentive reader was lost in the formula; weakest passage for both. | both readers, physics, argument, prose | Open |
| Q3 | 4 | Sign error: "each one's rate of change is omega times the other". dX/dt = omega P and dP/dt = minus omega X. | physics, argument | Open |
| Q4 | 9 | The number left in front of the vacuum is read as the amplitude for a detector to find the photon. Chapter 2b said applying an operator is a calculation on paper and not a measurement. This is a new rule and the page doesn't state it as one. "For light of nearly one colour" has no reason given. The photon's psi plays the part of a wave function; it is not one in chapter 2b's full sense, and a factor is missing for its chances to add to one. | both readers, physics, argument, prose | Open |

### Holes in the argument

| ID | Section | Finding | Status |
| --- | --- | --- | --- |
| Q5 | all | The conclusion rests on about ten assumptions. Five are labelled (the box, the energy, the commutator, Maxwell's momentum, the detector) and five are not (any motion is a sum of modes; the modes are independent; energies add; the rest of the quantum rules apply to a mode; different modes commute). That is not too many, but half are unlabelled and they are scattered. One short list of what is assumed would fix it. | Open |
| Q6 | 8 | "Different modes commute" is supported by "the modes don't act on one another", which is a different claim (no cross terms in the energy). State both. | Open |
| Q7 | 4 | The oscillator structure is matched by the motion and not shown: the one-line check that the energy half omega (X squared + P squared) gives the two rates is missing. | Open |
| Q8 | 7 | Row 3 of the check ("a detector absorbs through a-hat") is stated as fact two sections before it is assumed, and row 4 says "yes" where section 9 says the row was left open. | Open |
| Q9 | 6 | "Completely undecided" phase doesn't follow from "can't both be exact". It follows from chapter 3: a single rung is stationary, so nothing about the field changes in time and there are no moving crests. "Brighter light is a taller wave" sits a paragraph from "no wave to watch". "No chance changes" contradicts the detail, where the scatter grows with n. | Open |

### Length, structure and prose

| ID | Finding | Reviewers | Status |
| --- | --- | --- | --- |
| Q10 | 12% of the page is in collapsible details against chapter 6's 39%. Plan: main text from about 6,200 to about 5,150 words. Section 6 does five jobs: move the single-rung paragraph into its detail and the molecule's bond to section 7. Section 7's numbers table to a detail. Section 10 closes the puzzle a second time. Section 3 is in the best available place; motivate it from section 2 (which modes does the sum run over?) and move most of "The box and open space" into its detail, keeping the two plain statements. | structure, both readers | Open |
| Q11 | Three additions made for QED or from Hanh's questions that both readers would skip and structure would cut: the paragraph on the potential (section 2), the polarization sentence and f = jc/L (section 3). Hanh's call. | structure, both readers | Open, Hanh |
| Q12 | Mode labelling: each j gives two modes, so j doesn't pick one out; "the first mode on the list" has no stated order; sections 8 and 9 mix subscripts 1, 2, 3 with sums over k. x has two meanings in section 4. Section 5's choice of units and "the same h-bar" arrive without reasons. Section 5's evidence table repeats its detail. | prose, both readers | Open |
| Q13 | Repetition: "the modes don't act on one another" seven times; the takeaway seven; "we" 23 times against chapter 6's 8; 34 pointers to "section N" against 16. "Treats psi as a field" in section 10 against section 2's table. The marked point's arrow in the oscillator figure points up when that point is moving down. | prose, structure, physics, readers | Open |

### Open items, shown inline on the page

#### Q1 What X and P are

- Status: Done
- Finding: X and P are described as two parts of the wave's shape, and section 5 says they can't both be exact. As two features of one snapshot that is false, and later chapters (and QED) say the field's values at one instant can all be known together. Both readers also ask why "an amount of a shape" is like a momentum.
- Suggestion: Define the pair as the amount of cos kx in the field (X) and, up to the factor omega, the amount of cos kx in the field's rate of change (P). Then P is to X what momentum is to position, since momentum is mass times a rate of change. Say that the field and its rate of change are what can't both be exact.
- Change: Hanh accepted the suggestion on the page. Section 4 now gives the rates dX/dt = omega P and dP/dt = minus omega X, and says X is the amount of cos kx in the field and omega P the amount of cos kx in the field's rate of change, which is how momentum stands to position. It says that finding X and P takes the field and how fast it is changing. Section 5 says the field and how fast it is changing can't both be exact.


#### Q2 The field operator arrives from nowhere

- Status: Done
- Finding: Section 8 writes the field as a sum of "arrows times waves" with complex exponentials and a daggered term. No earlier section wrote the field that way: section 4 has X cos kx - P sin kx. The time inside the operator and the sum over k are unexplained, and every mode gets the same weight when each really carries a factor that depends on its frequency. The attentive reader was lost here; weakest passage for both readers.
- Suggestion: First show, in section 4, that the classical mode is the arrow a times e^{i(kx - wt)} plus its complex conjugate, checked against the cosine. Then in section 8 put the hats on, say in words why the second term has to be there (the field's value is real), and say that each term also carries a factor depending on the mode's frequency, which we leave out.
- Change: Hanh accepted the suggestion on the page, and then agreed that sections 9 and 10 leave the chapter. With section 9 gone nothing here uses the formula, so section 8 keeps two sentences saying the field's value is now an operator made of every mode's operators, and the formula is parked in `updates/07-parked.md` with the accepted bridge noted for the next chapter.


#### Q3 A sign error in section 4

- Status: Done
- Finding: "Each one's rate of change is omega times the other" is wrong for one of the two. From the page's own formulas, X changes at omega times P, and P at minus omega times X. With two plus signs the pair would grow and not turn.
- Suggestion: State the two rates with their signs, and show in one line that they follow from the energy half omega (X squared + P squared), which is what makes X and P a pair in chapter 1's sense (Q7).
- Change: Hanh accepted the suggestion on the page. The two rates are stated with their signs, and section 4 says chapter 1's equations give them from the energy half omega (X squared + P squared).


#### Q4 The detector rule is a new rule, not stated as one

- Status: Noted
- Finding: Section 9 reads the number left in front of the vacuum as the amplitude for a detector to find the photon. Chapter 2b said applying an operator is a calculation on paper and not a measurement, and both readers quote it. "For light of nearly one colour" has no reason given. The photon's psi plays the part of a wave function but is not one in chapter 2b's full sense, and a factor is missing for its chances to add to one.
- Suggestion: State the rule as part of the assumption about detectors: the amplitude for the detector at x to fire is the number this operator leaves in front of the vacuum. Give its support (the pattern single photons build up on a screen matches the squared length of psi). Say psi "plays the part of" a wave function, and put the one-colour condition and the missing factor in the detail.
- Change: Parked with section 9 in `updates/07-parked.md`. The detector rule has to be stated as a rule when the material is used in the next chapter.


#### Q5 About ten assumptions, half of them unlabelled

- Status: Done
- Finding: The argument check counts about ten assumptions under the conclusion. Five are labelled on the page (the box, the mode's energy, the commutator, the momentum of light, the detector). Five are not: any motion is a sum of modes; the modes are independent; their energies add; the rest of the quantum rules apply to a mode; different modes' operators commute. Ten is not too many, but they are scattered.
- Suggestion: Add one short list of everything the chapter assumes, in section 5 or as a closing detail, in about five groups: classical facts about light taken from Maxwell; that any motion is a sum of modes; the box; that a mode is a quantum system with the pair X and P; the detector rule.
- Change: Hanh: "accept all". Section 9 has "What the chapter assumed": five items (classical facts about light from Maxwell's theory; any motion is a sum of independent modes; the box; the quantum assumption with its extension to many modes; the definition of a particle). The detector rule is no longer among them, since section 9's old material is parked.


#### Q6 Why different modes' operators commute

- Status: Done
- Finding: Section 8 supports "the operators of different modes commute" with "the modes don't act on one another". Those are different claims: commuting says the modes are separate variables, like a particle's x and y; not acting on one another says the energy has no cross terms.
- Suggestion: State both, each with its own support: separate modes are separate variables, as chapter 6's p_x and p_y were, and their energies add because the classical modes are independent.
- Change: Section 8 extends the assumption in two stated ways: different modes are separate variables, as chapter 6's momenta along different directions were, so their operators commute; and the energies add with no term mixing two modes, because the classical modes are independent.


#### Q7 The oscillator structure is matched, not shown

- Status: Done
- Finding: Section 4 gets the rates of X and P by differentiating the known motion, and takes the energy on trust. The one-line check that the energy gives those rates is missing, and it is what makes X and P a pair in chapter 1's sense.
- Suggestion: Add the check in one line, or in a short "The calculation" detail: with the energy half omega (X squared + P squared), chapter 1's equations give dX/dt = omega P and dP/dt = minus omega X.
- Change: Done with Q3, whose accepted suggestion included the one-line check from the energy.


#### Q8 Section 7's check claims two rows it hasn't shown

- Status: Done
- Finding: Row 3 says a detector absorbs light through the lowering operator, two sections before section 9 assumes it. Row 4 says "yes" where section 9 opens by saying the row was left open. The page then concludes that the new meaning agrees with the old.
- Suggestion: Mark rows 3 and 4 as "section 9 shows this", so the reader knows the check finishes there, and soften the conclusion to the two rows shown.
- Change: Row 3 of the check now rests on the ladder having no smaller step, with no detector assumed. Row 4 is marked as left to the next chapter, and the conclusion says the new meaning agrees on the first three counts.


#### Q9 A taller wave, and no wave to watch

- Status: Done
- Finding: Section 6 says brighter light is a taller wave, and a paragraph later that a mode on one rung has no wave to watch. "Completely undecided" phase doesn't follow from "can't both be exact"; it follows from chapter 3, where a single rung is stationary. "No chance changes" reads as an idiom and contradicts the detail, where the scatter grows with n.
- Suggestion: Put the two statements together and say which state each describes: a mode on one rung is stationary, so nothing about the field changes in time; a wave that can be watched is a superposition of rungs, and its amplitude of the wave goes with its average number of quanta. Drop "No chance changes".
- Change: Section 6 has one paragraph, "One rung, and a wave that can be watched": a mode on one rung is stationary, as chapter 3's oscillator was; a wave that can be watched is a superposition of rungs, and for it four times the quanta on average give twice the amplitude of the wave. The detail derives the undecided phase from the state not changing in time. "No chance changes" is gone.


#### Q10 Too much in the main text

- Status: Done
- Finding: 12% of the page is in collapsible details, against 39% for chapter 6. Structure's plan takes the main text from about 6,200 words to about 5,150 without touching the fixed points.
- Suggestion: Section 6: move the single-rung paragraph into its detail and move the molecule's bond to section 7. Section 7: move the table of numbers into a detail. Section 3: motivate the box from section 2 (which modes does the sum run over?) and move most of "The box and open space" into its detail, keeping the two plain statements. Section 10: let section 8 close the puzzle, and merge "The pair's light" into "What is still open".
- Change: Section 3 is motivated from section 2 (which modes are there?), and its main text keeps the two plain statements, with the closeness of the modes moved into the detail. Section 6's single-rung passage is shorter with its detail. The molecule's bond is argued in section 7, beside row 2 of the check. Section 7's table of numbers is a detail. The second closing of the puzzle left with section 10.


#### Q11 Three additions the readers would skip

- Status: Done
- Finding: Both readers would skip, and structure would cut, three passages added for QED or from Hanh's questions: the paragraph on the potential, f = jc/L, and the polarization sentence.
- Suggestion: Claude's view: shorten the potential to one sentence and keep it, since QED should need no revisiting. Keep f = jc/L, because without it f1 and f3 in section 8 come from nowhere. Move polarization into section 3's detail.
- Change: Hanh accepted the suggestion on the page. The potential is one sentence in section 2. f = jc/L stays. Polarization moved into section 3's detail, with the three directions of open space.


#### Q12 Labels, symbols and unexplained units

- Status: Done
- Finding: Each j gives two modes, so j doesn't pick one out, and "the first mode on the list" has no stated order; sections 8 and 9 mix subscripts 1, 2, 3 with sums over k. x means the spring's position and, two lines later, the place in cos kx. Section 5's choice of units and "the same h-bar" arrive without reasons. Section 5's evidence table repeats its detail.
- Suggestion: State the order of the list once (by wave number, positive for one direction and negative for the other) and use k as the label throughout, with 1, 2, 3 only for the three modes of the example. Write the spring's position as q or spell it out. Say in one sentence why units have to be fixed before a commutator can equal h-bar. Shorten the detail under the evidence table.
- Change: A mode is labelled by its wave number k, with the sign giving the direction. Section 8 says the modes are put in a fixed order and that 1, 2 and 3 are the three modes of the example. The spring's position and momentum are spelled out in section 4, so x is only the place. Section 5 says why units have to be fixed before the rule can have h-bar on its right. The evidence table and its detail are left as they are.


#### Q13 Repetition, self-reference and small slips

- Status: Done
- Finding: "The modes don't act on one another" appears seven times and the takeaway seven; "we" 23 times against chapter 6's 8; 34 pointers to "section N" against 16. Section 10's "treats it as a field" sits against section 2's table, which says a wave function is not a field. In the oscillator figure the marked point's arrow points up when that point is moving down.
- Suggestion: Cut the repeats to two or three each. In section 10 say what changes when psi is treated as a field: it stops being one particle's amplitude and becomes a quantity with a value at each point, which the next chapter explains. Fix the figure's arrow.
- Change: "The modes don't act on one another" is cut from sections 4, 5 and 9. The oscillator figure's marked point now sits on the side of the crest where it is moving up. The sentence about treating psi as a field left with section 10 and is noted in the parked file. Self-reference is reduced only where passages were rewritten.

## R. Sections 9 and 10 parked (2026-11-30)

| ID | Note and change | Status |
| --- | --- | --- |
| R1 | Hanh processed three answers on the page (Q1, Q3, Q11: accept), which are applied (see their blocks), then accepted Q2. | Done |
| R2 | Hanh: "section 9 and 10 seem out of place at this chapter", then "yes, park them somewhere". Claude's reading: the chapter's takeaway is section 7 and its consequence is section 8; sections 9 and 10 were about the relation between a field and a wave function, which is exact for the electron and awkward for light. Section 9 ("Where the wave function went", with the detector rule and the photon's wave function), section 10's "The pair's light" and its passage on first and second quantization, and section 8's formula for the field operator are parked in `updates/07-parked.md` for `docs/electron-field.md`. | Done |
| R3 | What stays: section 8 keeps the superposition example (the 0.8 and 0.6 table) and gains "The pair's light" as its own first row, the simplest case of a photon in one mode. Section 3's detail gains "Open space with no box" (the theory built directly in open space, and its rigour). A new short section 9, "What is still open", closes the chapter and adds the wave function to the open list. The page has nine sections. | Done |
| R4 | The passage on first and second quantization, which Hanh proposed ("it makes things go full circle"), is parked and should close the next chapter, where the second step really does start from the wave function. | Open |

## S. Six independent reviews of the nine-section page (2026-11-30)

Six fresh agents read `docs/qft.md` as it stood after "accept all" (nine sections, about 6,670 words, sections 9 and 10 parked).

| Reviewer | Q | S |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 8 | 8 |
| Structure | 7 | 7 |
| Prose and legibility | 7 | 7 |
| Argument check | 6.5 | 7 |

**The ratings have stopped moving.** Five of six are unchanged, and both readers have given 7 in five of the last six rounds. By the rule for late rounds, the next pass adds no content and fixes only what is wrong. Neither reader was lost anywhere. Both say the chapter ends well and call the list of assumptions honest. Section 5's gap, assumption and evidence, section 7's check, "what a higher rung means" and section 8's kets and operator table are named as the strongest parts again. Nothing below is applied yet.

### Errors

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| S1 | 4, 5 | "Finding X and P therefore takes the field and how fast it is changing. The shape of the field at one moment is not enough" contradicts the formula above it, which gives both X and P from one snapshot. It is true only because the mode travelling the other way shares the same two shapes, so a snapshot can't separate the two modes. This is the third version of the passage with an error. Weakest passage for both readers; structure: 790 words of main text with no collapsible section. The table says X squared + P squared = A squared and the text then rescales X and P. | all six | Open |
| S2 | 7 | Check row 3, "A mode can lose one quantum or none", is wrong: a mode with two quanta can lose two. The ladder rules out fractions, not multiples. The row is about a mode's energies and says nothing of a detector. | physics, argument, attentive reader | Open |
| S3 | 9 | The list of assumptions: independence of the modes is physics from Maxwell's theory, not mathematics; "each was marked where it came in" is untrue for the sum over modes; missing are that every wavelength travels at c, the step from Maxwell's classical momentum to the momentum of each quantum, the mode's energy keeping its classical form, one direction and one polarization, and dropping the vacuum's energy. | physics, argument, prose | Open |
| S4 | 3, 2 | Section 3's detail ("Open space with no box") uses "photon", "vacuum" and "superposition" before sections 6 to 8 define them, and breaks section 2's statement that sections 2 to 4 hold no quantum mechanics. | prose, attentive reader | Open |
| S5 | 5 | "It holds in the same form for any field that carries waves", then an exception for the electron's field, which carries waves. | physics, argument | Open |
| S6 | 8 | "Its vanishing is the first row above": the chapter has shown that both states exist and that the operator takes one to the other, not that the photon vanishes. Chapter 2b said applying an operator is a calculation on paper. | argument | Open |

### Structure and clarity

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| S7 | 4 | Move the two rates, the comparison with momentum and the units check into a detail, "The calculation". The main text says in plain words what X and P are and keeps the split, the table and the arrow. | structure, both readers | Open |
| S8 | 8 | The section delays its payoff: five passages come before "The count can change". Order it many modes, the state, the vacuum, the count can change, the pair's light. Collapse "The field is now an operator" with its table, which only the next chapter uses. Both readers ask how section 2's measurable value squares with an operator: an instrument still reads a real number, and which number is a matter of chance. | structure, both readers | Open |
| S9 | 5 | With its detail collapsed, the evidence table reads "like notes to someone who already knows". Tell one piece of evidence plainly in the main text. The units ("why those, why the same h-bar") stop both readers. | both readers, prose | Open |
| S10 | 6 | "No wave to watch": both readers still ask what a mode on one rung is, given section 2's moving crests. Put "length set, phase undecided" in the main text. "For such a wave section 4's rule holds" is true of chapter 3's swinging state, not of any mix. | both readers, argument | Open |
| S11 | 7 | The bond: say directly what it fails (a particle needs a range of momenta with energies fitting one mass; the bond offers one energy and no momentum). By the definition, a crystal's quantum would count as a particle, and row 2 would exclude it. Row 4 implies the photon will get an ordinary wave function. | attentive reader, argument, physics | Open |
| S12 | 9 | Put the assumptions first, then what is open; retitle "What was assumed, and what is still open". The bold line restates sections 7 and 8. | structure, prose | Open |
| S13 | all | Mode labels still drift (k in section 3, 1, 2, 3 in section 8, ties when ordering by the size of k). "Box" can be read as a collapsible section by a reader from chapter 6. Idioms: "on trust", "stands to", "goes through unchanged", "a ladder that counts". Repetition: the takeaway eight times, steps of hf seven. The page narrates itself more than chapter 6. The sentence on the potential: both readers would skip it; physics adds that the potential has extra freedom QED must set aside. | prose, readers, physics | Open |

## T. A trial version from the discussion (2026-11-30)

After the S reviews Hanh and Claude discussed the page without editing it ("don't replace anything. we are just discussing for now"). Hanh's points: the formula X cos kx - P sin kx "was a bit weird to me. I always saw this as e^ix"; the parallel with a spring should go through the energy, "kinetic (in p^2) + potential (in x^2)"; the classical field has x and p too; "can't both be exact" means the two operators have eigenvalues and don't share eigenstates; and, on Claude's remark that the rungs are eigenstates of the energy and of neither q nor p, "this answer is quite interesting". Hanh proposed giving that its own section at the end, to lead into the next chapter, then: "ok, let's try this version and rate it by agents". The page before the trial is saved in the session scratchpad as `qft-before-trial.md`.

| ID | What the trial version does | Status |
| --- | --- | --- |
| T1 | Section 4 is rebuilt on the energy. One shape, cos kx, swings in place with the amount q; its energy is half p squared plus half omega squared q squared, a kinetic part and a stored part, set beside the spring's in a table. q is the position and its rate of change the momentum. The arrow is built from q and p as in chapter 3, and a travelling mode is written as a e^{i(kx - wt)} plus its conjugate. The algebra joining two swinging shapes to a travelling wave is a detail. X and P are gone. This replaces the passage that had an error in three versions (S1). | Done |
| T2 | Section 5 states the assumption as q-hat p-hat minus p-hat q-hat = i h-bar, and says in chapter 2b's terms that the two operators have their own eigenstates and no state is an eigenstate of both. | Done |
| T3 | Section 8 has the classical field written as a sum over modes and, beside it, the field operator with the hats on, with the note that each term carries a factor depending on frequency. It says what the operator stands for and that an instrument still reads a real number. The count changing and the pair's light come before it. "The pair's light" now says the two states exist and the operator takes one to the other (S6). | Done |
| T4 | New section 9, "Counting the quanta or measuring the field": the count is fixed by the energy, the field's value is q, and these don't commute; a three-row table (a rung, the vacuum, chapter 3's swinging state); chapter 2a's wave-or-particle puzzle as two questions put to one state; and the handover, that a mode of light has a ladder with no top and an electron's has two rungs. Section 6's single-rung passage is short and points here. | Done |
| T5 | Section 10, "What was assumed, and what is still open", puts the assumptions first and corrects the list (S3, S12). Also fixed from S: section 7's row 3 (S2) and the bond (S11), section 3's detail (S4), "which fields" (S5). | Done |
| T6 | The page has ten sections and about 7,350 words, about 900 of them in details. It is longer than the version before the trial by about 680 words. | Noted |

## U. Six independent reviews of the trial version (2026-11-30)

The first runs stopped on the Fable usage limit; the six reviews were rerun on Opus. Ratings are not strictly comparable with earlier rounds, which ran on Fable.

| Reviewer | S (Fable) | U (Opus) |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 8 | 7.5 |
| Structure | 7 | 6 |
| Prose and legibility | 7 | 7 |
| Argument check | 7 | 6 |

What the trial settled: both readers could say what q and p are and why a shape of the field is a spring through its energy, which no reader managed before. Both readers say section 9 belongs and is the payoff; "wave or particle" and "what a higher rung means" are among the strongest passages. Nothing below is applied yet.

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| U1 | 4, 5, 9 | The step from a standing shape to a travelling mode. Section 5 assumes the rule for one shape's q and p, then gives a-hat to each travelling mode, built from two shapes. Missing: the two shapes' pairs commute, and the scale. The photon's momentum h-bar k and section 9's "the field's value is q" depend on it. "Shape" and "mode" are never told apart. Weakest passage for both readers. | all six | Done |
| U2 | 9 | WRONG: "a ladder with two rungs can't build a wave that anyone could watch. That is why the electron was first met as a particle." Chapter 3 says a mix of two rungs swings; chapter 2a shows electrons interfering. The real reasons: a mode holds at most one electron, so no large wave can dwarf its noise; and states with different electron numbers can't be superposed, because they differ in charge. Claude proposed this bridge in conversation. | both readers, physics, argument | Done |
| U3 | 9 | WRONG: "Chapter 2a began with a puzzle: light arrives in packets ..." Chapter 2a begins with Stern and Gerlach; light's packets are in a collapsible section of its section 5. Also, one reading of the field is one number; the swing shows only in averages. | structure, argument | Done |
| U4 | 9 | Two invalid steps: "doesn't commute with p, so it doesn't commute with the energy" needs the p squared part; "operators that don't commute have different eigenstates" is not what chapter 2b showed. Sound route: q-hat moves a rung up and down (chapter 3's box), so no rung is an eigenstate of it. "The vacuum has no photons, and that leaves its field unable to be exactly zero" gives the wrong cause. | argument, physics, attentive reader, prose | Done |
| U5 | 4 detail | WRONG in sense: the sin kx shape's arrow is a quarter turn behind, not ahead, and the opposite for a leftward wave. The arrow's length is omega times the amplitude in the detail, against "the amplitude" in the main text and caption. | physics, prose | Done |
| U6 | 2, 4, 9 | For QED: this page takes q from the electric field; QED takes it from the potential, with the electric field as (minus) the momentum. A legitimate choice, but QED would swap the roles. Either say the two can trade roles or build q from the potential. Also: the field at one exact point has unlimited spread, so instruments read an average over a small region; E = pc should be E = |p|c with omega = c|k|. | physics | Done |
| U7 | 5, 10 | Unlisted assumption: the mode's energy operator is half p-hat squared + half omega squared q-hat squared and moves the state (chapter 2b called this a guess for particles). The momentum per quantum is taken from Maxwell's theory, not "with" the quantum assumption. | argument, prose | Done |
| U8 | 7 | Row 3: "A mode's energy changes by whole quanta" is loose for a superposition; say any measurement finds a whole number and a detector absorbs one quantum at a time. | physics | Done |
| U9 | 8, 9 | Structure: end section 8 at "The pair's light" and open section 9 with the field operator, rebuilding section 9's argument on it (every term adds or removes one photon, so in a state of definite count the field averages zero). Section 6's single-rung paragraph now duplicates section 9. | structure | Open |
| U10 | all | Length: main text about 6,340 words against chapter 6's 4,000; structure's plan reaches about 5,960 in total. p has two meanings (the field's and the photon's); mode labels k, j and 1, 2, 3 drift; the caption on the oscillator figure contradicts "the oscillator is the shape, not the point"; "box" inside the collapsible section can be read as the collapsible itself. | structure, prose, readers | Open |

Hanh: "yes, with the sentence". One pass kept the trial version and fixed U1 to U8. Section 4 is now "The field's oscillators" and defines a mode (travels) and a shape (swings in place); it derives dq/dt = p and dp/dt = minus omega squared q from the energy, and says the mass is taken as 1. The sentence for QED: light's q is taken from the electric field here, QED takes it from the potential with the electric field as p, and the two can trade roles without changing any result. Section 5's assumption covers each shape, says different shapes commute and gives the energy operator; a new detail builds the travelling modes' operators from the shapes' and checks their rule. The two-rung bridge, the claim about chapter 2a, section 9's argument (now on the field operator from section 8) and the sign in section 4's detail are corrected. Section 10's list includes the energy operator and puts the momentum per quantum under Maxwell's theory. The next chapter's link to section 4 is updated. U9 and U10 (reordering, cuts) are still open. The page is about 7,950 words, 6,800 outside the details.

## V. Six independent reviews after the fixes for U (2026-11-30)

Hanh: "rate it with the agents". Run on Opus, as in U.

| Reviewer | U | V |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 7.5 | 8 |
| Structure | 6 | 7 |
| Prose and legibility | 7 | 6.5 |
| Argument check | 6 | 7 |

The argument check now marks the step from shapes to travelling modes as derived, and finds every item on section 10's list accurate. Physics finds every formula, sign, factor and number right, and nothing that QED's box, polarizations or commutators would have to undo, apart from V1 and V2. Both readers name section 5's gap and assumption, section 6's "brighter against bluer" and section 9's "wave or particle" among the strongest passages, and say the chapter ends well. Nothing below is applied yet.

### Errors and points for QED

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| V1 | 9 | "Wave or particle" runs two waves together. The swinging average of the field needs many quanta in one mode and exists only for light. The pattern built up one quantum at a time comes from the shape of the mode, and photons show it too (one photon at a time through two slits). The QED chapter and the next chapter's "where the wave function went" rely on the second. "Only" in the electron sentence is too strong. | physics | Done |
| V2 | 4 | The sentence for QED: QED's p is minus the electric field, and the swap that keeps the rule is new q = p/omega, new p = minus omega q. Say "minus the electric field" and give the swap in one clause. | physics, argument | Done |
| V3 | 4 | "dq/dt = p" is the definition of p, so the derivation is circular. We already know the shape swings at omega; a constant energy forces the omega squared; with p = dq/dt, chapter 1's equations then reproduce the motion. "Which take the mass as 1" confused both readers (light has no mass): it is the factor in front of p squared, and each shape's q is rescaled on its own scale. | argument, physics, both readers | Done |
| V4 | 5, 8 | Time is counted twice: section 5 says the energy operator moves the state, and section 8 puts the time into the field operator. Say once that the time has been moved from the state into the operator, which gives the same averages. | attentive reader, argument, physics | Done |
| V5 | 7 | Row 3 cites chapter 2a's packets for a detector absorbing one quantum at a time; the photoelectric effect has a semiclassical explanation. Cite section 5's half-silvered mirror. "Compton confirms it" should be "is consistent with it". | physics, argument | Done |
| V6 | 8 | "The energies of the modes add, because the classical modes are independent" has no step behind it. Section 8's "we extend it" contradicts section 5, which already assumes different shapes commute. | argument, prose, attentive reader | Done |
| V7 | 9 | "An electron's mode holds none or one" is a forward claim: point to chapter 5's exclusion principle and the next chapter. "A mix of n - 1 and n + 1" fails for n = 0. | argument, physics, hurried reader | Done |

### Terms, order and length

| ID | Finding | Reviewers | Status |
| --- | --- | --- | --- |
| V8 | The mode and shape distinction is not carried through: section 2 uses "shape" for a profile; section 5's heading and section 10 say "mode" where "shape" is meant; a-hat-1 means the cos kx shape in section 5's detail and the example's first mode in section 8; p means a shape's rate of change and, in section 7, the photon's momentum. Both readers ask which object carries the ladder. The oscillator figure still shows one point moving and says "one mode is an oscillator". | prose, both readers, structure, physics | Done |
| V9 | Structure: end section 8 at "The pair's light" and open section 9 with the field operator; move the step from the arrow to the operator into section 6 so section 5 does one job; cut section 6's single-rung paragraph, which previews section 9; section 9 says its point six times. Cutting plan to about 5,050 words of main text and 1,400 in details. Cut the potential paragraph in section 2, which section 4's sentence now covers. | structure, prose | Done |
| V10 | Section 2 says the wave function is "not being rewritten", against chapter 5's promise that the coming chapters treat psi as a field. Chapter 6's two sentences still say this chapter takes up the negative energies (Hanh's call, pending since G11). | attentive reader, prose | Section 2 done; chapter 6 open, Hanh |

Hanh: "fix this but by reading the complete text. do not fix locally". Claude read the whole page and rewrote it in one pass (the page before is in the session scratchpad as `qft-before-V.md`). The changes, by finding:

- V1: section 9 has "Two kinds of wave": the field's own wave (the average of readings, needs many quanta in one mode) and the wave of where a quantum is found (stripes built up one photon at a time, from the shapes of the modes; the next chapter shows how). Electrons show only the second, one at a time or in a beam.
- V2: section 4 says QED takes q from the potential and "minus the electric field plays the part of p", and gives the swap q to p/omega, p to minus omega q, which leaves the energy and the rule unchanged.
- V3: the shape swings at omega and its energy is fixed, so the stored part has to be half omega squared q squared; Hamilton's equations then reproduce the swing. The scale of q is chosen so the energy of motion is half p squared, "as it would be for a weight of mass 1". For light, with q from the electric field, the stored part is the electric energy and the part from motion the magnetic energy.
- V4: section 9 says the time is written into the operator and the state is then held fixed, and that chapter 2b's way gives the same averages.
- V5: section 7's third row cites the half-silvered mirror; Compton "agrees with" the momentum per quantum.
- V6: section 5's assumption includes that the field's energy is the sum of the shapes' energies; section 8 points back to it and no longer says "we extend it".
- V7: section 9 ties "none or one" to chapter 5's exclusion principle and handles n = 0.
- V8: section 2 says "profile" for the string at one moment; section 4 defines mode and shape and says each wavelength has two shapes making two modes; section 5 is "a shape is a quantum oscillator"; shape operators in the detail are a_c and a_s; the photon's p is marked as not section 4's p. The figure is redrawn as one shape swinging in place (`shape-is-oscillator.png`).
- V9: the step from the arrow to the operator is the opening of section 6; section 8 ends at "The light of the pair"; the field operator opens section 9 and its argument uses it; the operator and state table is a detail; section 9's restatements are cut and the vacuum row merged; section 6's single-rung paragraph is cut; the paragraph on the potential in section 2 is cut; section 10 opens on the result.
- V10: section 2 now says chapter 5's promise about psi is the next chapter's step, and that light comes first because its field was never a wave function. Chapter 6's two sentences are untouched.

The page is about 7,630 words, 6,380 outside the details (it was 7,950 and 6,800). Structure's target was about 6,450 in all, so it is still long. No reviewer has read this version.

## W. Six independent reviews of the whole-page rewrite (2026-11-30)

Hanh: "rate it with the agents". Run on Opus.

| Reviewer | V | W |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 8 | 8 |
| Structure | 7 | 7 |
| Prose and legibility | 6.5 | 6.5 |
| Argument check | 7 | 7 |

**No rating moved.** Both readers have given 7 in every round since S. By the rule for late rounds, the next pass fixes only what is wrong. Physics found every formula, sign and number right, checked the swap to the potential (q to p/omega, p to minus omega q) against E = minus dA/dt and found it correct, and checked the shape-to-mode algebra. The argument check says the main line holds and the holes are in the bridges. Nothing below is applied yet.

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| W1 | 3, 4 | The sentences about QED ("the one the chapter on QED uses, with a cube whose opposite faces are joined"; "treats each mode as this chapter does"; "minus the electric field plays the part of p") describe a QED chapter that doesn't exist yet. The current `docs/qed.md` works in open space, with four polarizations (Gupta-Bleuler), and writes the conjugate momentum as plus E with lower indices. They hold only if QED is rewritten with a periodic box, two polarizations and Coulomb gauge. Commit to that, or soften to "a QED chapter can". | physics | Open, Hanh |
| W2 | 4 | The paragraph on QED and the potential stops both readers ("the potential" is only in collapsible sections of chapters 4 and 6; it cites section 5's rule before section 5). Three reviewers would move it into a detail. | both readers, prose, structure | Open, Hanh |
| W3 | 4, 6 | Which object is the oscillator: section 4 says the shapes, section 6's summary says the modes, and they agree only in a detail. The step from shapes to travelling modes is explained twice (section 4 and section 6). Say once, in the main text, that the two shapes and the two travelling modes are the same two oscillators in different variables, and that the travelling ones are used because their quanta have one direction of momentum. "Arrow" has three meanings. | both readers, structure, prose | Open |
| W4 | 9 | "They come from the shapes of the modes the photon is in" is wrong (one photon in one travelling mode gives no stripes; the stripes come from the amplitudes over modes), reuses "shape" in a new sense, and is the attentive reader's weakest passage. Section 7's row 4 and this bullet suggest the photon will get a position wave function, which a photon doesn't have; the next chapter's wave function is the electron's. | physics, both readers, prose | Open |
| W5 | 9 | The electron handover: "holds none or one ... So the electron's field never has its own wave to see" overclaims. The step from chapter 5's exclusion to modes belongs to the next chapter, and many modes with less than one quantum each can add up to a large average field. Soften to "the next chapter shows" and add the forward claim to section 10's list. Keep it in the main text, as Hanh asked for the handover. | argument | Open |
| W6 | 5, 9 | Time: section 5 says the energy operator moves the state; section 9 says the state is held fixed. Four reviewers flag it. | both readers, prose, argument | Open |
| W7 | 4 | "Each wavelength has exactly two shapes": two independent ones. "Add a wave ... travelling right to the same wave travelling left": with suitable phases. The step "a position and a momentum in chapter 1's sense" should use chapter 1's definition, which gives p as the rate of change of q from the energy; the units remark in section 5 misplaces the reason for the scale. | physics, argument | Open |
| W8 | 8, 10 | The count states are not said to cover every state of the field. The single-mode photon in "The light of the pair" is an idealization not on the list. Item 2 of the list is mislabelled; the k = 0 uniform part is not mentioned. | argument, physics | Open |
| W9 | 5, 7 | The mirror row in section 7 is experiment returned as a check. LIGO added squeezed light after its first detection ("now use"). | argument, physics | Open |
| W10 | all | Length: about 7,600 words, 6,300 in the main text; structure's plan reaches about 6,450. Labels (a-hat-L clashes with L), "stands for", "cancel their travel", self-reference. | structure, prose | Open |

## X. Four fixes from W (2026-11-30)

Hanh, quoting four points (the misuse of "shape" in section 9, time, labels, the sentence for QED): "fix these, leave the rest".

| ID | Change | Status |
| --- | --- | --- |
| X1 | Section 9's second wave no longer says "the shapes of the modes". It says a photon in a single mode would land anywhere with the same chance, and the stripes come from the photon being spread over several modes with an amplitude on each, as in section 8's superposition; the next chapter shows how. This also fixes the physics error in W4. | Done |
| X2 | Time: section 5 and section 10 say the energy operator "sets how things change in time", not that it moves the state. Section 9 says chapter 2b put the change on the state, this chapter puts the same change on the field operator and holds the state fixed, and cites chapter 3's detail (the average of a-hat turns as e^{-i omega t} in any state) for why the averages agree. The reference to section 4's detail-only arrow is gone. | Done |
| X3 | Labels: the travelling modes' operators in section 6's detail are a-hat-plus and a-hat-minus, for k positive and negative, so nothing clashes with the box length L. Section 8 says a-hat-1 is the operator of the mode with wave number k_1, and the table says "the first mode". | Done |
| X4 | The sentence for QED, still in the main text of section 4: "the potential" is introduced in a clause, and the forward reference reads "the quantum rule that the next section assumes". Whether QED will be rewritten to match (W1) and whether the paragraph moves into a detail (W2) are left as they are. | Done |
| X5 | Hanh asked "what is the QED paragraph?", then: "cut it". The four sentences in section 4 about QED taking q from the potential and the swap between the two choices are cut. The two sentences saying which energy of light goes with q and which with p stay. The closing list no longer says QED takes q from the potential. This settles W2; W1 (whether QED is rewritten to match this chapter) no longer depends on this page saying anything about it. | Done |
| X6 | Hanh: "keep the beginning but drop the part that is forward looking", then "next chapter is ok, but too far ahead is not". Every pointer past the next chapter is cut: section 1's plan (the cause of the event is now "not in either chapter"), section 3's box (QED's cube) and its detail (QED's three directions and polarizations), section 5 (Field Quantization), section 10 (the cause now "needs the field of light and the field of the electron to act on each other, and this chapter leaves that out"), and the Field Quantization and QED entries in "Where this comes back", which keeps only the next chapter. | Done |

## Y. Six independent reviews after X (2026-11-30)

Hanh: "rate it with the agents". Run on Opus.

| Reviewer | W | Y |
| --- | --- | --- |
| Reader, attentive | 7 | 7 |
| Reader, hurried | 7 | 7 |
| Physics | 8 | 8.5 |
| Structure | 7 | 6 |
| Prose and legibility | 6.5 | 7 |
| Argument check | 7 | 7 |

**The readers are still at 7.** Physics checked every formula, number and figure again and found them right; what it lists are missing caveats. Every reviewer names section 9 as a weak place. The step from shapes to travelling modes is flagged for the third round running (W3). Nothing below is applied yet.

| ID | Section | Finding | Reviewers | Status |
| --- | --- | --- | --- | --- |
| Y1 | 9 | The time paragraph is the attentive reader's weakest passage, and its support covers less than it claims. Chapter 3's detail shows that the average of a-hat turns as e^{-i omega t}, which covers the average field only. The page also uses the scatter and the chances of each reading. Physics' wording: moving each energy's turning factor from the state onto the operator leaves every overlap unchanged, so every chance is the same; chapter 3's result is the simplest case. The readers would also accept marking the paragraph as one they can skip. | both readers, physics, argument | Open |
| Y2 | 9 | The stripes. Section 7 leaves "where a photon is likely to be found" to the next chapter, and section 9 uses a rule for it anyway. Either state the detector rule as an assumption, or turn the sentence into a plain pointer to the next chapter. Fixed stripes need modes of the same frequency (k and -k, or other directions), and section 8's k_1 and k_2 would give stripes that drift. | argument, physics, both readers | Open |
| Y3 | 9 | The electron paragraph rests on two claims the page does not support. "A swing that stands out needs many quanta in one mode" can point to chapter 3's coherent state (the swing is about 2 sqrt(n) widths). "A mode of the electron's field holds none or one" needs the next chapter's step from exclusion to modes. Present the paragraph as a preview. Physics finds it correct as physics. Repeats W5. | argument | Open |
| Y4 | 4, 6 | Which one is the oscillator, the shape or the travelling mode. Structure (MUST): do the step once, in section 6, with the reason a travelling mode can't serve as q (its size stays fixed, so nothing in it swings). Then say in the main text that the travelling mode is also an oscillator and why it is the one counted. Third round (W3). | structure, both readers | Done, Y13 |
| Y5 | 5 | Error: "hbar is an energy times a time, so q and p have to be measured on scales ..." gives the wrong reason. Doubling both q and p keeps the units and changes the ladder. The scale is fixed by section 4's result that q and p are a pair in Hamilton's sense. Repeats W7. | argument | Open |
| Y6 | 3, 4, 5, 8, 10 | Physics caveats. Which energy of light counts as stored depends on which quantity is q, and the other choice swaps them. j = 0 (a uniform field that doesn't swing) is left out of the box's list. +k and -k share a frequency, so "different wavelengths and so different frequencies" in section 8 is loose. LIGO "now uses" squeezed light (added in 2019). The cause of the event also needs the nucleus's field. Use "two independent shapes" in section 4. | physics, argument, attentive | Open |
| Y7 | all | Prose errors: "stands for" (section 9); "It holds in the same form for fields like light's, such as the vibrations of a crystal" doesn't parse; "1.022 MeV for the electron's mass" (it is 2mc^2); a is the arrow at t = 0, not the turning arrow; "mix" and "superposition" both used; chapter 3's term is "coherent state". | prose | Open |
| Y8 | all | Length and repetition. The takeaway sentence appears seven times (cut the copy at the start of section 10 and item 5); the cause being outside the chapter four times; the commuting of modes five times; an exact count with no exact field four times. Structure's plan reaches about 6,460 words. Section 2 defines the field by strength and direction and then uses one number; the one-polarization note sits in section 3's detail. | structure, prose, attentive | Open |
| Y9 | 10 | The list of assumptions misses what section 9 uses: the detector rule (Y2), the electron's none-or-one rule (Y3), a classical wave being a coherent state, and count states covering the whole field. Item 5's "rests on experiment" applies only to the photon being chapter 2a's packet. | argument | Open |
| Y10 | ch6 | Chapter 6 still promises that this chapter takes up the negative-energy wave functions. Same as G11. | prose, argument | Open, Hanh |
| Y11 | 4 | Hanh, on the hurried reader's request for a picture of a travelling wave as two standing shapes out of step: "diagram not words". New figure `two-shapes-travelling.png` (scene TwoShapesMakeTravellingWave) after the sentence that says a travelling mode is the two shapes a quarter of a swing apart: three moments, cos kx shape plus sin kx shape equals their sum, with the sum's crest moving right. No words added. | Done |
| Y13 | 4, 6 | Hanh chose to keep the shapes (their q and p can be pictured, so section 5's assumption sits there) and asked for "a paragraph that explains the rationale for switch to a traveling wave". The switch is now made once, in section 6. Section 4 keeps only shapes: it says we look for the oscillators in the shapes because a shape's size is a position we can point at, that each wavelength has two independent shapes, and gives each shape its arrow. Section 6 opens with operators for the shapes, then "Which oscillators to count": the two shapes regroup into two travelling modes (the Y11 figure moved here), the same two oscillators along different axes; a quantum of a shape has an undecided direction, a quantum of a travelling mode goes one way, and section 7 needs a momentum with a direction, so we count travelling modes. Then "A travelling mode's arrow" with the formula. The two calculations (classical and operators) are one detail. Section 9's "section 4 gave each mode an arrow" now says section 6. | Done |

#### Y12 Why the stored energy is ω² q² / 2

- Status: Open
- Finding: The hurried reader doesn't follow "its energy stays fixed while it swings, so the stored part has to be ½ω²q²". The argument is right (physics checked it), but it asks the reader to do a step in their head, and it doesn't use what they already know. Chapter 3 wrote the spring's energy as p²/2m + ½mω²x² (its section on the arrow), so the result is already on an earlier page.
- Suggestion: Tie it to chapter 3's spring instead: "Chapter 3's spring has the energy p²/2m + ½mω²x², and it swings at ω. Put m = 1: a weight of mass 1 swings at ω only on a spring of stiffness ω², so a shape that swings at ω stores ½ω²q²." Move the energy-stays-fixed argument into a short detail, or drop it.
- Jump: [rendered page](http://localhost:8080/qft.html?rev=Y12) · [source, line 137](../docs/qft.md#L137) · search text: `and its energy stays fixed while it swings` (section 4, the spring's energy)

---

## Index by section

| Iteration | Items |
| --- | --- |
| Iteration Y | six independent reviews after X: Y1 to Y10 |
| Iteration X | six fixes from W: X1 to X6 |
| Iteration W | six independent reviews of the whole-page rewrite: W1 to W10 |
| Iteration V | six independent reviews after the fixes for U: V1 to V10 |
| Iteration U | six independent reviews of the trial version: U1 to U10 |
| Iteration T | a trial version from the discussion: T1 to T6 |
| Iteration S | six independent reviews of the nine-section page: S1 to S13 |
| Iteration R | sections 9 and 10 parked: R1 to R4 |
| Iteration Q | six independent reviews of the page with the box: Q1 to Q13 |
| Iteration P | Hanh's read of the revised page: P1 to P4 |
| Iteration O | the page revised for the six reviews: O1 to O9 |
| Iteration N | six independent reviews of the ten-section page: N1 to N17 |
| Iteration M | Hanh's read after the third round: M1 to M14 |
| Iteration L | five independent reviews of the nine-section page: L1 to L9 |
| Iteration K | the page revised for the second round of reviews: K1 to K9 |
| Iteration J | five independent reviews of the two-part page: J1 to J14 |
| Iteration I | the page revised for the reviews, then put in two parts: I1 to I14 |
| Iteration H | five independent reviews of the chapter 7 page: H1 to H19 |
| Iteration G | first draft, the ring, two pages: G1 to G12 |
| Iteration F | four independent ratings of outline E: F1 to F12 |
| Iteration E | the outline rebuilt around the two weak steps: E1 to E10 |
| Iteration D | four independent ratings of outline C: D1 to D23 |
| Iteration C | the outline revised for the reader: C1 to C10 |
| Iteration B | independent ratings of the outline: B1 to B16 |
| Iteration A | whole chapter: A1 to A11 |

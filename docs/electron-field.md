# The Electron's Field

[Chapter 7](qft.md) took a field apart into wave patterns and made each pattern quantum. For light that gave the photon, a way to write the state of the field as counts of photons, and a lowest state, the vacuum. It also wrote down one third of a puzzle: a packet of light vanishing, as one step down on one ladder.

This chapter does the same for the electron. It asks what Dirac's $\psi$ becomes when it is treated as a field, and what that makes of the negative energies.

Here is where we end up:

| | A wave function | A field |
| --- | --- | --- |
| The number of particles | Fixed from the start | Goes up and down in steps of one |
| A wave whose phase turns the usual way | A state with positive energy | The part of the field that removes a particle |
| A wave whose phase turns backwards | A state with negative energy | The part of the field that adds an antiparticle |

## 1. What is still open

**The pair.** Chapter 7 opened with a packet of light turning into an electron and a positron near a nucleus.

| | Packets of light | Electrons | Positrons |
| --- | --- | --- | --- |
| Before | 1 | 0 | 0 |
| After | 0 | 1 | 1 |


The first column is done: the light's count going from one to none is one step down on a ladder of light. The other two columns are not. Nothing so far says what an electron or a positron is in terms of a field.

**The negative energies.** Chapter 6's table has four wave functions for an electron at rest, and two of them have the energy $-mc^2$. An electron that could drop into one of them would keep falling, and chapter 5 found no lowest state to stop it.

**A negative energy is a phase turning backwards.** This chapter uses one fact from chapter 2b all the way through. The phase of a state with a definite energy turns at a steady rate, and the energy sets how fast: $E/h$ turns each second. With a positive energy the phase turns clockwise. So a state with a negative energy is one whose phase turns the other way, anticlockwise. From here on, "turning the usual way" means clockwise, and "turning backwards" means anticlockwise.

*[Figure to come: two clock faces, one for energy $+E$ turning clockwise and one for $-E$ turning anticlockwise at the same rate.]*

**What a way out has to do.** There are three requirements, and section 6 comes back to each.

1. **Stop the fall.** There has to be a lowest state, with nothing below it.
2. **Account for what is seen.** Positrons exist, with a positive energy, and an electron and a positron appear together out of light.
3. **Keep Dirac's equation**, because it gave the spin and the strength of the electron's magnet.

**The plan.** Section 2 finds out what the value of a field becomes once its patterns are quantum, using light. Section 3 treats Dirac's $\psi$ as a field. Sections 4 and 5 deal with the half of it that turns backwards. Section 6 goes back to the pair and to the three requirements.

**Two of the pair's three counts are still unexplained, and two of chapter 6's wave functions still have a negative energy. A negative energy is a phase turning backwards.**

## 2. The field's value becomes two steps

[Chapter 7](qft.md) said a field has a value at every point, and then made its patterns quantum. This section asks what has become of the value.

**The spring first.** [Chapter 7's section 4](qft.md#_4-the-field-s-oscillators) said the spring's position is the shadow of its arrow. A shadow can be written with the arrow and its mirror image. The mirror image has the same across part and the opposite up part, so adding the two cancels the up parts and leaves twice the shadow.

Here is an arrow of length one at four moments of its turn.

| Angle turned | Arrow | Mirror image | Sum | Shadow (half the sum) |
| ---: | --- | --- | ---: | ---: |
| 0° | $1$ | $1$ | 2 | 1 |
| 60° | $0.5 - 0.87i$ | $0.5 + 0.87i$ | 1 | 0.5 |
| 90° | $-i$ | $+i$ | 0 | 0 |
| 180° | $-1$ | $-1$ | $-2$ | $-1$ |

The arrow turns clockwise and its mirror image turns anticlockwise, and their sum stays on the line the whole time.

*[Figure to come: an arrow and its mirror image turning opposite ways, with their sum moving back and forth along the horizontal line.]*

**The quantum spring.** In chapter 3 the arrow became the step down, $\hat a$, and the mirror image became the step up, $\hat a^\dagger$. So the position of the quantum spring is no longer a number. It is the sum of the two steps:

$$\text{position} \;\propto\; \hat a + \hat a^\dagger.$$

That was already true in chapter 2b, where position became an operator. Chapter 3 tells us which operator it is for a spring.

**The field.** By the same section, the value of the field at a place is the shadow of each pattern's arrow, added up over the patterns. So the same thing happens to it. For each pattern, the value of the field has two parts:

- a part with $\hat a$, which **removes** a lump from that pattern;
- a part with $\hat a^\dagger$, which **adds** a lump to it.

The value of the field has stopped being a number and become a tool. It doesn't do anything by itself. It is what the theory uses to write down a change in the counts.

**At work on a list.** Take chapter 7's list $(1, 0, 0)$, one photon in the first of three patterns, and the first pattern's two parts. The removing part gives $(0, 0, 0)$, the vacuum. The adding part gives $(2, 0, 0)$.

**The two parts turn opposite ways.** The classical arrow turned clockwise and its mirror image anticlockwise. The two parts of the field keep those turnings. The removing part turns the usual way, at the pattern's frequency. The adding part turns backwards at the same rate.

There is a reason for this, and it is section 1's fact about phases. Removing a lump lowers the energy by $hf$. A state's phase turns at a rate set by its energy, so the state after the step turns more slowly than the state before it, by exactly $f$ turns each second. The tool that joins the two has to make up that difference, and that is its turning. The box goes through it. The rule that comes out is the one the rest of the chapter stands on:

> **A part of a field that turns the usual way at the frequency $f$ lowers the energy by $hf$. A part that turns backwards raises the energy by $hf$.**

**What has happened to the waves.** Before the quantum step, a wave pattern was something the field could be doing, which made it a state of the field. Now the states are lists of counts and mixes of them. The wave patterns are still in the theory, but they have a different job: each one labels a part of the field's value and says which pattern that part adds to or removes from. In particular, a wave turning backwards is no longer a state that something could be in. It is the label on a part that raises the energy.

**For light, both parts concern the same lumps.** The second arrow is the mirror image of the first, so the adding part and the removing part belong to one ladder. The electric field adds photons and removes photons, and there is no second kind of lump.

<details>
<summary>The calculation: the turning and the energy</summary>

**Where the turning is counted.** A state with the energy $E$ has a phase $e^{-iEt/\hbar}$, turning clockwise at $E/\hbar$. Physicists can count this turning on the states, as chapter 2b did, or move all of it onto the tools and keep the states still. Both give the same chances. It must be counted once and not twice. This chapter counts it on the tools.

**The step down.** Let $\hat a$ take a state of energy $E$ to a state of energy $E - \hbar\omega$. Counted on the states, the first has the phase $e^{-iEt/\hbar}$ and the second $e^{-i(E - \hbar\omega)t/\hbar}$. The ratio of the first to the second is $e^{-i\omega t}$. Moving the turning onto the tool gives

$$\hat a(t) = \hat a\,e^{-i\omega t}, \qquad \hat a^\dagger(t) = \hat a^\dagger\,e^{+i\omega t}.$$

So a tool that turns clockwise at $\omega$ lowers the energy by $\hbar\omega$, and one that turns anticlockwise raises it by $\hbar\omega$. Nothing in the argument used what kind of ladder the tool acts on.

**The field of one pattern.** For a pattern with wavelength $\lambda$ and $k = 2\pi/\lambda$, at the place $x$,

$$\text{value} \;\propto\; \hat a\,e^{i(kx - \omega t)} + \hat a^\dagger\,e^{-i(kx - \omega t)}.$$

The wave beside the step up is the mirror image of the wave beside the step down. Section 5 uses that.

**Sizes of the steps.** Chapter 3's box gives $\hat a$ on rung $n$ as $\sqrt n$ times rung $n - 1$, and $\hat a^\dagger$ as $\sqrt{n + 1}$ times rung $n + 1$. So the adding part acting on $(1, 0, 0)$ gives $\sqrt2$ times $(2, 0, 0)$.

</details>

**Once the patterns are quantum, the value of a field is a tool with two parts. The part turning the usual way removes a lump and lowers the energy. The part turning backwards adds a lump and raises it.**

## 3. The electron's wave, treated as a field

Section 1's third requirement was to keep Dirac's equation. This section keeps the equation and changes what $\psi$ is.

**First assumption: $\psi$ is a field.** Light was known as a wave, and it turned out to come in lumps. The electron was known as a particle, and chapter 2a found that it comes with a wave. So try the same treatment on both. Treat Dirac's $\psi$ as a field with a value at every point, and make its patterns quantum. This is a leap by analogy, and it is an assumption.

**The electron's patterns.** The patterns of light were its steady waves. The patterns of $\psi$ are the steady waves that solve Dirac's equation: for each momentum, a wave of that momentum in which every entry of the column turns steadily in time. Chapter 6's four wave functions are the ones with momentum zero. For every momentum there are four again, two whose phase turns the usual way, with a positive energy $E$, and two that turn backwards, with $-E$. In each pair one is spin up and one is spin down.

As a field, $\psi$ is a sum of all these patterns, each in some amount:

$$\psi = \sum \Big[\, b \times (\text{a pattern turning the usual way}) \;+\; c \times (\text{a pattern turning backwards}) \,\Big].$$

The sum runs over the momenta and the two spins. The amounts $b$ and $c$ play the part that the arrow played for light.

| | Light | The electron |
| --- | --- | --- |
| The field | The electric field | Dirac's $\psi$ |
| A pattern | A wave of one wavelength and direction | A solution of Dirac's equation with one momentum and spin |
| Its amount | The arrow | $b$ for the usual-way patterns, $c$ for the backwards ones |
| A lump | A photon | To be found |

There is one difference to notice. For light, the backwards part was the mirror image of the usual part, so one arrow did for both. Dirac's equation has four separate solutions for each momentum, so $c$ is an amount in its own right and not the mirror image of $b$.

**The usual-way half.** Start with the half that causes no trouble. Make each $b$ a step down on a ladder, as chapter 7's section 6 did for the arrow. Its part of $\psi$ turns the usual way, so by section 2's rule it lowers the energy by $E$. A lump on this ladder has the energy $E$ and the momentum of its pattern, which are the energy and momentum of an electron. So the lump is an electron, and this half of $\psi$ removes electrons.

**Second assumption: none or one.** Chapter 5 recalled Pauli's exclusion principle: no two electrons can be in the same state. So an electron's pattern holds no electron or one, and never two. Its ladder has two rungs.

*[Figure to come: an electron pattern's two-rung ladder beside a light pattern's ladder with no top.]*

This is not chapter 3's ladder. Chapter 3 derived that a spring's ladder has no top, so a two-rung ladder needs a different rule for swapping its two steps. We take the two rungs as an assumption here, and why the electron's field obeys that rule is left to [Field Quantization](field-quantization.md).

**No electron wave to watch.** Chapter 7's section 9 said that a wave you could watch is a mix of many rungs. An electron's pattern has two, so there is no electron wave that could be watched the way a light wave or a wave on a string can. The stripes in chapter 2a's two-slit experiment were not such a wave. They were the amplitude of one electron, as the next paragraph says.

**Where the wave function went.** Take the states with one electron in all. Each is a list with a single one in it, and a mix of them has one amplitude for each pattern, which means one for each momentum and spin. Those amplitudes are the positive-energy wave function of chapters 5 and 6, written by momentum. So the wave function hasn't been thrown away. It is what the field's state looks like when there is one electron.

**What is left.** Half of $\psi$ turns backwards, and its amounts $c$ haven't been touched.

**Treat Dirac's $\psi$ as a field, with no more than one electron in each pattern. Its usual-way half removes electrons, and the old wave function is the state of the field when there is one electron.**

## 4. The backwards half: the fall returns, and what stops it

**The same step, tried on $c$.** The amount $c$ of a backwards pattern looks like any other amount. So do to it what was done to $b$, and make it a step down on a ladder of its own.

Section 2's rule now gives something odd. This part of $\psi$ turns backwards, so it raises the energy by $E$. A step down that raises the energy must be removing a lump whose energy is negative, $-E$.

So the lumps on this ladder are electrons with negative energy, and the fall of chapter 5 is back. Each lump added lowers the energy.

**With a ladder that has no top, there is no way out.** If such a pattern could hold any number of lumps, the energy could be lowered without end, and the field would have no lowest state.

**With two rungs there is a lowest state.** By the second assumption the pattern holds none or one. Then the energy can't go lower than "one", and the lowest state of the pattern is the full one. For the whole field, the lowest state has every negative-energy pattern full. This is Dirac's sea from chapter 5, arrived at one pattern at a time.

**Rename the two rungs.** Chapter 5 objected to the sea because it asks us to believe in endlessly many electrons that nobody sees. But look at what the theory says about one such pattern. It has two rungs, and all that is ever measured is the energy of a state above the lowest state.

| The rung, in the old names | Energy above the lowest state | The rung, in the new names |
| --- | ---: | --- |
| Full: one lump of energy $-E$ | 0 | No particle here |
| Empty | $+E$ | One particle here, with energy $+E$ |

The right-hand column describes the same two rungs. The lower rung is called "none" and the upper one is called "one". In these names the pattern is an ordinary two-rung ladder. Its lump has a positive energy, and its lowest rung is the empty one.

The step that we first read as removing a negative-energy electron is the step from the lower rung to the upper. In the new names it **adds** a particle with the energy $+E$. That agrees with section 2's rule: this part of $\psi$ turns backwards, and it raises the energy by $E$.

This is chapter 5's sum for the hole, where taking away a negative energy left a positive one. Here it is done for each pattern, and it changes nothing but the names.

*[Figure to come: one two-rung ladder drawn twice, once with the old names and once with the new, with the same step marked on both.]*

**What has been dropped and what hasn't.** In the old names the lowest state of the field has every negative-energy pattern full. In the new names the same state has no particles at all: no electrons and no particles of the new kind. It is the vacuum, and nothing is below it. The theory's statements are now all about counts of particles above the vacuum, each with a positive energy. So the picture of a sea of unseen electrons isn't needed, though the arithmetic that came with it has been kept.

**Why two rungs matter.** A two-rung ladder turned upside down is still a two-rung ladder, so the renaming is allowed. A ladder with no top, turned upside down, has a top and no bottom, and it can't be renamed into anything with a lowest state. So for Dirac's field the second assumption is what stops the fall.

Chapter 5 noted that particles which don't obey the exclusion principle have antiparticles too. Their fields obey a different equation, the Klein–Gordon equation, and for them the energy comes out positive by another route. That is left to [Field Quantization](field-quantization.md), together with the full sum for the energy of Dirac's field.

<details>
<summary>More detail: the energy of the lowest state</summary>

Renaming moves the zero of energy. In the old names the lowest state has the energy $-E$ for every negative-energy pattern, which adds up to an endless negative amount. As for the vacuum of light in chapter 7's section 8, only differences from the lowest state are measured, so we count from it.

</details>

**Made quantum like the rest, the backwards half of $\psi$ brings the fall back. With two rungs to a pattern there is a lowest state, and its rungs can be renamed so that the backwards half adds a particle of positive energy.**

## 5. What the step adds: the positron

Section 4 found that the backwards half of $\psi$ adds a particle with a positive energy. This section finds out which particle.

**Read the particle off its wave.** In $\psi$, each part is a step times a wave. Section 3 found that the wave beside a removing step is the wave function of the particle removed. For an adding step, light shows the rule: in section 2's box, the wave beside the step up is the mirror image of the wave beside the step down. So the wave function of the particle being added is the mirror image of the wave that stands beside its step.

For the backwards half of $\psi$, that wave is a negative-energy solution of Dirac's equation. So the new particle's wave function is the mirror image of a negative-energy solution. Chapter 6's table promised an answer about those solutions, and here is where we end up for a particle at rest:

| Entry of the column | Energy of its solution | Spin of the entry | What it describes |
| --- | --- | --- | --- |
| $\psi_1$ | $+mc^2$ | up | An electron, spin up |
| $\psi_2$ | $+mc^2$ | down | An electron, spin down |
| $\psi_3$ | $-mc^2$ | up | A positron, spin down |
| $\psi_4$ | $-mc^2$ | down | A positron, spin up |

Two steps get there. No chance of finding the particle changes on the way.

**Step one: take the mirror image.** In symbols the mirror image is the [complex conjugate](appendix-math-complex.md#_1-complex-numbers), marked with a star, which has $-i$ wherever the number has $i$. It keeps a number's length, and a chance is a squared length, so it changes no chance.

A wave with momentum $p$ along $z$ and energy $E$ is $e^{i(pz - Et)/\hbar}$. Give it the negative energy $-E$, where $E$ is positive, and it reads $e^{i(pz + Et)/\hbar}$. Conjugating puts a minus sign in front of the whole exponent:

$$\left(e^{i(pz + Et)/\hbar}\right)^* = e^{-i(pz + Et)/\hbar} = e^{i\left((-p)z - Et\right)/\hbar}.$$

Compare the last form with the wave we started from. It has $-p$ where $p$ stood, and its energy is $+E$. The mirror image turns the usual way again, as section 4's positive energy said it should, and its momentum is reversed.

**Step two: reshuffle the column.** Step one isn't enough on its own. Take the particle at rest, with only the third entry filled. After conjugating, its wave turns in time like a wave of energy $+mc^2$. But the filled entry still sits in the lower pair, and the equation gives the lower pair the energy $-mc^2$. The wave and its place in the column disagree, so the conjugate isn't a solution yet.

The repair is to move the entries. A fixed matrix, the same one for every solution, swaps the upper pair with the lower pair. That fixes the particle at rest. For a particle moving in some directions, one more term comes out of the conjugate with the wrong sign, and swapping spin up with spin down inside each pair fixes that one (box). This second swap is why the new particle's spin comes out opposite. The matrix only moves entries and changes some signs, so like the conjugate it changes no chance.

Call the result $\psi_c$, with $c$ for conjugate:

$$\psi_c = (\text{a fixed matrix}) \times \psi^*.$$

**The charge.** Dirac's equation for a free particle doesn't contain the particle's charge at all. The charge $q$ appears only when a magnetic field is present, as in [chapter 6's section 5](dirac-equation.md#_5-the-strength-of-the-magnet), where the field added one piece to the equation with $q$ in it. So to find the charge of $\psi_c$, put a field in and do the two steps to the whole equation (box). Everything comes back as it started except that piece, whose sign has changed. That is the Dirac equation with $-q$ in place of $q$. The electron's charge is $q = -e$, so $\psi_c$ obeys the equation for a particle of charge $+e$. A magnet would bend its path the opposite way to an electron's.

**What the particle is.**

![Two cards side by side. On the left, a negative-energy solution of the electron's equation: energy minus E, momentum p shown as an arrow pointing up, spin up, charge minus e, mass m. On the right, the solution it becomes, a positron: energy plus E, momentum minus p shown as an arrow pointing down, spin down, charge plus e, mass m. Between them each row is marked as reversed, except the mass, which is marked as the same.](./manim/electron-positron-flip.png)

*From the backwards pattern to the particle that its step adds. The energy, the momentum, the spin and the charge are reversed. The mass is the same.*

A particle with the electron's mass, a positive energy and the charge $+e$ is the **positron**, the particle Anderson photographed in chapter 5.

**The same signs as the renaming.** Section 4's renaming gives a rule that is easy to remember. The new particle stands for a missing lump, so whatever that lump had, the particle has minus it. Section 4 used the rule for the energy. It holds for the charge, the momentum and the spin as well, and those are the four reversals in the figure. A pattern with momentum $p$ and spin up that goes from full to empty leaves the field with $p$ less momentum and one spin-up less, which is a positron with momentum $-p$ and spin down.

**A check with the charge.** The field $\psi$ now has two parts, and each changes the total charge.

| Part of $\psi$ | What it does | Change in the total charge |
| --- | --- | ---: |
| Usual-way half | Removes an electron, charge $-e$ | $+e$ |
| Backwards half | Adds a positron, charge $+e$ | $+e$ |

Both parts raise the charge by the same amount. That had to come out this way if charge is to be kept track of at all: had the backwards half added an electron, $\psi$ would raise the charge with one part and lower it with the other. The deeper reason is a symmetry of the equation, which the chapter on quantum electrodynamics takes up.

Light needed no second particle because a photon has no charge. The electric field's value is an ordinary number, an arrow plus its own mirror image, and both parts deal in photons. The value of $\psi$ is an amount plus the mirror image of a different amount, and the different amount belongs to the positron.

<details>
<summary>The calculation: checking the conjugate solution</summary>

**The two steps, written out.** They take the column $(\psi_1, \psi_2, \psi_3, \psi_4)$ to

$$\psi_c = \left(\psi_4^*,\ -\psi_3^*,\ -\psi_2^*,\ \psi_1^*\right).$$

The upper pair and the lower pair have changed places. Inside each pair, up and down have changed places, and the two middle entries have a minus sign. For the particle at rest with only $\psi_3$ filled, $\psi_c$ has only its second entry filled, which is a spin-down entry in the upper pair.

**What the fixed matrix has to repair.** If $\psi$ obeys the Dirac equation, conjugate the whole equation to see what $\psi^*$ obeys. The rate of change in time comes with an $i$, and so does each slope, so those terms change sign. The mass term, $\beta\,mc^2$, has no $i$ and stays as it was. The matrix $\alpha_y$ is built from $\hat Y$, which has an $i$ of its own, and that cancels the sign change of the slope along $y$. So two terms are left with the wrong sign against the others: the mass term and the term with the slope along $y$. The fixed matrix changes the sign of exactly those two.

- It swaps the upper pair with the lower pair. The matrix $\beta$ is $+1$ on the upper pair and $-1$ on the lower, so swapping the pairs does to the mass term what changing the sign of $\beta$ would.
- Inside each pair it swaps spin up with spin down, with a change of sign, and the two pairs get opposite signs. Together these leave $\alpha_x$ and $\alpha_z$ as they were and change the sign of $\alpha_y$. Multiplying the matrices out confirms it, and we leave that out.

**The charge, term by term.** A field enters the equation by replacing $\hat p_x$ with $\hat p_x - qA_x$, which is $-i\hbar\,\partial/\partial x - qA_x$, and likewise for $y$ and $z$. Here $\mathbf A$ is the field of arrows from the box in chapter 6's section 5. Its values are ordinary real numbers, so conjugation turns the $-i$ into $+i$ and leaves $qA_x$ alone:

$$-i\hbar\,\frac{\partial}{\partial x} - qA_x \quad\longrightarrow\quad +i\hbar\,\frac{\partial}{\partial x} - qA_x = -\left(-i\hbar\,\frac{\partial}{\partial x} + qA_x\right).$$

Follow the terms of the equation through both steps.

| Term | After conjugating | After the fixed matrix |
| --- | --- | --- |
| Rate of change in time, $i\hbar\,\partial/\partial t$ | Sign changed | Still changed |
| Momentum along $x$ or $z$, with the field | Sign changed, and $-qA$ has become $+qA$ | No further change |
| Momentum along $y$, with the field | Sign not changed, but $-qA_y$ has become $+qA_y$ | Sign changed |
| Mass, $\beta\,mc^2$ | Sign not changed | Sign changed |

After both steps every term carries the same minus sign. Multiply the whole equation by $-1$, and every sign is as it was at the start, except that $+q\mathbf A$ stands where $-q\mathbf A$ stood. That is the Dirac equation for the charge $-q$.

</details>

**The particle that the backwards half of $\psi$ adds has the electron's mass and the opposite charge: the positron. At rest, chapter 6's four entries describe the electron and the positron, each with two spins.**

## 6. The pair, and the account

**The event, written down.** Section 1's table can now be written in the theory's own terms. Three ladders each move by one step.

| | Before | After | The step |
| --- | --- | --- | --- |
| A pattern of light | 1 | 0 | Down |
| A pattern of electrons | 0 | 1 | Up |
| A pattern of positrons | 0 | 1 | Up |

The light needs at least the energy of the two masses, $2mc^2 = 1.022$ MeV. The nucleus takes up momentum, and its own count doesn't change.

*[Figure to come: the three ladders before and after, with the three steps marked.]*

**The three requirements.** Here is how each of section 1's requirements stands.

1. **Stop the fall.** Given the two assumptions, the field has a lowest state, the vacuum, with no electrons and no positrons, and every particle added to it has a positive energy. The backwards-turning waves are no longer places an electron can be. Two things are owed to [Field Quantization](field-quantization.md): where chapter 7's quantum step comes from, and why an electron's pattern holds no more than one.
2. **Account for what is seen.** The positron is in the theory, with its mass, charge, momentum and spin, and a state with a pair in it can be written down. What is missing is the cause. In this chapter each field goes its own way, and nothing in it makes three ladders step together. That needs a way to join the field of light to the field of the electron, and it is owed to the chapter on quantum electrodynamics.
3. **Keep Dirac's equation.** Done. The patterns of the electron's field are the equation's own solutions, and the spin and the magnet of chapter 6 are untouched.

**What comes next.** Both debts need two things this chapter hasn't given: a way to write the energy of a field, and a way to write how two fields act on each other. The next chapter starts on them.

**A pair made from light is one step down on a ladder of light and one step up each on a ladder of electrons and a ladder of positrons. The fall is stopped and the positron is accounted for. What causes the three steps is still owed.**

## Where this comes back

- **[Action and Lagrangians](./qft-action.md)**, the next chapter, starts on how to write the energy of a field.
- **[Field Quantization](./field-quantization.md)** gives the rule behind chapter 7's quantum step, says why an electron's pattern holds no more than one, and works out the energy of Dirac's field.
- **[QED](./qed.md)** joins the field of light to the field of the electron, which is what makes a pair.

---

Previous: [Fields and Quanta](./qft.md)

Next: [Action and Lagrangians](./qft-action.md)

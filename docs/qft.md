# Quantum Field Theory: Fields and Quanta

Chapter 5 ended on an event that no wave function can describe. A packet of light turns into an electron and a positron, so the number of particles changes.

This chapter and the next answer it with one idea. **A particle is a quantum of a mode of a field.** A mode is one of the field's regular waves, and a quantum is one step of that wave's energy. Steps come in whole numbers, so particles do, and their number changes when a mode gains or loses a step. This chapter reaches that statement for light, where the particle is the photon. The next chapter, [The Electron's Field](electron-field.md), does the same for the electron and comes back to chapter 6's negative-energy wave functions.

Here is where this chapter ends up:

| | A wave function | A quantum field |
| --- | --- | --- |
| What a particle is | Something with a position, described by its wave function | A quantum of a mode of the field |
| What the state holds | An amplitude for each place the particles could be | An amplitude for each set of counts, one count for each mode |
| The number of particles | Fixed from the start | Can change |

## 1. The puzzle left open: a pair out of light

**The event.** In 1933 Patrick Blackett and Giuseppe Occhialini photographed electrons and positrons appearing together in pairs. Each pair was made by a packet of light that passed close to an atom's nucleus and vanished. Chapter 5 met this event in its section 9.

| | Packets of light | Electrons | Positrons |
| --- | --- | --- | --- |
| Before | 1 | 0 | 0 |
| After | 0 | 1 | 1 |

The same nucleus is there before and after, pushed a little. It takes up the part of the light's momentum that the pair doesn't carry away.

*[Figure to come: the event before and after, with the three counts under each picture.]*

**Why a wave function can't describe it.** A wave function $\psi(x)$ gives an amplitude for each position of a set number of particles. Whoever writes it down has already fixed that number, and nothing in $\psi$ can say that there are now two particles where there were none.

**The plan.** One thing in these chapters already counts in whole numbers. Chapter 3's oscillator, the weight on a spring, has the energies $\hbar\omega(n + \tfrac12)$, and its whole number $n$ counts quanta. Chapter 5 said what to do with it: treat each wave of a field as an oscillator, and let its $n$ count particles. So we look for oscillators in light, make them quantum, and count their quanta. That is enough to write the "Packets of light" column of the table. The other two columns belong to the next chapter. What causes the event is not in either chapter.

**A packet of light can become an electron and a positron. A wave function fixes the number of particles from the start, so it can't describe that.**

## 2. A classical field and its modes

Light, before quantum mechanics, is a wave in a field, so the search starts with what a field is. Sections 2 to 4 contain no quantum mechanics, which means no probability amplitudes and no chances.

**A value at every point.** A **field** is a quantity that has a value at every point of space and at every moment. We write it $\phi(x, t)$. The height of a stretched string above its resting line is a field along the string, and it is the example we use for pictures.

The **electric field** is the one this chapter is about. Put a charged particle at some point and it feels a push. The electric field at that point is the strength and the direction of the push on a standard charge held still there.

**A field is not a wave function.** Both are functions of position, and both have waves, but they are different things.

| | A wave function $\psi(x)$ | A classical field $\phi(x, t)$ |
| --- | --- | --- |
| What its value at a point is | A complex number, the amplitude for finding a particle there | A real quantity that is present there, such as a height or a push on a charge |
| What an instrument can measure | Only chances, which are squared lengths of amplitudes | The value itself |

Chapter 5 said that the electron's $\psi$ would itself be treated as a field, and the next chapter does that. Light comes first because its field was never a wave function. Instruments measure it directly, so the step from a field to its quanta can be seen on its own.

**The values change, and neighbours are tied together.** On the string, the heights at one moment make a profile, and a moment later the profile is different. The heights don't change freely. A point of the string can't move without pulling on the points beside it, so a change in one place passes to the next place, and the profile moves along. A profile that moves along in this way is a wave.

The electric field behaves the same way. A change in its value at one point brings about changes at the points around it. Light is such a wave, in the electric field and the magnetic field together. We follow the electric field, because it is the one that can be pictured as a push.

**A mode.** One kind of wave is more regular than all the others. Every point goes up and down by the same amount and at the same rate, and each point does so a little later than the point before it:

$$\phi(x, t) = A\cos(kx - \omega t + \theta).$$

Physicists call such a wave a **mode** of the field.

![A wavy string drawn at one moment and, more faintly, a moment later, shifted to the right. Three points on it are marked, a quarter of a wavelength apart, each with a bar showing that it moves between the same highest and lowest height. Below, three curves show the heights of the three points as time passes: the same curve three times, each shifted a quarter of a swing later than the one before.](./manim/mode-on-string.png)

*One mode, seen two ways. Above, the whole string at one moment. Below, three of its points over time. Each point makes the same swing, and a point further along makes it later.*

| Symbol | Name | What it says |
| --- | --- | --- |
| $A$ | The **amplitude of the wave** | How far each point swings |
| $k$ | The wave number | The wave repeats every wavelength $\lambda = 2\pi/k$ |
| $\omega$ | The angular frequency | Each point makes $f = \omega/2\pi$ swings a second |
| $\theta$ | The phase | Where the crests are at the moment $t = 0$ |

The crests move along at the speed $\omega/k$, which is $f\lambda$. For light that speed is $c$. Light of one pure colour going in one direction is a mode of the electric field, and its frequency sets its colour.

The word "amplitude" needs care. Here it has its everyday meaning, the height of a wave. That is a different thing from chapter 2a's amplitude, whose squared length is a chance. From here on, "amplitude of the wave" means the first, and "amplitude" alone means the second.

**Many modes at once.** Most waves aren't modes. Pluck a string once and a bump runs each way along it, with no evenly spaced crests. But the bump is a sum of modes of many wavelengths, as chapter 2b built a bump out of waves of many wavelengths. Any motion of the field is such a sum, with an amplitude of the wave and a phase for each mode.

Take an ideal string, with no friction, the same tension and weight everywhere and swings that stay small. On it the amplitude of the wave and the phase of every mode stay constant, which means the modes don't act on one another. The electric field in empty space behaves the same way, as long as the electron's field is left out. A single point has no frequency of its own, because many modes pass through it at once, but each mode can be followed on its own.

*[Figure to come: two modes of different wavelength, and the profile their sum makes.]*

**A classical field has a real, measurable value at every point. Its motion is a sum of modes, each a wave with one wavelength and one frequency, and the modes move independently of one another.**

## 3. Numbering the modes: a box with joined ends

**Which modes there are.** To give a count for each mode later, we have to say which modes there are. In open space a mode can have any wave number $k$ at all and can travel in any direction, so there is no first mode, second mode and third mode. We need a way to number them.

**The box.** Mark off a stretch of empty space of length $L$, and imagine its two ends joined, so that a wave leaving at one end comes back in at the other. Nobody claims that space is like this. It is a way of counting. We keep to one direction.

A wave in the box has to agree with itself where the ends join. If a whole number of wavelengths fits into $L$, it does. If not, the wave coming back in doesn't match the wave setting out, and there is no such mode.

![Two closed paths, each drawn as a circle with a wave along it. On the left, six wavelengths fit round the circle, and the wave closes on itself at the starting mark. On the right, six and a half wavelengths go round: the first trip and the second trip are both drawn, and every crest of the second lies on a trough of the first.](./manim/box-modes.png)

*The box with its ends joined, drawn as a circle. On the left the wave fits and agrees with itself at the join. On the right it doesn't fit: the wave coming back in is the opposite of the wave setting out.*

So the condition is that $L$ holds a whole number $j$ of wavelengths:

$$L = j\lambda, \qquad\text{so}\qquad k = \pm\frac{2\pi j}{L} \quad\text{and}\quad f = \frac{c}{\lambda} = \frac{jc}{L}, \qquad j = 1, 2, 3, \ldots$$

The sign of $k$ gives the direction of travel, so each $j$ gives two modes. The length of the box fixes the list of frequencies, and they are evenly spaced. We label a mode by its wave number $k$.

**The box and open space.** The pair in section 1 was made in open space, where every wave number is allowed. A large box can replace it, because an experiment too short for light to reach the join can't tell the two apart. The box never has to be endless. It only has to be longer than the distance light travels during the experiment. This is a physical argument and not a mathematical proof, and the detail below gives it in full.

<details>
<summary>More detail: why a large box is as good as open space</summary>

**The argument.** Take a box one kilometre long. Send out a short flash of light from its middle and watch it for a millionth of a second. Light covers 300 metres in that time, so the flash never reaches the place where the ends join. Nothing the flash does can show that they are joined. In the quantum theory the lowest state of the field also depends a little on $L$, but that effect shrinks as the box grows and soon lies far below anything measurable. So for any experiment there is a box large enough to give the same results as open space.

A larger box also has its modes closer together. Neighbouring modes differ in wave number by $2\pi/L$, which shrinks as the box grows, so a large enough box allows wave numbers as close to any value as we like.

**What it leaves out.** The argument covers every experiment of limited length, which is every experiment anyone can do. A proof would have to show that every quantity the theory calculates settles to a fixed value as $L$ grows, and the argument doesn't do that.

**Open space with no box.** Mathematicians have also built the quantum theory of this chapter directly in open space, with no box and no numbered modes, and it gives the same results. That construction is rigorous for fields whose modes don't act on one another, which is every field in this chapter.

**What the box here leaves aside.** It has one direction, and open space has three. Light also has two polarizations, the two sideways directions in which its electric field can point, and we follow one.

</details>

**On a stretch of space of length $L$ with its ends joined, the only modes of light have $k = \pm 2\pi j/L$ and $f = jc/L$ for a whole number $j$, so the modes come numbered. A large enough box can't be told from open space.**

## 4. The field's oscillators

Chapter 3 made the oscillator quantum and got a ladder whose rungs count quanta. To do the same to the field, we first have to find its oscillators, in the sense chapter 3 needs: each has a position and a momentum, and its energy is a part from motion plus a stored part.

Two words need keeping apart. A **mode**, as in section 2, is a wave that travels. A **shape** is a wave that swings in place without travelling. We look for the oscillators in the shapes, because the size of a shape is a position we can point at. Each wavelength has two independent shapes, $\cos kx$ and $\sin kx$, and every other shape of that wavelength is a mix of the two. Section 6 comes back to the travelling modes.

**One shape, swinging in place.** Add a wave of one wavelength travelling right to the same wave travelling left, and the crests of the two cancel their travel:

$$\phi(x, t) = q(t)\cos kx.$$

The shape $\cos kx$ stays where it is and its size $q$ swings up and down at the mode's frequency $\omega$. So $q$ says how much of the shape the field has at the time $t$.

![Three drawings side by side. On the left, a string with the shape cos kx drawn at three moments, its size swinging between two dashed lines while the crests stay in place, with the size q marked. In the middle, a weight hanging on a spring, moving up and down between the same two dashed lines. On the right, a circle with an arrow from its centre to its edge, and a curved arrow showing that it turns.](./manim/shape-is-oscillator.png)

*The size $q$ of one shape swings as a weight on a spring does, and one turning arrow describes it, as in chapter 3.*

**Its energy is a spring's energy.** On a string, energy comes in two forms. A moving string has energy of motion, which goes as the square of how fast $q$ is changing. A bent string has stored energy, which goes as the square of $q$. Write $p$ for the rate of change of $q$, and measure $q$ on a scale chosen so that the energy of motion is $\tfrac12 p^2$, as it would be for a weight of mass 1. The shape swings at $\omega$, and its energy stays fixed while it swings, so the stored part has to be $\tfrac12\omega^2 q^2$:

$$\text{energy} = \tfrac12 p^2 + \tfrac12\omega^2 q^2.$$

| | Weight on a spring | One shape of the field |
| --- | --- | --- |
| Position | Where the weight is | $q$, how much of the shape the field has |
| Momentum | The mass times how fast the position is changing | $p$, how fast $q$ is changing |
| Energy of motion | Goes as the momentum squared | $\tfrac12 p^2$ |
| Stored energy | Goes as the position squared | $\tfrac12\omega^2 q^2$ |

Chapter 1's Hamilton's equations, with this energy, give $dp/dt = -\omega^2 q$, the pull back towards zero, and so reproduce the swing. That makes $q$ and $p$ a position and a momentum in chapter 1's sense.

For light, with $q$ taken from the electric field, the stored part is the energy of the electric field and the part from motion is the energy of the magnetic field. We take this from Maxwell's theory and don't write out its equations.

So a classical field already has a position and a momentum, one pair for each shape. Classically nothing stops both from having exact values.

**The arrow.** Chapter 3 put the oscillator's position and momentum together as one arrow in the complex plane, which keeps its length and turns steadily, once for every swing. Each shape gets such an arrow, as the figure above shows. Its length is the amplitude of the wave, and the shape's energy goes as the square of that length.

**Each shape of a classical field is an oscillator: its size $q$ is a position, the rate of change of $q$ is a momentum, and its energy is a spring's energy. Each wavelength has two independent shapes, each with its own arrow.**

## 5. The assumption: a shape is a quantum oscillator

Up to here everything was classical. The quantum part starts with a step that the earlier chapters don't justify.

**What made the oscillator quantum.** Chapter 3's oscillator was a weight on a spring. It became quantum for one reason, chapter 2b's rule that a particle's position and momentum don't commute:

$$\hat x\hat p - \hat p\hat x = i\hbar.$$

From that rule chapter 3 built the operators $\hat a$ and $\hat a^\dagger$ out of the arrow, found $\hat a\hat a^\dagger - \hat a^\dagger\hat a = 1$, and got the ladder.

**The gap.** A shape of the electric field is an oscillator in section 4's sense, but it contains no particle. Its $q$ and $p$ are the size of a shape and a rate of change, not the position and momentum of anything, so chapter 2b's rule says nothing about them. Showing that a shape moves as a spring does is not enough to make it quantum.

**The assumption.** We assume that the rule holds for each shape's pair as it did for the particle's, with the same $\hbar$:

$$\hat q\hat p - \hat p\hat q = i\hbar.$$

$\hbar$ is an energy times a time, so $q$ and $p$ have to be measured on scales whose product has those units, and section 4's choice of scale gives that. The assumption has two more parts, which chapter 2b took for a particle in the same way. Different shapes are separate variables, so their operators commute. And the field's energy operator is the sum over the shapes of section 4's formula, with $\hat q$ and $\hat p$ in place of $q$ and $p$, and it sets how things change in time, as chapter 2b's energy operator did.

In chapter 2b's terms, $\hat q$ and $\hat p$ are operators, each with its own eigenstates, and no state is an eigenstate of both. In a state where the size of a shape is exact, its rate of change is completely undecided, and the other way round.

Nothing in chapters 2b and 3 proves this. It is a new assumption about fields. It holds in the same form for fields like light's, such as the vibrations of a crystal. The electron's field has a different rule, which is the next chapter's subject.

**The evidence.** The first piece of evidence tests the rule most directly. The others test what follows from it.

| Evidence | What it tests |
| --- | --- |
| The two parts of a light beam's arrow, measured directly | The rule's nearest consequence: each part shows noise even with no light sent in |
| The glow of a hot cavity, and single packets of light | That a mode's energy comes in steps of $hf$ |
| The vibrations of a crystal | That the rule comes out where particles lie underneath |

<details>
<summary>More detail: the evidence for the assumption</summary>

**The pair measured directly.** Instruments can measure either part of a light beam's arrow, which play the parts of $q$ and $p$. They find noise in each even with no light sent in, of the size the rule predicts. In "squeezed" light, physicists make one part sharper than that, and the other becomes less sharp by at least the factor the rule requires. The detectors that found gravitational waves use squeezed light.

**The glow of a hot cavity.** The light inside a hot cavity has a measured spread of colours that classical physics can't give. In 1900 Max Planck matched it by letting the matter in the walls take up energy only in steps of $hf$. In 1910 Peter Debye got the same law by giving the steps to each mode of the light itself.

**Single packets.** Send one packet of light at a half-silvered mirror, and detectors never find it on both sides. A classical wave would split.

**A crystal.** A crystal is atoms joined by bonds that act as springs, and atoms obey chapter 2b's rule. Changing variables from the atoms to the crystal's shapes gives a quantum oscillator for each shape, with nothing assumed. The way solids take up heat confirms it. This doesn't prove the assumption for light, which has no atoms underneath, but it shows that the assumption is what comes out wherever it can be derived.

</details>

**A shape of the electric field has no particle in it, so chapter 2b's rule doesn't cover its $q$ and $p$. We assume the same rule for them. Measurements of light support the assumption.**

## 6. Quanta

**Operators for the shapes.** With section 5's rule, chapter 3's construction works on each shape. It turns the shape's arrow into a step-down operator and the arrow's conjugate into a step-up operator, and each shape gets chapter 3's ladder.

**Which oscillators to count.** Before counting quanta we have to choose which oscillators to count, because the shapes are not the only choice. The two shapes of one wavelength can be regrouped into two travelling modes, one going each way. When the $\sin kx$ shape swings a quarter of a swing behind the $\cos kx$ shape, their sum is a wave travelling to the right, as the figure shows. A quarter of a swing ahead gives a wave travelling to the left. Any motion of the two shapes is a rightward wave plus a leftward wave, so the two travelling modes describe exactly what the two shapes describe. They are the same two oscillators described along different axes, in the way the $x$ and $y$ axes of a plane can be turned by 45° without changing the plane.

![Three rows, one for each of three moments, each showing the cos kx shape plus the sin kx shape equals their sum. At the start the cos kx shape has full size and the sin kx shape none. An eighth of a swing later both have 0.71 of the full size. A quarter of a swing later the cos kx shape has none and the sin kx shape full size. In the sum, which keeps its full size in every row, a marked crest moves to the right.](./manim/two-shapes-travelling.png)

*Each shape swings in place, the $\sin kx$ shape a quarter of a swing behind the $\cos kx$ shape. Their sum is a wave travelling to the right.*

The two choices give the same energy and predict the same measurements, but they differ in what a single quantum is. A quantum of the $\cos kx$ shape is a superposition of a quantum travelling right and a quantum travelling left. Measure which way it travels and you find one direction or the other, each half the time, so its direction is undecided. A quantum of a travelling mode goes one way only. Section 7 asks of a particle that it carries a momentum, and a momentum has a direction, so from here on we count the quanta of the travelling modes. The shapes are where the position and momentum can be pictured, which is why section 5 made its assumption there. The travelling modes are where the quanta move.

**A travelling mode's arrow.** One complex number describes a travelling mode, $a = A\,e^{i\theta}$:

$$\phi(x, t) = \tfrac12\left(a\,e^{i(kx - \omega t)} + a^*\,e^{-i(kx - \omega t)}\right) = A\cos(kx - \omega t + \theta).$$

The second term is the [complex conjugate](appendix-math-complex.md#_1-complex-numbers) of the first, so the sum is real, as a value that an instrument reads has to be. The length of $a$ is the amplitude of the wave, its angle is the phase, and the energy of the mode is proportional to $\lvert a\rvert^2$. The mode's operators are made of the two shapes' operators, and they obey the same rule (detail below). The arrow $a$ of each mode, rescaled, becomes an operator, and its conjugate becomes another:

$$a \;\to\; \hat a, \qquad a^* \;\to\; \hat a^\dagger, \qquad \hat a\hat a^\dagger - \hat a^\dagger\hat a = 1.$$

<details>
<summary>The calculation: from two shapes to two travelling modes</summary>

Write the field as the two shapes with their sizes, $\phi = q_c\cos kx + q_s\sin kx$. A wave travelling to the right is

$$A\cos(kx - \omega t + \theta) = A\cos(\theta - \omega t)\cos kx - A\sin(\theta - \omega t)\sin kx,$$

so $q_c = A\cos(\theta - \omega t)$ and $q_s = -A\sin(\theta - \omega t)$. Their rates of change are $p_c = \omega A\sin(\theta - \omega t)$ and $p_s = \omega A\cos(\theta - \omega t)$.

Chapter 3's arrow for the $\cos kx$ shape is proportional to $\omega q_c + ip_c = \omega A\,e^{i\theta}e^{-i\omega t}$, which is $\omega a\,e^{-i\omega t}$: a fixed length, turning clockwise. The arrow for the $\sin kx$ shape, $\omega q_s + ip_s$, comes out as $i$ times the first, which is the same arrow turned a quarter of a turn anticlockwise. The arrows turn clockwise, so the $\sin kx$ shape is a quarter of a swing behind the $\cos kx$ shape. For a wave travelling to the left the arrow is $-i$ times the first, and the $\sin kx$ shape is a quarter of a swing ahead. Any motion of the two shapes is a rightward wave plus a leftward wave, each with its own arrow.

Chapter 3's construction gives the $\cos kx$ shape the operators $\hat a_c$ and $\hat a_c^\dagger$, and the $\sin kx$ shape $\hat a_s$ and $\hat a_s^\dagger$, each pair with $\hat a\hat a^\dagger - \hat a^\dagger\hat a = 1$. Operators of the two shapes commute. Above, a rightward wave has the $\sin kx$ arrow equal to $i$ times the $\cos kx$ arrow, and a leftward wave $-i$ times it. The operators of the two travelling modes, $\hat a_+$ for the one with $k$ positive and $\hat a_-$ for the one with $k$ negative, are

$$\hat a_+ = \frac{\hat a_c - i\hat a_s}{\sqrt2}, \qquad \hat a_- = \frac{\hat a_c + i\hat a_s}{\sqrt2}.$$

Multiply out, and use the rule for each shape with the fact that the two shapes commute. Then $\hat a_+\hat a_+^\dagger - \hat a_+^\dagger\hat a_+ = 1$, the same for $\hat a_-$, and every operator of one travelling mode commutes with those of the other. The energy of the two shapes together is $\hbar\omega(\hat a_+^\dagger\hat a_+ + \hat a_-^\dagger\hat a_- + 1)$, the energy of two oscillators. So the travelling modes are oscillators exactly as the shapes are.

</details>

**The ladder.** One mode then has chapter 3's ladder of energies:

$$E_n = \hbar\omega\left(n + \tfrac12\right) = hf\left(n + \tfrac12\right), \qquad n = 0, 1, 2, \ldots$$

The state with the energy $E_n$ is written $\lvert n\rangle$, and it is rung $n$ of the ladder. The operator $\hat a$ takes the mode down one rung, and $\hat a^\dagger$ takes it up one. There is a lowest rung, $n = 0$, and no highest one.

![Five evenly spaced energy levels, with raising and lowering arrows between neighbours.](./manim/oscillator-ladder.png)

*Chapter 3's ladder, now for one mode of a field. Every step is $hf$ for that mode's frequency.*

**Quanta.** Every step on the ladder is the same, $hf$, so $n$ counts how many equal amounts of energy the mode holds above its lowest rung. Chapter 3 called one such amount a **quantum**, with the plural **quanta**. For green light, with $f = 5.6\times10^{14}$ swings each second, one quantum is

$$hf = 6.63\times10^{-34} \times 5.6\times10^{14} = 3.7\times10^{-19}\ \text{J}.$$

**What a higher rung means.** Nothing sits on a rung. The mode itself is on rung $n$, and going up changes one thing, the amount of energy. The wavelength, the frequency and the direction of travel are the same on every rung, because they belong to the mode. The formula $E = hf$ gives the energy of one quantum, and the mode holds $n$ of them. So light can carry more energy in two different ways.

| | What changes | In everyday terms |
| --- | --- | --- |
| The same mode goes up its ladder | $n$ | The same colour, brighter |
| A mode of higher frequency | $f$, and so the size of each step | A bluer colour, with more energy in each quantum |

Brighter light of one colour is also a taller wave. For a wave that can be watched, the energy goes as $A^2$, so four times the quanta on average give twice the amplitude of the wave. Section 9 says which states can be watched.

The $n$ here is not section 3's $j$. The box allows only certain wave numbers, and $j$ numbers them, which is a fact about the box. A mode's energy comes in quanta, counted by $n$, and that comes from section 5's assumption and holds for a mode of any wavelength anywhere.

**The two shapes of a wavelength regroup into two travelling modes, and we count those, because each of their quanta goes one way. Each travelling mode of light is a quantum oscillator. Its energy comes in quanta of $hf$, counted by $n$, and more quanta mean more energy at the same frequency.**

## 7. What a particle is, in a field theory

**A change of meaning.** Since chapter 1 a particle has been a small thing with a position. Field theory gives the word a new meaning: a **particle** is a quantum of a mode of a field. This is a definition and not something to prove. What we can check is whether it agrees with what the earlier chapters asked of a particle. We check it for light.

**The energy and momentum of a quantum of light.** Take one mode of light. One quantum has the energy $hf$. A classical light wave also pushes on whatever absorbs it. Maxwell's theory of light says that a wave delivering the energy $E$ delivers the momentum $E/c$, and experiments around 1900 measured the push. We take it that each step of $hf$ in the mode's energy carries a step of $hf/c$ in its momentum, as a whole wave does. Chapter 2a's X-rays bouncing off electrons agree with it. The crests move at $c$, so $f\lambda = c$, and the photon's momentum (not section 4's $p$) is

$$E = hf = \hbar\omega, \qquad p = \frac{hf}{c} = \frac{h}{\lambda} = \hbar k.$$

For green light that is a momentum of $1.2\times10^{-27}$ kg·m/s for each quantum (detail below).

**The check.** The earlier chapters asked four things of a particle.

| What a particle has | A quantum of light |
| --- | --- |
| It is counted in whole numbers | Yes, $n = 0, 1, 2, \ldots$ |
| Its energy and momentum fit chapter 4's rule $E^2 - (pc)^2 = (mc^2)^2$ with one mass $m$, whatever its momentum | Yes. $E = \lvert p\rvert c$ for every mode, whichever way it travels, which is the rule with no mass |
| It comes whole | Yes. A measurement of a mode's energy finds a whole number of quanta, and a packet sent at a half-silvered mirror is never found on both sides |
| It has a wave function, which says where it is likely to be found | Left to the next chapter |

Chapter 3's molecule also had a ladder, so its vibration comes in quanta too, but its quantum fails the second row. A particle has a range of possible momenta, with energies that fit the rule for one mass. The bond is a single oscillator with no wave number, so its quantum has no momentum of its own and can't travel. It has an energy and is counted in whole numbers, and it is not a particle.

The quantum of light passes the first three rows. It is chapter 2a's packet of light, and its name is the **photon**.

<details>
<summary>The numbers: green light, and light that can make a pair</summary>

| | How it is found | Value |
| --- | --- | --- |
| Green light, wavelength | $\lambda = c/f = 3.0\times10^{8} / 5.6\times10^{14}$ | $5.4\times10^{-7}$ m |
| Green light, momentum of one quantum | $h/\lambda = 6.63\times10^{-34} / 5.4\times10^{-7}$ | $1.2\times10^{-27}$ kg·m/s |
| Light that can make a pair, energy of one quantum | At least $2mc^2$ for the electron's mass, which chapter 5 gave as 1.022 MeV | $1.64\times10^{-13}$ J |
| Light that can make a pair, frequency | $f = E/h$ | $2.5\times10^{20}$ a second, about 440,000 times green light's |

</details>

**What the new meaning leaves out.** A photon is not a small thing with a path. It is one quantum of energy and momentum in a mode of the electric and magnetic field. A photon in a single mode has a definite momentum, and like chapter 2b's wave of definite momentum it is spread along the whole wave.

*[Figure to come: one mode of light with its ladder, and one photon labelled with $hf$ and $\hbar k$.]*

**In a field theory a particle is a quantum of a mode of a field. A quantum of light has the energy $hf$ and the momentum $\hbar k$, which fit chapter 4's rule for a particle with no mass. It is the photon.**

## 8. The whole field: a count that can change

If a particle is a quantum of a mode, the number of particles changes whenever a mode goes up or down its ladder. To write that down we need all the modes together.

**Many modes.** The modes of section 3's box have different wavelengths and so different frequencies, and each has its own ladder with its own size of step. Section 5's assumption already treats different shapes as separate variables, so each mode's $\hat a$ and $\hat a^\dagger$ commute with every other mode's, and the energies of the modes add.

**The state.** One mode's states of definite energy were $\lvert n\rangle$. For the whole field we give one count for each mode, in a fixed order of the modes:

$$\lvert n_1, n_2, n_3, \ldots\rangle.$$

For an example, pick out three modes, with wave numbers $k_1$, $k_2$ and $k_3$, and ignore the rest. Then $\lvert 2, 0, 1\rangle$ says the first is on its rung 2, the second on rung 0 and the third on rung 1, which is two photons in the first mode, none in the second and one in the third. Its energy is $2hf_1 + hf_3$ above the lowest state, where $f_1$ and $f_3$ are the frequencies of those modes. The length $L$ of the box fixes their values, and nothing that follows depends on what they are.

*[Figure to come: a row of ladders with different steps, one rung marked on each, and the state written beside it.]*

As chapter 2a's spin state had an amplitude for up and one for down, the field can be in a superposition of states with different counts, with an amplitude on each. The state $0.8\,\lvert 1, 0, 0\rangle + 0.6\,\lvert 0, 1, 0\rangle$ holds one photon for certain, with a 64% chance of finding it in the first mode and a 36% chance of finding it in the second.

**The vacuum.** The state $\lvert 0, 0, 0, \ldots\rangle$ has no photons at all. Physicists call it the **vacuum**. Every mode is on its lowest rung, so the vacuum is the lowest state the field has.

<details>
<summary>More detail: the energy of the vacuum</summary>

Each mode's lowest rung has the energy $\tfrac12 hf$, not zero. A field has endlessly many modes, so adding up their lowest rungs gives an endless amount. As long as gravity is left out, experiments measure only differences of energy, and every state has this same amount in it. So we count energies from the vacuum and leave it out.

</details>

**The count can change.** Each operator changes one mode's count by one, and leaves the other counts alone, because it commutes with the other modes' operators. Here $\hat a_1$ and $\hat a_1^\dagger$ are the operators of the example's first mode, the one with wave number $k_1$.

| Operator | Acting on | Gives | What happened |
| --- | --- | --- | --- |
| $\hat a_1$ | $\lvert 1, 0, 0\rangle$ | $\lvert 0, 0, 0\rangle$ | One photon fewer |
| $\hat a_1^\dagger$ | $\lvert 1, 0, 0\rangle$ | A multiple of $\lvert 2, 0, 0\rangle$ | One photon more |
| $\hat a_1$ | $\lvert 0, 1, 0\rangle$ | The number $0$, which is no state at all | The first mode had no photon to remove |

**The light of the pair.** Section 1's table says that one packet of light becomes none. The packet is a photon, and with the photon in a single mode the first row above is that column of the table: $\lvert 1, 0, 0\rangle$ before, the vacuum after, and $\hat a_1$ between them. A wave function had no way to say "one photon fewer". Here the state before and the state after both exist, and one operator takes the first to the second. What makes the change happen is not in this chapter.

*[Figure to come: three ladders, with the first mode going down one rung and the state changing from |1, 0, 0⟩ to |0, 0, 0⟩.]*

**The state of the field gives a count for each mode, or a superposition of such counts, and the vacuum has every count at zero. Each mode's $\hat a$ and $\hat a^\dagger$ lower and raise its count by one, which writes the "Packets of light" column of section 1's table.**

## 9. Counting the quanta or measuring the field

The field now has two things to ask of it: how many quanta a mode holds, and what the field's value is. They are different questions, and no state answers both exactly.

**The field is now an operator.** Section 2 said the field is a sum of modes, and section 6 gave each mode an arrow $a_k$. Written out, the classical field is

$$\phi(x, t) = \sum_k \tfrac12\left(a_k\,e^{i(kx - \omega_k t)} + a_k^*\,e^{-i(kx - \omega_k t)}\right),$$

with $k$ positive for the rightward modes and negative for the leftward ones, and $\omega_k = c\lvert k\rvert$. Section 6 turned each arrow into an operator, so the field becomes

$$\hat\phi(x, t) \;\propto\; \sum_k\left(\hat a_k\,e^{i(kx - \omega_k t)} + \hat a_k^\dagger\,e^{-i(kx - \omega_k t)}\right).$$

Each term also carries a factor that depends on the mode's frequency, which we leave out. The operator carries the time $t$, and that needs a word. Chapter 2b put the change in time on the state, which moved while its operators stayed fixed. Here the same change, set by the same energy operator, is put on the field operator instead, and the state stays fixed. Both ways give the same averages: chapter 3's detail on how the quantum spring moves showed that the average of $\hat a$ turns as $e^{-i\omega t}$ in any state, which is the turning written into each term here.

So the value of the field at a point is no longer a number. The operator $\hat\phi(x, t)$ stands for "the field at the place $x$ at the time $t$". An instrument that measures the field there, in practice over a small region, still reads a real number, and the state decides the chances of each reading.

<details>
<summary>More detail: the operator and the state, in three chapters</summary>

| | The operator | The state |
| --- | --- | --- |
| Chapter 2b, a particle | Position $\hat x$ | A wave function $\psi(x)$, an amplitude for each position |
| Chapter 3, an oscillator | Position $\hat x$, made of $\hat a$ and $\hat a^\dagger$ | An amplitude for each rung $\lvert n\rangle$ |
| A field | The field $\hat\phi(x, t)$, made of every mode's $\hat a$ and $\hat a^\dagger$ | An amplitude for each set of counts $\lvert n_1, n_2, \ldots\rangle$ |

The $x$ in $\hat\phi(x, t)$ says at which point the field is measured. The state has no $x$ in it.

</details>

**An exact count has no exact field value.** Every term of the field operator changes a mode's count by one. Acting on a state with exactly $n$ quanta in a mode, it gives a mix of $n - 1$ and $n + 1$, or only $1$ when $n$ is $0$. So no rung is an eigenstate of the field. In a state with an exact count, each reading of the field is a real number, but the readings scatter, and their average is zero.

| State of one mode | Number of quanta | The field |
| --- | --- | --- |
| A rung $\lvert n\rangle$, the vacuum included | Exactly $n$ | Readings scatter above and below zero, and their average is zero |
| Chapter 3's swinging state, as in laser light | Spread around an average | The average of the readings follows a wave $A\cos(kx - \omega t + \theta)$ |

The vacuum's scatter is the noise "with no light sent in" that section 5 gave as evidence. The second row is section 2's classical wave, which turns out to be a state with no exact number of photons.

**Two kinds of wave.** Light has shown physicists two sides: chapter 2a's packets, counted one at a time, and section 2's wave. The field has both. Count the quanta and the answers are whole numbers, which is the particle side. A state that answers that sharply gives a spread of answers for the field, and the other way round, as chapter 2a's spin did for two magnets at right angles. But there are two different waves on the wave side.

- **The field's own wave.** Measure the field many times in the same state, and the average of the readings follows a wave that swings in space and time. Each single reading is one number. A swing that stands out from the scatter needs many quanta in one mode.
- **The wave of where a quantum is found.** Send light one photon at a time through two slits, and the detections build up stripes, as electrons did in chapter 2a. In a one-photon state the field's average is zero everywhere, so these stripes don't come from the field's own wave. A photon in a single mode would land anywhere with the same chance. The stripes come from the photon being spread over several modes, with an amplitude on each, as in section 8's superposition. The next chapter shows how this kind of wave arises from a field.

**Why we see light as a wave and not the electron.** A mode of light has a ladder with no top, so it can hold enough quanta for its field to swing visibly, and physicists knew light as a wave long before anyone counted its quanta. An electron's mode holds none or one, which is chapter 5's exclusion principle seen from the field, and the next chapter gives a second reason. So the electron's field never has its own wave to see. Electrons show only the second kind of wave, the one built up from where each electron is found, whether they come one at a time or in a beam.

**A state with an exact number of quanta in a mode has no exact field value, and the vacuum's field still scatters. A wave that can be watched has no exact number of photons and needs many quanta in one mode, which light allows and the electron's field doesn't.**

## 10. What was assumed, and what is still open

The photon of section 1 is a quantum of a mode of the electric field, and its disappearance is one step down that mode's ladder. That result rests on section 5's assumption and on a few things taken from elsewhere.

**What the chapter assumed.**

1. From Maxwell's theory of light: light is a wave in the electric and magnetic field, and every wavelength travels at $c$. A shape's energy has section 4's form. Light of energy $E$ carries the momentum $E/c$, and we took that to hold step by step, $hf/c$ for each quantum. While the electron's field is left out, the modes don't act on one another.
2. From mathematics: any motion of the field in the box is a sum of its modes.
3. The stretch of space with joined ends, which a physical argument lets us use in place of open space. We kept to one direction and one polarization.
4. The quantum assumption of section 5. Each shape's $q$ and $p$ obey the rule of a particle's position and momentum, the operators of different shapes commute, and the field's energy operator is the sum of the shapes' energies and sets how things change in time. We also counted energies from the vacuum.
5. A definition: a particle is a quantum of a mode of a field. That the quantum of light is chapter 2a's packet rests on experiment.

**What is still open.** One column of section 1's table is done, and two are left. The electron and the positron need a field of their own, which is the next chapter's subject, and that chapter also finds where the wave function went. Nothing here makes a count change. The operators can write the change, but no mode in this chapter affects another, so a photon never vanishes. The cause needs the field of light and the field of the electron to act on each other, and this chapter leaves that out.

**The photon is a quantum of a mode of the electric field, a result that rests on section 5's assumption for a shape's $q$ and $p$. The electron, the positron, the wave function and the cause of the pair are still open.**

## Where this comes back

- **[The Electron's Field](./electron-field.md)**, the next chapter, treats Dirac's $\psi$ as a field whose modes hold none or one. An electron is then a quantum of a mode of that field, and the chapter shows where the wave function went.

---

Previous: [The Dirac Equation](./dirac-equation.md)

Next: [The Electron's Field](./electron-field.md)

# Chapter 7: material parked for the next chapter

Hanh, 2026-11-30: "section 9 and 10 seem out of place at this chapter", then "yes, park them somewhere".

These passages were cut from `docs/qft.md`. They are about the relation between a field and a wave function, which is exact for the electron and awkward for light, so they are held here for `docs/electron-field.md`. They are as they stood on the page, with their open review items noted.

Open items that travel with them (see `updates/07-qft.md`, iteration Q): Q2 (bridge from X cos kx - P sin kx to the arrow times e^{i(kx - wt)} plus its conjugate before putting hats on; each term carries a factor that depends on the mode's frequency), Q4 (the detector rule is a new rule and has to be stated as one; "for light of nearly one colour" needs its reason; the photon's psi only plays the part of a wave function; a factor is missing for its chances to add to one), Q13 (say what changes when psi is "treated as a field").

---

## From section 8: the field as an operator, with its formula

**The field is now an operator.** Section 4's arrow became the operator $\hat a$, so the field itself, which was a sum over modes of arrows times waves, becomes

$$\hat\phi(x, t) \;\propto\; \sum_k\left(\hat a_k\,e^{i(kx - \omega_k t)} + \hat a_k^\dagger\,e^{-i(kx - \omega_k t)}\right).$$

The value of the field at a point is no longer a number. It is an operator, as the oscillator's position was in chapter 3. An instrument still measures it, and the state decides the chances of each result. The first term in the bracket removes a photon from mode $k$ and the second adds one.

---

## 9. Where the wave function went

Section 7's check left one row open: a particle has a wave function, which says where it is likely to be found.

**Superpositions.** Chapter 2a's spin state had an amplitude for up and an amplitude for down. In the same way the field can be in a superposition of states with different counts, with an amplitude on each. The squared length of an amplitude is the chance of finding that state.

| State | Amplitude | Chance |
| --- | --- | --- |
| $\lvert 1, 0, 0\rangle$ | 0.8 | 64% |
| $\lvert 0, 1, 0\rangle$ | 0.6 | 36% |

The state $0.8\,\lvert 1, 0, 0\rangle + 0.6\,\lvert 0, 1, 0\rangle$ holds one photon for certain, and a measurement decides which mode it is in. A single photon in general is such a superposition over the modes. Write $\lvert 1_k\rangle$ for one photon in mode $k$ and none anywhere else, which is a ket with a 1 in that mode's slot and 0 in every other:

$$\lvert\text{one photon}\rangle = \sum_k c_k\,\lvert 1_k\rangle.$$

**What a detector does.** A single $\lvert 1_k\rangle$ is spread evenly along the whole box, so it says nothing about where the photon is. To ask where, we need a rule for a detector. A detector at the place $x$ responds to the field at $x$, and it works by absorbing a photon. So it acts through the part of the field at $x$ that removes photons, which for light of nearly one colour is

$$\sum_k \hat a_k\,e^{i(kx - \omega_k t)}.$$

This is an assumption about detectors, and a reasonable one: a detector can only respond to the field where it sits.

**The result.** Apply that operator to a one-photon state. With three modes, and $e_1$ short for the first mode's wave $e^{i(k_1 x - \omega_1 t)}$:

$$\big(\hat a_1 e_1 + \hat a_2 e_2 + \hat a_3 e_3\big)\big(c_1\lvert 1, 0, 0\rangle + c_2\lvert 0, 1, 0\rangle + c_3\lvert 0, 0, 1\rangle\big) = \big(c_1 e_1 + c_2 e_2 + c_3 e_3\big)\,\lvert 0, 0, 0\rangle.$$

Each $\hat a$ removes the photon from the one state that has it in that mode, and gives zero on the other two, as section 8's table showed. What is left is the vacuum, multiplied by one complex number. For any number of modes that number is

$$\psi(x, t) = \sum_k c_k\,e^{i(kx - \omega_k t)}.$$

This is the amplitude for the detector at $x$ to find the photon at the time $t$, and it is the photon's **wave function**. It has the same form as chapter 2b's wave function built from waves of definite momentum $e^{ipx/\hbar}$, with $p = \hbar k$. Where the terms have the same phase they add, and the photon is likely to be found there. Elsewhere they cancel. With suitable $c_k$ the sum is large in one stretch of the box, and that stretch moves along as $t$ grows.

So the wave function has come back, and it is made of the amplitudes $c_k$. The electric field has not become a wave function. It became the operator, and the wave function is what that operator finds in a one-photon state.

<details>
<summary>More detail: more photons, and open space</summary>

**More photons.** A wave function needs one position for each particle. A state with two photons has a wave function $\psi(x_1, x_2)$, and its squared length gives the chance of finding one photon at $x_1$ and the other at $x_2$. It is unchanged when $x_1$ and $x_2$ are swapped, because adding two photons to the field in either order gives the same state. That follows from light's rule in section 5, and the electron's rule will give something different. More photons don't make a wave function larger: for every number, the chances add up to 100%.

**Open space.** Section 7's $hf$ and $\hbar k$ need no box. The numbered modes are special to the box. In open space $k$ can take any value, the sums over $k$ become integrals, and a photon is always spread over a range of $k$.

Mathematicians have built the theory of a field like this one directly in open space, with no box and no numbered modes. A mode of one exact wave number fills all of space, so that theory never puts a photon in one. It adds and removes photons in bumps of limited length, like chapter 2b's bump. Its states are the vacuum, the states with one photon, the states with two, and so on, and superpositions of them. That construction is mathematically rigorous for fields whose modes don't act on one another, which is every field in this chapter.

</details>

**A detector at $x$ acts through the part of the field at $x$ that removes photons. On a one-photon state it leaves the vacuum times $\psi(x, t) = \sum_k c_k e^{i(kx - \omega_k t)}$, which is the photon's wave function.**

---

## 10. The light's part of the pair

**The pair's light.** Section 1's table says that one packet of light becomes none. The packet is a photon in some region, so its state is section 9's $\sum_k c_k\lvert 1_k\rangle$. Section 9's operator takes that state to the vacuum, with the amplitude $\psi(x, t)$ in front. So the theory can now write "the photon at $x$ is absorbed", and the amplitude is largest where the photon is most likely to be.

**First and second quantization.** Set this chapter beside chapter 2b.

| | Starts from | Arrives at |
| --- | --- | --- |
| Chapter 2b, called first quantization | A particle, with a position and a momentum | A wave, the wave function $\psi(x)$ |
| This chapter and the next, called second quantization | A wave, a mode of a field | Particles, the quanta of that mode |

For light the two waves are different things. The wave we started from was the classical electric field, which was never a wave function, so physicists make light quantum once. For the electron the second step starts where the first one ended. Chapters 2b to 6 turned the particle into the wave function $\psi$. The next chapter takes that same $\psi$, treats it as a field and makes it quantum, and its quanta are electrons. The name "second quantization" comes from that case.

The name can mislead, because physicists don't make anything quantum twice. They make a field quantum once, and the old wave function turns out to belong to the one-particle states of that field, as section 9 found for the photon.

**What is still open.** One column of section 1's table is written, and two are left. The electron and the positron need a field of their own, which is the next chapter's subject. Nothing here makes a count change, either. The operators can write the change, but the modes don't act on one another, so a photon never vanishes. The cause needs a term that joins the field of light to the field of the electron, and the chapter on quantum electrodynamics supplies it.

**A photon is a quantum of a mode of the electric field, so the packet of light vanishing is that field losing one quantum. The electron, the positron and the cause of the event are still open.**

+++
title = "Uncertainty principle"
slug = "uncertainty-principle"
description = "The uncertainty principle states that the position and the momentum of a particle cannot both be defined with arbitrary precision: the product of their uncertainties cannot fall below a minimum value set by the Planck constant."
date = "2026-12-04"
anteprima = "immagini/anteprima-principio-di-indeterminazione.jpg"
draft = false
+++

{{< katex />}}

{{% box tipo="definizione" titolo="" %}}
The uncertainty principle states that the position of a particle and its [momentum]({{< relref "/dizionario/quantita-di-moto-o-momento-lineare/" >}}) cannot both be defined with arbitrary precision. If $\Delta x$ is the uncertainty in position and $\Delta p$ the uncertainty in momentum, their product cannot be smaller than a value set by the reduced Planck constant[^planck]: $\Delta x\,\Delta p \geq \hbar/2$. The limit depends not on the quality of the instruments but on the wave nature of particles.
{{% /box %}}

[^planck]: The **Planck constant** $h$ is the fundamental constant of quantum mechanics. Max Planck introduced it in 1900 to explain the spectrum of [blackbody]({{< relref "/dizionario/corpo-nero/" >}}) radiation, and since 2019 its value has been fixed by definition at $h = 6.62607015 \times 10^{-34}\,\text{J\,s}$. The **reduced Planck constant** $\hbar$, read "h-bar," is the same constant divided by $2\pi$: $\hbar = h/2\pi \approx 1.0546 \times 10^{-34}\,\text{J\,s}$. It appears in almost every formula of quantum mechanics, because waves are naturally described in terms of angles, measured in radians.

## The name

Werner Heisenberg, who formulated the uncertainty principle in 1927, did not actually call it that. He spoke of **relations** and described the limit mostly in terms of "imprecision." A few months later the American physicist Earle Hesse Kennard, who was spending a sabbatical year in Europe, published a paper in the same journal as Heisenberg's article, the German *Zeitschrift für Physik*, in which he spoke of a "law of indeterminacy." By 1929 the term "principle" was already in use: the physicist Howard Percy Robertson gave the title *The Uncertainty Principle* to the [short note](https://journals.aps.org/pr/abstract/10.1103/PhysRev.34.163) in which he generalized the relation.

## Heisenberg's paper and the gamma-ray microscope

In 1927 quantum mechanics had only just been born. Heisenberg, who was working in Copenhagen at Niels Bohr's institute, asked himself what concepts such as **position** and **velocity** meant when applied to an electron. His answer was that the meaning of a quantity is given by the experiments used to measure it. In his [famous paper](https://doi.org/10.1007/BF01397280), published in the *Zeitschrift für Physik*, he therefore examined how one might measure the position of an electron.

The simplest procedure is to illuminate it and look at it through a microscope. The precision with which a microscope locates an object depends on the [wavelength]({{< relref "/dizionario/lunghezza-donda/" >}}) of the light used: the shorter the wavelength, the sharper the image[^nitidezza]. In principle one could build a [gamma-ray]({{< relref "/dizionario/spettro-elettromagnetico/" >}}) microscope, with arbitrarily short wavelengths, and determine the electron's position with any desired precision. Heisenberg pointed out, however, that for an electron to be seen, at least one [photon]({{< relref "/dizionario/fotone/" >}}) must hit it. As a result of this interaction, a photon of longer wavelength reaches the microscope, while the electron receives a kick: this is the phenomenon known as the **Compton effect**[^compton]. A photon's momentum increases as its wavelength decreases: the more precisely one wants to see where the electron is, the shorter the photon's wavelength must be and, consequently, the stronger the kick it gives the electron.

[^nitidezza]: When light passes through the aperture of a lens, it spreads out slightly, a phenomenon called **diffraction**. As a result, the image of a point is not a point, but a small blur. According to the theory of the microscope developed by Ernst Abbe in 1873, the smallest distance between two details that can be told apart is about $\lambda/(2\sin\alpha)$, where $\lambda$ is the wavelength of the light and $\alpha$ is half the angle of the cone of light that leaves the object and enters the lens. Details much smaller than the wavelength cannot be distinguished, just as sea waves pass around a thin pole almost without being disturbed by it. With ever shorter wavelengths and the widest possible aperture, one can therefore, in principle, distinguish ever smaller details.

[^compton]: The **Compton effect** is the interaction between a photon and a free electron, studied by Arthur Holly Compton in 1923. The incoming photon disappears and is replaced by a photon of lower energy, and therefore longer wavelength, which moves off in another direction. The difference in energy and momentum goes to the electron, which recoils. The effect was one of the decisive pieces of evidence that light also behaves as a stream of particles.

A strong kick, by itself, would not make the electron's momentum uncertain. If the direction from which the photon enters the microscope and its wavelength were known, the laws of conservation of energy and momentum would make it possible to calculate the kick and take it into account. In the text he originally submitted, Heisenberg had not addressed this point: he had considered only the fact that the kick changes the electron's momentum abruptly, at the very instant one tries to determine its position, interfering with the attempt. 

It was Bohr who showed him what prevents the kick from being calculated, and Heisenberg discussed it in a note added in proof at the end of the paper. A microscope collects light through its objective, a lens of a certain width. The photons that leave the electron and reach the objective can therefore travel in different directions, within a **cone** whose apex is at the electron and whose base is on the rim of the lens. The width of this cone, measured by the angle at its apex, is called the **angular aperture**: the wider the lens and the closer it is to the electron, the larger the aperture. The lens's job is to bring all the light leaving a point of the object to the same point of the image, whatever direction it took through the cone. Because of the way the lens collects light, the image it forms says only that the photon passed through the objective, but not through which part of it. *It is therefore impossible to trace back the direction in which the photon left the electron.*

{{< figura 
src="immagini/microscopio-heisenberg-en.svg" 
width="70%"
alt="Diagram of Heisenberg's microscope: incoming photon, point of interaction, cone of light, lens, observer's eye, and possible kicks received by the electron" caption="Diagram of Heisenberg's ideal microscope. The incoming photon interacts with the electron, and a scattered photon enters the objective along any direction inside the cone of light, whose half-angle is α. The lens brings all these paths to the same point of the image, so the image cannot reveal the direction in which the photon left the electron. The green arrows show the kicks the electron would receive if the photon had passed through the two edges of the lens, and the dark dots the positions they would carry it to. The actual kick can lie anywhere between these two. So there is no way to know in which direction the electron is moving. Credit: Michele Diodati/Claude" >}}

That direction, however, is needed to calculate the kick. Momentum is a **vector quantity**: it is defined not only by its magnitude, but also by the direction in which the particle is moving. *Even if the magnitude of the kick is known, the uncertainty in its direction makes the electron's momentum uncertain*. In the collision between the photon and the electron, total momentum is conserved: the momentum the electron receives is the difference between the momentum of the incoming photon, which is known, and that of the outgoing photon. It is like a collision between two billiard balls: if you know the direction from which the first ball arrives and exactly in which direction it moves off after the collision, you can calculate in which direction the other was pushed; but if the direction in which the first ball moves off is known only within a certain **range**, the push received by the second will also be known only within a certain range. 

The greater the photon's momentum (that is, the shorter its wavelength) and the wider the cone, the larger the uncertainty in the kick received by the electron: the larger the momentum involved, the larger the uncertainty in momentum produced by the same uncertainty in direction. The principle is the same as with an aiming error in target shooting: a shooter who is off by one degree barely misses a nearby target, but misses a distant target by a wide margin, even though the error in the angle is the same.

{{< figura 
src="immagini/errore-di-mira-en.svg" 
width="70%"
alt="Aiming error: three arrows leaving the same point within the same angle produce a small deviation on a nearby target and a large deviation on a distant target"
caption="The longer the arrows, the larger the deviation produced by the same error in direction. In Heisenberg's microscope the length of the arrow corresponds to the momentum of the scattered photon, the angle to the aperture of the cone, and the deviation to the uncertainty in the kick received by the electron. Credit: Michele Diodati/Claude" >}}

Narrowing the cone does not solve the problem, because the sharpness of the image also depends on the aperture of the objective: a smaller aperture forms less sharp images, and the position becomes more uncertain. A shorter wavelength or a wider cone improves the precision in position, but increases the uncertainty in momentum. A longer wavelength or a narrower cone does the opposite: it worsens the precision in the electron's position, but makes the information about its momentum more precise. The more precisely the position is determined, the less precisely the momentum is known, and vice versa.

In the body of the paper Heisenberg had expressed the link between the two precisions with a very simple relation. If $q_1$ is the precision with which the position is known and $p_1$ the precision with which the momentum is known, he wrote:

$$
p_1\, q_1 \sim h
$$

The symbol $\sim$ means "of the same order of magnitude," and $h$ is the Planck constant: the relation was not yet an exact inequality[^disuguaglianza], but an estimate. Heisenberg noted that it expressed in precise form an idea already used in statistical physics. The Planck constant has the dimensions of a length multiplied by a momentum, like the product $p_1\, q_1$. In a diagram with position on one axis and momentum on the other, $h$ therefore corresponds to an area. In statistical physics this diagram was divided into cells of area $h$, and each cell was treated as a single state of motion: two states that fall in the same cell cannot be distinguished. This is the same idea on which the calculation of [degeneracy pressure]({{< relref "/dizionario/pressione-di-degenerazione/#contare-gli-stati-disponibili" >}}) is based.

[^disuguaglianza]: While an equality states that two quantities are equal, an **inequality** compares two quantities that may differ. Some inequalities rule out equality: they state that one is greater ($>$) or less ($<$) than the other. Others also allow equality: they state that one quantity is greater than or equal to ($\geq$), or less than or equal to ($\leq$), the other. The uncertainty principle uses the symbol $\geq$: for example, the inequality $x \geq 6$ is satisfied by any number $x$ equal to $6$ or greater than $6$. Applied to the principle, it sets a **lower bound**: the product of the two uncertainties can be equal to the stated value or greater, but never smaller.

{{< figura 
src="immagini/celle-h-en.svg" 
width="90%"
alt="On the left, two rectangles with the same area h, one wide and short, the other narrow and tall, in a diagram with position on the horizontal axis and momentum on the vertical axis. On the right, the same diagram divided into rectangular cells of area h: two purple dots in the same cell and an orange dot in another cell"
caption="On the left, two cells with the same area $h$ but different shapes, in a diagram with position on one axis and momentum on the other: shortening one side forces the other to grow longer, as in Heisenberg's relation. On the right, the same diagram divided into cells of area $h$: the two purple states fall in the same cell and cannot be distinguished, while the orange one falls in another cell and is a different state. Credit: Michele Diodati/Claude" >}}

Heisenberg drew a far-reaching consequence from the relation. The principle of causality states that, if the present is known exactly, the future can be calculated. According to Heisenberg, it is not the conclusion that is wrong but the premise: *the present cannot be known in all its details*, and so the predictions of quantum mechanics can only be **probabilistic**.

In the note added after Bohr's remarks, Heisenberg also acknowledged that the uncertainty does not arise only from the abrupt change in the electron's momentum caused by the collision with the photon, but from the fact that describing a particle requires taking into account both its particle aspect and its wave aspect.

## The wave origin of uncertainty

In 1924 Louis de Broglie had proposed that every particle is associated with a wave, whose wavelength is inversely proportional to the particle's momentum:

$$
\lambda = \frac{h}{p}
$$

In this formula $\lambda$ is the wavelength, $h$ is the Planck constant, and $p$ is the particle's momentum. It is the same relation that holds for photons. De Broglie was thinking of a wave that accompanies the particle as it moves. In quantum mechanics, developed in the years immediately afterward, the wave took on a different meaning: it does not accompany a particle traveling along a precise trajectory, but describes the particle's state in its entirety. Quantum mechanics, in its standard formulation, does not posit a hidden particle with a definite position and momentum that the wave would merely guide[^bohm]. In 1926 Max Born [gave](https://doi.org/10.1007/BF01397477) the interpretation accepted today: the amplitude[^ampiezza] of the wave at a given position, squared, gives the **probability** of finding the particle at that position. Where the wave is intense, the particle is found with high probability; where the amplitude is zero, the particle is never found.

[^bohm]: De Broglie's idea was [taken up](https://doi.org/10.1103/PhysRev.85.166) in 1952 by the American physicist David Bohm, according to whom a particle always has a precise position and is guided by a wave. Bohm's interpretation, favored by a minority of physicists, makes the same predictions as standard quantum mechanics, and no experiment can tell them apart. The trajectories it posits cannot be observed with better precision than the uncertainty principle allows and, as experiments on Bell's inequalities have shown, they depend instantaneously on what happens at other locations, even very distant ones.

[^ampiezza]: The **amplitude** of a wave is the height of its crests measured from the mean level, that is, half the distance between the top of a crest and the bottom of a trough. It should not be confused with the level of the wave at a given instant: at every position the wave passes through, the level rises and falls continuously, oscillating between the top of the crest and the bottom of the trough. The amplitude can be the same at all positions, as in a regular wave, or change from one position to another, as in the ripples produced by a stone dropped into a pond, which die down as they move away from the center. The **intensity** of the wave grows with the square of the amplitude: for light it determines brightness, for sound loudness. A wave is intense where its amplitude is large. In the case of light, the brightest points are those reached by the largest number of photons.

A particle with a perfectly defined momentum has, by de Broglie's relation, a single wavelength. The wave that describes it is perfectly regular: it repeats identically with no beginning and no end, and its crests all have the same height, at every point in space. Since the amplitude of the wave gives the probability of finding the particle, the particle is equally likely to be found at any point: its position is completely indeterminate.

{{< figura 
src="immagini/onda-regolare-en.svg" 
width="75%"
alt="At the top, a regular wave drawn at one instant, lying between two dashed lines that mark the same amplitude everywhere, and below it a position axis with four points marked at a crest, a zero crossing, a trough, and an intermediate position. At the bottom, a uniform band representing the probability of finding the particle, the same everywhere, with arrows indicating that the particle could be at each of those positions"
caption="A perfectly regular wave, repeating identically with no beginning and no end. **At the top**, the wave at a single instant: at some positions the curve is at a crest, at others in a trough, at others still it passes through zero. A moment later the wave has moved on and the level has changed at every position, but without ever leaving the dashed lines: the amplitude, that is, the height of the crests measured from the mean level, is the same everywhere. **At the bottom**, the probability of finding the particle, which depends on the amplitude and not on the level of the curve at a given instant. The four points marked on the axis are four different positions in space, considered at the same instant: the particle could be at any of them with the same probability, as at any other position along the axis. Credit: Michele Diodati/Claude" >}}

To describe a particle whose position is known with some precision, one needs a wave whose amplitude is large in a small region and small or zero elsewhere. Such a wave, however, cannot have a **single wavelength**, because a wave with a single wavelength has the same amplitude everywhere. In the early nineteenth century the mathematician Joseph Fourier showed that *any waveform can be obtained by adding together regular waves of different wavelengths*: to obtain a wave concentrated in one region, one must choose regular waves that reinforce one another in that region and cancel out elsewhere. The result is a **wave packet**. 

The narrower the packet, the wider the range of wavelengths it must contain. Waves with the same wavelength are of no use: adding them still gives a wave with that wavelength, with a larger or smaller amplitude, but always the same at every point. The reason different wavelengths are needed becomes clear if we consider just two waves. Where the crests of the two waves coincide, the waves reinforce each other. Farther from that point, however, the wave with the shorter wavelength accumulates crests faster than the other: the two waves gradually drift out of phase, until the crest of one falls on the trough of the other and the two waves cancel out. The more different the two wavelengths, the sooner the waves drift out of phase and the narrower the region in which they reinforce each other. Two waves alone, however, reinforce each other again farther on, at regular intervals: their sum forms a series of identical groups of crests, repeating throughout space, separated by stretches in which the waves cancel out. Since the amplitude gives the probability of finding the particle, the particle is equally likely to be found in each group and is not localized. The same happens with three, ten, or a hundred waves: sooner or later they all reinforce one another again in another region. The more numerous the waves and the closer their wavelengths, the farther away this new reinforcement falls; it disappears altogether only with waves whose wavelengths **vary continuously** over a certain range. In that case the reinforcement remains confined to a single region, the one in which the particle is found with high probability[^continuita].

[^continuita]: Every regular wave extends to infinity, but their sum does not. When the wavelengths vary continuously, there is no distance beyond which the waves all come back into phase. Far from the packet, for every wave that is at a crest there is always another, with a very slightly different wavelength, that is in a trough: their contributions cancel out and the sum tends to zero, even though each wave, taken alone, keeps oscillating with the same amplitude at every position. This is a general mathematical result, valid when the amplitudes of the component waves change gradually from one wavelength to the next, without abrupt variations.

{{< figura 
src="immagini/somma-di-onde-en.svg" 
width="70%"
alt="Two waves with slightly different wavelengths, their sum, which is intense at the center and cancels out at the sides, and the sum of many waves, which forms a packet concentrated in a single region"
caption="At the top, two waves with different wavelengths. On the first and third dashed lines the crests of the two waves coincide; on the second and fourth, the crest of wave A falls on the trough of wave B. Their sum (A + B) is intense where the crests coincide and cancels out where a crest falls on a trough. At the bottom, the sum of $81$ waves with different wavelengths forms a wave packet concentrated in a single region: the next region where the waves all reinforce one another again lies far beyond the stretch shown. The packet remains the only one in all of space only when the wavelengths vary continuously: the sum of $81$ waves approximates it over the stretch shown. Credit: Michele Diodati/Claude" >}}

By de Broglie's relation, a wide range of wavelengths corresponds to a wide range of possible momenta: the more localized the particle, the less defined its momentum. In the two extreme cases, a particle localized at a precise point would have a completely indeterminate momentum, and a particle with an exactly determined momentum would have a completely undefined position. These are two idealizations that apply to no real particle.

## Uncertainty is a physical limit that cannot be circumvented

In Heisenberg's microscope the uncertainty seems to depend on the instrument: on the kick the photon gives the electron and on the lens that erases the direction from which the photon reached it. No technical trick, however, can truly get around the uncertainty because, whatever the characteristics of the microscope, the limit arises from the **dual nature** of light. As a wave, the photon sets the sharpness of the image; as a particle, it transfers to the electron a momentum that depends on the photon's own wavelength. The argument based on waves goes further: it shows that the limit already exists in the state of a particle before any measurement. *A particle cannot be in a state in which position and momentum are both precisely defined, because a wave cannot at the same time be concentrated in a small region and consist of a single wavelength.*

Uncertainty, then, is not a disturbance added from outside: it is a property of any wave. Particles display this property because they too behave like waves. Like light, electrons have both a particle aspect and a wave aspect and, depending on the experiment, one or the other prevails[^aspetti]: in 1927 Clinton Davisson and Lester Germer in the United States and, independently, George Paget Thomson in Britain observed that a beam of electrons scattered by a crystal or passed through very thin films produces diffraction patterns like those of light.

[^aspetti]: Detection is always particle-like; propagation is always wave-like. An electron is always detected at a single point, like a particle. The way the arrival points are distributed always follows the wave. What changes from one experiment to another is which of the two aspects becomes visible.

Both aspects appear in a version of the double-slit experiment that Pier Giorgio Merli, Gian Franco Missiroli, and Giulio Pozzi [carried out](https://doi.org/10.1119/1.10184) in Bologna in 1974[^piubello]. The electrons were sent one at a time, so that there was never more than one in the apparatus. Each electron reached the screen at a single point, as a particle would. As the electrons accumulated, however, the arrival points formed the fringes typical of interference between two waves, one coming from each slit. The electrons could not influence one another, so the fringes do not arise from collective behavior: each individual electron is described by a wave that passes through both slits and interferes with itself[^fenditura]. It is the result of this interference that sets the probability that the electron will arrive at one point rather than another. The particle nature shows up in the arrival point, the wave nature in the probability with which that point is reached[^misura].

[^piubello]: In 2002 readers of the British magazine *Physics World* voted the double-slit experiment with single electrons "the most beautiful experiment in physics" of all time. Merli, Missiroli, and Pozzi had performed it almost thirty years earlier, in a collaboration between the Italian National Research Council and the University of Bologna.

[^fenditura]: One can try to find out which slit each electron passes through by placing a detector next to the slits. The detector always finds the electron in only one slit, never in both, and the interference fringes disappear: the arrival points are distributed as if the electrons were classical particles that went through one slit or the other. No one needs to read the detector: the interference disappears as soon as the path is recorded, even if only in principle. With electrons, the effect was observed in 1998 by a group at the Weizmann Institute of Science, in Israel, in a [two-path device](https://doi.org/10.1038/36057) fabricated in a semiconductor.

[^misura]: It remains to be understood what happens when the electron hits the screen. Before detection, the theory provides only the probability that the electron will arrive at each point; detection, by contrast, produces a definite result, a single point on the screen, which cannot be predicted in advance. From that moment on, the electron's state is no longer what it was: the position, which before detection was spread over a range of possibilities, is now determined with certainty. But the uncertainty principle still holds after the measurement: the electron precisely located by the detection has, at that instant, a very uncertain momentum. How the transition from many possibilities to a single outcome takes place is still an open question, known as the **measurement problem**, to which the various interpretations of quantum mechanics give different answers.

{{< figura 
src="immagini/doppia-fenditura-en.png" 
width="90%"
alt="Double-slit experiment with electrons sent one at a time: on the left, the wave packet passing through the two slits and the probability curve on the screen; on the right, the screen after 12, 300, and 6000 electrons, with the fringes building up dot by dot"
caption="**On the left**, the wave aspect: the incoming electron is represented as a wave packet, whose wavefronts are intense at the center and fade at the edges. The wave passes through both slits, and the two waves that emerge overlap, reinforcing each other at some points on the screen and canceling out at others. The purple curve shows the probability that the electron will arrive at each point. **On the right**, the particle aspect: each electron arrives at a single point. With few electrons the distribution looks random; as the electrons accumulate, the arrival points form the fringes predicted by the probability curve. The diagram is not to scale. Credit: Michele Diodati/Claude" >}}

The wave nature also has a consequence that contradicts everyday experience: a particle can never be perfectly **at rest** at a precise point. A perfectly still particle would have an exactly defined momentum, equal to zero. Like every particle with an exact momentum, it would therefore have a completely indeterminate position. A particle confined to a small region, on the other hand, always has a nonzero momentum. This is the effect on which [degeneracy pressure]({{< relref "/dizionario/pressione-di-degenerazione/" >}}) rests.

## The exact formulation of the principle

The formula found in every textbook today is not Heisenberg's. It is the one Kennard [derived](https://doi.org/10.1007/BF01391200) in the summer of 1927, within the framework of the new quantum mechanics. Kennard considered an arbitrary particle, such as an electron, and took as a measure of uncertainty the widths of the probability distributions of its position and its momentum. He proved that, in any state of the particle, the product of the two widths cannot fall below a fixed limit. In terms of the **standard deviations**[^deviazione] $\Delta x$ and $\Delta p$, his inequality reads:

$$
\Delta x\, \Delta p \geq \frac{\hbar}{2}
$$

[^deviazione]: The **standard deviation** measures how widely the values of a quantity are scattered around their mean. To calculate it, one first finds, for each value, its deviation from the mean, that is, how far above or below the mean the value lies. The deviations are then squared, their mean is calculated, and the square root is taken. For example, with three measurements of $2$, $4$, and $6$, the mean is $4$ and the deviations are $-2$, $0$, and $+2$. Their squares are $4$, $0$, and $4$, with a mean of $8/3 \approx 2.67$, and the standard deviation is the square root of this number: $\sqrt{2.67} \approx 1.63$. The deviations are squared because the positive and negative ones, added as they are, would always cancel out; the final square root brings the result back to the same unit as the original values. If a quantity follows the classic bell-shaped distribution, about two out of three values fall within one standard deviation of the mean.

The minimum value $\hbar/2$ is reached only when both distributions have the bell shape of a **Gaussian**[^gaussiana]. The reason becomes clear if we think back to the wave packet. Any abrupt change in the shape of the position distribution, such as a sharp edge or a second hump, requires waves with very different wavelengths and broadens the momentum distribution more than necessary. A Gaussian, by contrast, has no sharp edges or secondary humps and, when decomposed into waves, gives a momentum distribution that is also a Gaussian. For any other shape the product of the two widths is larger.

[^gaussiana]: A **Gaussian** is the bell-shaped curve that describes, for example, the distribution of random errors in a series of measurements. It is named after the mathematician Carl Friedrich Gauss. A familiar example is tossing a coin. If you toss it a hundred times and count how many times it lands heads, the most likely result is $50$; values such as $45$ or $55$ are somewhat less frequent, values such as $30$ or $70$ extremely rare. If the series of a hundred tosses is repeated a great many times, the results are distributed around $50$ along a bell curve that is, to a very good approximation, a Gaussian.

{{< figura 
src="immagini/gaussiane-en.svg" 
width="80%"
alt="Two pairs of Gaussian curves: at the top, a narrow position distribution and a wide momentum distribution; at the bottom, the opposite; in both rows the product of the two widths equals ħ/2"
caption="Kennard's relation for a particle described by Gaussian distributions. **At the top**, the position is concentrated in a narrow region, with a small $\Delta x$, and the momentum distribution is wide, with a large $\Delta p$; **at the bottom**, the opposite is true. In both cases the product $\Delta x\,\Delta p$ is exactly $\hbar/2$, the minimum allowed by the principle. The area under each curve is the same, because the total probability is $1$: a narrower bell is therefore taller. Credit: Michele Diodati/Claude" >}}

Kennard also clarified the meaning of the relation. The two measurements cannot both be performed precisely on the same particle, because they **are mutually exclusive**: the two distributions are therefore obtained from two separate series of experiments, carried out on particles all prepared in the same way. In one series the position is measured, in the other the momentum. Even with ideal instruments, free of any measurement error, the results vary from one particle to the next[^perfetto]. When the measurements are repeated many times, the frequency with which each value occurs reproduces the probability distribution predicted by the theory: it is the width of these distributions that enters the relation. Kennard's formula says that a particle cannot be prepared in such a way that both series give results gathered in a narrow distribution: if the measured positions are very close to one another, the measured momenta are widely scattered, and vice versa. Kennard further observed that, when one tries to measure position and momentum in the same observation, the classical concept of measurement error, understood as the difference between the measured value and the true value, loses its meaning: for two incompatible[^incompatibili] quantities there is no state of the particle in which both have a true, that is, definite, value.

[^perfetto]: Preparing all the particles in the series in the same way, so that they are in the same state, does not guarantee the same result for all of them. The state, in fact, does not in general assign a precise value to position and momentum: it provides only the probability of obtaining each result, that is, a distribution. Each measurement draws a value at random from that distribution.

[^incompatibili]: Quantities that cannot be defined together are called **incompatible**. Besides position and momentum along the same direction, the components of a particle's **angular momentum** along different axes, for example, are incompatible: knowing the angular momentum about one axis precisely in general rules out knowing it about a perpendicular axis. Not all pairs of quantities, however, are incompatible. The uncertainty relation links position along one direction only to momentum along the same direction. Position along one direction and momentum along a perpendicular direction can therefore both be defined with arbitrary precision: the wave nature of the particle exacts its price on the other two quantities, namely position along the second direction and momentum along the first.

In 1929 Robertson [extended](https://doi.org/10.1103/PhysRev.34.163) the inequality to any pair of incompatible quantities, applying it in particular to the components of [angular momentum]({{< relref "/dizionario/momento-angolare/" >}}). His proof is the one still taught today.

## The disturbance caused by the measuring instrument

In everyday language the principle is often explained as a measurement problem: observing a particle disturbs it, so it can never be fully known. This is the reading suggested by the microscope argument, but Kennard's relation says something different and deeper. It concerns the state the particle is in, before and independently of any measurement. Uncertainty is not solely a consequence of the interaction between the measuring apparatus and the particle, but is part of the very structure of the physical world: there is no state in which a particle has both a position and a momentum defined exactly. Quantum mechanics assigns only **probability distributions**, and the position distribution and the momentum distribution cannot both be narrow[^stretta]. Indeed, the narrower one of the two, the wider the other, as the graph in **Figure 7** shows.

[^stretta]: The narrower the probability distribution, the closer to one another are the values obtained by measuring the quantity on particles prepared in the same way.

Heisenberg's idea about the disturbance caused by measurement is not wrong, though. It took much longer to turn into a theorem, because it was necessary to define precisely what is meant by the error of a measurement and by disturbance, when in general the measured quantity has no definite value before the measurement. In 2013 the physicists Paul Busch, Pekka Lahti, and Reinhard Werner [proved](https://doi.org/10.1103/PhysRevLett.111.160405) that measurements too obey a limit with the same form and the same minimum value as Kennard's relation: the product of the error with which an apparatus measures a particle's position and the disturbance it causes to the particle's momentum cannot be smaller than $\hbar/2$. In other words, the more accurately an apparatus measures position, the more it disturbs momentum: *error and disturbance cannot both be made arbitrarily small*. Error and disturbance describe the performance of the apparatus as a whole, evaluated for the worst case among all possible states of the particle[^bilancia]. The limit still holds even if one tries to correct for the disturbance by exploiting what is known about how the apparatus works. This is the precise meaning of an expression Heisenberg had used in 1927 without defining it: that of an **uncontrollable disturbance**. Werner and Terry Farrelly retraced the history of the principle in [a 2019 paper](https://doi.org/10.1007/s10701-019-00265-z) and showed that, in the 1927 paper, the two meanings—the limit on preparation[^preparazione] and the limit on measurement—coexisted without being distinguished.

[^preparazione]: The limit on preparation says that no procedure, however refined, can produce particles in a state in which position and momentum both have narrow distributions. It is a limit on which states can exist, before and independently of any measurement.

[^bilancia]: It is the same criterion by which a scale is judged: if it is rated accurate to the gram, it must be so for any object within its capacity, that is, up to the maximum mass it is built for.

## Energy and time

As early as 1927, Heisenberg discussed an analogous relation between energy and time, which today is written:

$$
\Delta E\, \Delta t \gtrsim \hbar
$$

The relation has a different meaning from the one between position and momentum, because time is not a property of the particle, as position is, but the parameter that marks its evolution. $\Delta t$ is the duration of a state, that is, the time for which the state persists before changing. The relation says that a state lasting only a time $\Delta t$ cannot have an energy defined better than about $\hbar/\Delta t$. It is the same reasoning as for the wave packet, applied to time instead of space. A wave with a single frequency repeats identically with no beginning and no end; a short-lived wave is a packet in time and, to build it, one needs different frequencies, spanning a range that grows wider as the duration gets shorter. A wave that lasts a long time and goes through many oscillations, by contrast, contains frequencies so close to one another that they seem to be a single one. Sound offers a familiar example: a long-held note has a precise pitch, while a click, which lasts a very short time, contains so many different frequencies that it has no definite pitch. The waves that describe particles follow the same rule. By the relation $E = h\nu$, which links frequency to energy, a range of frequencies is also a range of energies: a state that lasts a limited time does not have an exactly defined energy, and the shorter the state's duration, the larger the uncertainty in energy.

In astrophysics the most important consequence concerns [spectral lines]({{< relref "/dizionario/spettroscopia/" >}})[^righe]. In an excited atom, an electron is in a higher energy level than usual, but it does not stay there forever: at a random instant it drops to a lower level, not necessarily the one it started from, emitting a photon. By observing a great many atoms, one obtains the average time $\tau$ spent in the excited state, called the **mean lifetime**, which is a characteristic of the level. Since the upper level has a finite lifetime, its energy is not exactly defined. It has a central value, set by the structure of the atom, and an uncertainty around it, which can be calculated from the mean lifetime: the photons emitted by a great many atoms making the same jump between two levels therefore do not all have the same [frequency]({{< relref "/dizionario/frequenza/" >}}), that is, the same energy, and, taken together, they form the line profile. The range of energies of the upper level, measured at half the maximum height of its distribution, is called the **level width**, is denoted by $\Gamma$, and is exactly:

$$
\Gamma = \frac{\hbar}{\tau}
$$

When the lower level is stable, as the ground state is, all the uncertainty comes from the upper level, and the width of the line in energy is equal to $\Gamma$. The width of the line in frequency is therefore:

$$
\Delta \nu = \frac{\Gamma}{h} = \frac{\hbar}{h\tau}= \frac{h/2\pi}{h\tau}= \frac{1}{2\pi\tau}
$$

This is the **natural linewidth**, the minimum width a line can have. In stars the observed lines are much broader, because the effects of the thermal motion of the atoms and of collisions between particles add to it, but no effect can make them narrower than this.

[^righe]: A **spectral line** is a frequency, or a wavelength, at which a gas emits or absorbs radiation much more strongly than at nearby frequencies. When light is spread out into its colors, as a prism does with sunlight, the line appears as a thin bright stripe, if it is an emission line, or a dark one, if it is an absorption line. Every line arises from the jump of an electron between two energy levels of an atom: the photon emitted or absorbed has an energy, and therefore a frequency, equal to the difference between the two levels. A line is never infinitely thin. Its **profile** is the graph showing how the intensity of the radiation varies with frequency around the central value. The width of the profile is usually measured at half its maximum height.

## Numerical examples

### A dust grain and an electron

The uncertainty principle applies to any body, but its effects matter only in the world of particles. Suppose we know the position of an object to within one micrometer, that is, $\Delta x = 10^{-6}\,\text{m}$. The minimum uncertainty in momentum is:

$$
\Delta p = \frac{\hbar}{2\,\Delta x} = \frac{1.0546 \times 10^{-34}\,\text{J\,s}}{2 \times 10^{-6}\,\text{m}} \approx 5.27 \times 10^{-29}\,\text{kg\,m/s}
$$

To get the uncertainty in velocity, it is enough to divide by the mass, since $p = mv$. A spherical dust grain one micrometer in diameter, with a density of $2{,}000\,\text{kg/m}^3$, has a mass of about $1.05 \times 10^{-15}\,\text{kg}$:

$$
\Delta v = \frac{\Delta p}{m} = \frac{5.27 \times 10^{-29}\,\text{kg\,m/s}}{1.05 \times 10^{-15}\,\text{kg}} \approx 5.0 \times 10^{-14}\,\text{m/s}
$$

At a speed equal to this uncertainty, the grain would take more than six hundred thousand years to travel one meter: no instrument could detect such a motion. For an electron, whose mass is $9.109 \times 10^{-31}\,\text{kg}$, the same calculation gives:

$$
\Delta v = \frac{5.27 \times 10^{-29}\,\text{kg\,m/s}}{9.109 \times 10^{-31}\,\text{kg}} \approx 58\,\text{m/s}
$$

that is, more than two hundred kilometers per hour. The difference depends only on the mass. For the same uncertainty in position, the uncertainty in velocity is inversely proportional to mass: the electron, about a million billion times lighter than the grain, has a vastly larger uncertainty in velocity. The same relation works in the opposite direction: if the effects of uncertainty are already imperceptible for a dust grain too small to be seen with the naked eye, for objects of ordinary size, which are far more massive, they are completely negligible.

### The size of the hydrogen atom

The uncertainty principle also explains why the electron in a hydrogen atom does not fall onto the proton, which attracts it with its electric charge. If the electron were confined within a sphere of radius $r$ centered on the proton, the uncertainty in its position would be on the order of $r$ and, by Kennard's relation, the uncertainty in its momentum would be at least on the order of $\hbar/r$ (the factor of $2$ in the relation can be ignored, because only the order of magnitude matters here). 

The electron stays bound to the proton and does not move away in any direction, so its momentum, which has a direction, is zero on average: values pointing one way balance those pointing the opposite way. This does not mean, however, that the electron is at rest: the momentum is distributed around zero with a width on the order of $\hbar/r$, so the values it most commonly takes, regardless of direction, are also on the order of $\hbar/r$. Besides momentum, the electron has kinetic energy, which grows as the region shrinks and counteracts the proton's attraction. To find out how close the electron can get to the proton, one must express both the kinetic energy and the electric potential energy as functions of the radius $r$, and then add them. 

The formula for kinetic energy is $E_k = \frac{1}{2}m_e v^2$, where $m_e$ is the electron's mass and $v$ its velocity. Since momentum is $p = m_e v$, it follows that $v = p/m_e$. The kinetic energy can therefore also be written as $E_k = \frac{1}{2}m_e\,(p/m_e)^2 = p^2/2m_e$. Since the typical values of the electron's momentum are on the order of $\hbar/r$, substituting $p \approx \hbar/r$ gives:

$$
E_k \approx \frac{\hbar^2}{2 m_e r^2}
$$

The closer the electron gets to the proton, the more tightly it is bound to it: its electric potential energy, equal to $-k/r$[^energiaelettrica], becomes ever more negative, that is, ever larger in absolute value. At the same time, however, the electron's kinetic energy grows. The total energy, the sum of the two, is a function of the radius $r$, that is, it changes as $r$ changes, and for this reason it is written $E(r)$:

$$
E(r) \approx \underbrace{\frac{\hbar^2}{2 m_e r^2}}_{\text{kinetic energy}} + \underbrace{\left(-\frac{k}{r}\right)}_{\text{potential energy}}
$$

where $k = e^2/4\pi\varepsilon_0$ is a constant that sums up the strength of the electric force between electron and proton[^costantek]. The first term grows rapidly as $r$ decreases; the second grows more slowly in absolute value. Far from the proton the potential energy dominates and, as the electron approaches, the total energy goes down. Close to the proton, by contrast, the kinetic energy dominates and, if the electron moves even closer, the total energy rises again. Between these two situations there is a radius at which the energy is at a minimum, as the left panel of the next figure shows. A physical system tends to settle into its lowest-energy state, and it is this tendency, together with the effects of uncertainty, that sets the radius and, therefore, the size of the atom.

{{< figura 
src="immagini/energia-idrogeno-en.svg" 
width="90%"
alt="On the left, the kinetic energy, the potential energy, and the total energy of the electron in a hydrogen atom as functions of the radius r, with the minimum of the total energy at -13.6 electronvolts and about 53 picometers. On the right, the same energy as a function of u equal to 1 over r: a parabola that crosses zero at two points and has its vertex halfway between them"
caption="On the left, the energy of the electron in a hydrogen atom as a function of the radius $r$ of the region in which it is confined. The kinetic energy grows rapidly as $r$ decreases, and the potential energy, which is negative, also grows in absolute value, but more slowly. Their sum, the total energy, has a minimum of $-13.6$ electronvolts at about $53$ picometers, that is, $5.3 \times 10^{-11}$ meters. On the right, the same energy as a function of $u = 1/r$, with the corresponding radii shown below the axis: the curve becomes a parabola, whose vertex, halfway between the two points where it crosses zero, corresponds to the minimum in the left panel. Credit: Michele Diodati/Claude" >}}

Finding the lowest point of the curve on the left would require differential calculus. There is, however, a trick that simplifies the problem: instead of the radius, we use its reciprocal, $u = 1/r$, as the variable. Since $1/r^2 = u^2$, the energy becomes:

$$
E = \frac{\hbar^2}{2m_e}\,u^2 - k\,u
$$

It is the same relation as before, written in a different way: every radius corresponds to a value of $u$, and the two panels of the figure show the same energy as a function of one variable or the other. With $u$, however, the curve becomes a **parabola**, a symmetric U-shaped curve whose lowest point, the vertex, lies exactly halfway between the two points where the curve crosses zero. Factoring out $u$, the energy can be written as the product of two factors, $u$ and $(\hbar^2 u/2m_e - k)$. A product is zero when one of its factors is zero: the first is zero for $u = 0$; the second is zero when $\hbar^2 u/2m_e = k$, that is, for $u = 2m_e k/\hbar^2$. Indeed, substituting this value gives:

$$
\frac{\hbar^2}{2m_e} \times \frac{2m_e k}{\hbar^2} - k = k - k = 0
$$

The vertex of the parabola lies halfway between the two zeros, at $u = m_e k/\hbar^2$. Going back to the radius, with $r = 1/u$, we obtain the radius at which the energy is at a minimum:

$$
r = \frac{\hbar^2}{m_e\, k} = \frac{(1.0546 \times 10^{-34}\,\text{J\,s})^2}{9.109 \times 10^{-31}\,\text{kg} \times 2.307 \times 10^{-28}\,\text{J\,m}} \approx 5.29 \times 10^{-11}\,\text{m}
$$

[^energiaelettrica]: By convention, the electric potential energy of two charges of opposite sign is zero when they are infinitely far apart. As they are brought closer, the attraction between the charges releases energy, so the potential energy drops below zero and becomes more negative the closer the charges are. To separate them again, energy must be supplied from outside.

[^costantek]: In the formula, $e \approx 1.602 \times 10^{-19}\,\text{C}$ is the charge of the electron and $\varepsilon_0 \approx 8.854 \times 10^{-12}\,\text{F/m}$ is the vacuum electric permittivity, measured in farads per meter. With these values, $k \approx 2.307 \times 10^{-28}\,\text{J\,m}$.

This is the radius of the hydrogen atom in its ground state, known as the **Bohr radius**. To calculate the corresponding energy, note that the formula for the radius gives $\hbar^2/m_e = k\,r$. The kinetic energy term then simplifies as follows:

$$
\frac{\hbar^2}{2 m_e r^2} = \frac{k\,r}{2 r^2} = \frac{k}{2r}
$$

that is, at the Bohr radius, the kinetic energy is exactly half the potential energy ($-k/r$) in absolute value. The total energy is then:

$$
E = \frac{k}{2r} - \frac{k}{r} = -\frac{k}{2r} = -\frac{2.307 \times 10^{-28}\,\text{J\,m}}{2 \times 5.29 \times 10^{-11}\,\text{m}} \approx -2.18 \times 10^{-18}\,\text{J} \approx -13.6\,\text{eV}
$$

which is the energy of the **ground state**: tearing the electron away from the atom takes $13.6$ electronvolts[^ev]. Both values match the exact ones, obtained from the Schrödinger equation[^schrodinger]. Since the estimate of the momentum as $\hbar/r$ is valid only as an order of magnitude, equally reasonable estimates would give somewhat different values, but always of the same order. The argument therefore shows what matters: it is the uncertainty principle that prevents the electron from plunging into the nucleus, while the size of atoms depends on the trade-off between the kinetic energy imposed by uncertainty and the electric attraction of the nucleus, which settles the radius in the state of lowest energy.

[^ev]: The **electronvolt** ($\text{eV}$) is the energy gained by an electron accelerated through a potential difference of one volt. It is equal to $1.602 \times 10^{-19}\,\text{J}$ and is the most convenient unit for atomic energies.

[^schrodinger]: The **Schrödinger equation**, formulated by the Austrian physicist Erwin Schrödinger in 1926, is the fundamental equation of quantum mechanics: it describes how the wave associated with a particle propagates and changes over time. For an electron bound to a nucleus, its solutions give the possible energy levels and, for each level, the probability of finding the electron at the various positions around the nucleus.

### The natural linewidth of the Lyman-alpha line

The Lyman-alpha line, at $121.57\,\text{nm}$ in the far ultraviolet, is emitted when the electron of the hydrogen atom drops from the second level to the ground state. The ground state is stable, so the width of the line depends only on the mean lifetime of the upper level, which is $\tau \approx 1.596 \times 10^{-9}\,\text{s}$[^nist]. The natural linewidth in frequency is:

$$
\Delta\nu = \frac{1}{2\pi\tau} = \frac{1}{2\pi \times 1.596 \times 10^{-9}\,\text{s}} \approx 9.972 \times 10^{7}\,\text{Hz}
$$

[^nist]: The mean lifetime is the reciprocal of the transition probability per unit time, which for this line is $6.2649 \times 10^{8}\,\text{s}^{-1}$ according to the spectroscopic data of NIST, the national metrology institute of the United States.

that is, about a hundred megahertz. To convert it into wavelength, we start from the relation $\lambda = c/\nu$, where $c$ is the speed of light in a vacuum. Here the frequency of the line is $c/\lambda \approx 2.466 \times 10^{15}\,\text{Hz}$, about $25$ million times the natural linewidth. When the change in frequency is this small compared with the frequency itself, the **relative width** of the line, that is, its width divided by the central value, is the same in frequency and in wavelength: $\Delta\lambda/\lambda = \Delta\nu/\nu$. Multiplying both sides by $\lambda$ gives $\Delta\lambda = \lambda\,\Delta\nu/\nu$. From the relation $\lambda = c/\nu$ we then get $1/\nu = \lambda/c$ and, substituting, we obtain $\Delta\lambda = \lambda \times \Delta\nu \times \lambda/c = \lambda^2\,\Delta\nu/c$, that is:

$$
\Delta\lambda = \frac{(1.2157 \times 10^{-7}\,\text{m})^2 \times 9.972 \times 10^{7}\,\text{Hz}}{2.998 \times 10^{8}\,\text{m/s}} \approx 4.92 \times 10^{-15}\,\text{m}
$$

or about five millionths of a nanometer. This is the minimum width the line can have, imposed by the uncertainty principle: the upper level exists on average for just $1.6$ nanoseconds and, by the energy-time relation, its energy cannot be defined any better than this. Comparing the two relative widths confirms that they are equal:

$$
\begin{aligned}
\frac{\Delta\nu}{\nu} &= \frac{9.972 \times 10^{7}\,\text{Hz}}{2.466 \times 10^{15}\,\text{Hz}} \approx 4.04 \times 10^{-8} \\[6pt]
\frac{\Delta\lambda}{\lambda} &= \frac{4.92 \times 10^{-15}\,\text{m}}{1.2157 \times 10^{-7}\,\text{m}} \approx 4.05 \times 10^{-8}
\end{aligned}
$$

The small difference in the last digit is due only to rounding. The range of energies corresponding to the width of the line is:

$$
\Gamma = \frac{\hbar}{\tau} = \frac{1.0546 \times 10^{-34}\,\text{J\,s}}{1.596 \times 10^{-9}\,\text{s}} \approx 6.61 \times 10^{-26}\,\text{J} \approx 4.1 \times 10^{-7}\,\text{eV}
$$

about forty billionths of the energy of the photon emitted when the electron drops from the second level to the ground state, which is $10.2\,\text{eV}$. It is once again the same relative width found in frequency and in wavelength:

$$
\frac{\Gamma}{E} = \frac{4.12 \times 10^{-7}\,\text{eV}}{10.2\,\text{eV}} \approx 4.04 \times 10^{-8}
$$

The reason is the relation $E = h\nu$: energy is proportional to frequency, so $\Gamma/E = h\,\Delta\nu/(h\,\nu) = \Delta\nu/\nu$, because the Planck constant cancels out.

The natural linewidth is tiny even compared with the other effects at work in a star. In a stellar atmosphere at $10{,}000\,\text{K}$, hydrogen atoms move in all directions, and the Doppler effect[^doppler] shifts the wavelength of each photon by a different amount. The full width at half maximum of a line broadened in this way depends on how the velocities of the atoms along the line of sight are distributed. These velocities follow a Gaussian, whose full width at half maximum is $v = \sqrt{8 \ln 2\; k_B T / m_H}$, where $k_B$ is the Boltzmann constant[^boltzmann], $m_H$ the mass of the hydrogen atom, and $\ln 2 \approx 0.693$ the natural logarithm of $2$, a factor that comes from calculating the width at half maximum:

$$
v = \sqrt{\frac{8 \times 0.693 \times 1.381 \times 10^{-23}\,\text{J/K} \times 10^{4}\,\text{K}}{1.674 \times 10^{-27}\,\text{kg}}} \approx 2.139 \times 10^{4}\,\text{m/s}
$$

and is equal to:

$$
\Delta\lambda_D = \lambda\, \frac{v}{c} = 1.2157 \times 10^{-7}\,\text{m} \times \frac{2.139 \times 10^{4}\,\text{m/s}}{2.998 \times 10^{8}\,\text{m/s}} \approx 8.67 \times 10^{-12}\,\text{m}
$$

[^doppler]: The **Doppler effect** is the change in the wavelength of radiation caused by the motion of the source along the line of sight: the wavelength gets shorter if the source is approaching and longer if it is receding, in proportion to the ratio between the source's velocity and the speed of light.

[^boltzmann]: The **Boltzmann constant** $k_B$ bridges temperature and energy. It is measured in joules per kelvin ($\text{J/K}$) and acts as a conversion factor: multiplied by an absolute temperature, it turns it into an energy. The product $k_B T$ gives the order of magnitude of the kinetic energy of a particle in a gas at temperature $T$. Since 2019 its value has been fixed by definition at $k_B = 1.380649 \times 10^{-23}\,\text{J/K}$.

Thermal motion broadens the line about $1{,}800$ times more than the uncertainty principle does. The velocity $v$ scales as the square root of the temperature, so the Doppler width also scales as $\sqrt{T}$: as the gas cools, the line narrows. To find the temperature at which the Doppler width drops to the natural linewidth, it is enough to multiply $10{,}000\,\text{K}$ by the square of the ratio between the two widths:

$$
T = 10{,}000\,\text{K} \times \left(\frac{4.92 \times 10^{-15}\,\text{m}}{8.67 \times 10^{-12}\,\text{m}}\right)^2 \approx 3.2 \times 10^{-3}\,\text{K}
$$

that is, about three thousandths of a kelvin, a temperature far lower than that of any astronomical object, reachable only in the laboratory. The natural linewidth, on the other hand, does not depend on temperature: it is the fundamental lower limit on the width of every spectral line.

{{< figura 
src="immagini/lyman-alfa-larghezza-en.svg" 
width="80%"
alt="At the top, the natural profile of the Lyman-alpha line, about 100 megahertz wide; at the bottom, on a logarithmic scale, the width due to thermal motion as a function of gas temperature, which is about 176 gigahertz at 10,000 kelvin and drops to the natural linewidth only at around three thousandths of a kelvin"
caption="The Lyman-alpha line of hydrogen. **At the top**, the profile due to the natural linewidth alone, calculated with the formula $\Delta\nu = 1/(2\pi\tau)$ from the mean lifetime of the upper level: about $100$ megahertz at half maximum. **At the bottom**, the width due to the thermal motion of the atoms (Doppler broadening) as a function of gas temperature, with both axes on a logarithmic scale: at $10{,}000$ kelvin it is about $176$ gigahertz, nearly $1{,}800$ times the natural linewidth, and it matches the natural linewidth only at around three thousandths of a kelvin. Credit: Michele Diodati/Claude" >}}

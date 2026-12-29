
## Expert consensus and history

**This interpretation is mine alone, and is at odds with the rest of expert community, as far as I know.** Specifically, "redistribution" isn't presented elsewhere, and "time-shift denial" contradicts established narrative. If others also say it, I'm happy to be informed.

In the following I present what history I know that includes my interactions with top scattering researchers and students of Stephane Mallat (who invented scattering).

The "shift-invariance" narrative includes both, exact invariance over $T$, and approximate. I present and refute both.

I [joined](https://github.com/kymatio/kymatio/pull/674) Kymatio efforts to implement JTFS in March 2021, ended up implementing it almost entirely myself, and parting ways later. I spent around a year in their Discord and Github, where I spoke with Vincent Lostanlen, Michael Eickenberg, Edouard Oyallon, and Joakim Anden. I discussed by far the most with Vincent, sometimes productively, and I'm grateful for his overall efforts.

### (A): $T$ is about shift-invariance, and $\phi(t)$'s time support

**(1)** Vincent and Michael were surprised to see $T$ in relation to $\phi(t)$ in a plot. Others either didn't see or didn't comment.

**(2)** Vincent claimed scattering is invertible within a global time shift $T$. This would obviously follow from scattering being invariant to global time shifts by $T$.

**(3)** One of them (I won't name) reasoned, in context of explaining $T$, essentially, "Gauss is infinite support, so...". Even after the notion of "effective support" was mentioned.

**(4)** Joakim and Mallat's [Deep Scattering Spectrum](https://arxiv.org/abs/1304.6763) refers to $T$ as "support", and writes

<img src="https://i.stack.imgur.com/qbyvx.png" width="400">

As I show in Appendix A, their subsampling is **off by a factor of 4** to avoid aliasing if we remain faithful to code's intent, or by 2 if following the paper's narrative. Their $T$ is motivated and defined in time domain, and is stated to measure shift-invariance, and never anything else. Temporal variability invariance is neither mentioned nor is their $T$ compatible with it.

**(5)** MATLAB concurs with (4). I ran an identical investigation on MATLAB's `waveletScattering` and found subsampling off by a factor of x1.6-2 (depending on configuration); depending on one's standards, the 1.6 isn't really off. However, $T$ isn't the subsampling factor (off by x4 on how much it should subsample). I also directly confirmed with its author that $T$ is meant to denote support (which it does implement faithfully), and is meant to impose shift-invariance.


**(6)** Mallat's founding paper, [Group Invariant Scattering](https://arxiv.org/abs/1101.2286v1), mentions neither $T$ nor "scale of invariance", and all key theorems are derived for $T=\infty$. 

There's only $J$, and two statements on invariance: (A) simple integration (global time averaging, $T=\infty$) is translation invariant. That's true in every sense. (B) Windowed scattering (non-global) _converges to_ global scattering as $J\rightarrow\infty$ (and note it's always taken $T=2^J$), which to me is a trivial restatement of (A) but it takes proving. The only other description is that _"convolution with $\phi_J(t)$ localizes the scattering transform over spatial domains of size proportional to $2^J$"_.

<hr>

To those familiar with scattering, none of this is news. My goal isn't just to show it's not a "mis-speech", but that the established position contradicts and is incompatible with my own.


Worth mentioning, there _is_ acknowledging of variability reduction by scattering (e.g. [Irene Waldspurger](https://arxiv.org/abs/1605.07464)), but it's a long shot from my full take, and discussion of "redistribution" is still absent. Finally,

**(7)** The [Kymatio paper](https://arxiv.org/abs/1812.11214) makes no descriptions about $T$. Also, some of the mentioned Kymatio members  referred to $T$'s mapping to $\phi(t)$'s sigma as a "magic number", numerous times, and at least one expressed regret.

All considered, Kymatio's $T$ matching mine is explained by one of the two: pure coincidence, or deliberate tying of $T$ to the subsampling factor that avoids aliasing. If latter, clearly not everyone was on same page. ScatNet already sought to avoid aliasing, but perhaps they simply made an error. Either way, alias avoidance is a common discretization technical point with no further interpretation; the Kymatio docs still spoke of "scale of invariance", and nothing else. 

None of these works point to my theoretical justification, and of course contradict it on shift-invariance. Thus I say "**my** definition", even if I took the code straight out of Kymatio.

### (B): The shift-invariance is approximate

**(1)** Deep Scattering Spectrum calls the spectrogram shift-invariant:

<img src="https://i.stack.imgur.com/IU2nH.png" width="400">

and

<img src="https://i.stack.imgur.com/bfYi5.png" width="400">

Here, two specs are introduced: (a) the "invariance" is approximate, (b) the invariance is over an interval much smaller than $T$.

(a) is at best sloppy terminology. (b) is one of two things: (1) false advertising, in that subsequent descriptions write "invariance on order of $T$"; (2) not pertaining to scattering, only to spectrogram.

Concerning (b2), it's true of neither. It's much worse for STFT in that the spectrum of spectrogram is unbounded, unlike scattering's. Lowpassing isn't CWT's replacement for STFT's fixed resolution, it's an upgrade, for sought-after purposes.

### (C): The shift-invariance is exact

**(1)** "Shift-**invariance**". It's in the name.

It's true that, I've not seen anywhere written that it's exact, except of course in the name itself.

Some may argue, it's a benign engineering stub. Here I remind, **A2**: a top scattering researcher, with a Ph. D thesis that extends time scattering, and a dozen of publications on scattering, believed that scattering is strictly shift-invariant by $T$. If that's not a case for awful framing, I don't know what is.

There's a simple explanation to the phenomenon. "Scattering", as developed by Mallat, _is_ shift-invariant. What Mallat called "windowed scattering" was shortened to "scattering" in practice, yet there's far fewer theorems for windowed scattering. It makes intuitive sense to think, with an appropriately defined $T$, a Gaussian blur imposes at least approximate shift invariance. And,

**(2)** ScatNet tests ([test/](https://github.com/scatnet/scatnet/tree/master/test/), [unittest/](https://github.com/scatnet/scatnet/tree/master/unittest)) and Kymatio${}^1$ tests have no tests for shift-invariance.

So, the line of reasoning ended at that broad intuition. When I opened a Github Issue in Kymatio on [Measuring invariants](https://github.com/kymatio/kymatio/discussions/711), the response wasn't definitive and it has changed. Later I wrote such a test, based on referenced Mallat's equations. They clearly showed relative distance far above invariance. Vincent's statement on "invertibility within shift $T$" came _after_. 

So, even if one acknowledges that the invariance isn't exact, it's not enough to stop thinking of its implications as if it were exact. In absence of loud and clear clarification where the term is used, terminology "sloppiness" is better described as "abuse".

<sub>1: That's at the time. Now there is a test, mine.</sub>



### Rebuttal: (A), (C)

Here.

### Rebuttal: (B)

**(2)** We note another piece, from Deep Scattering Spectrum:

<img src="https://i.stack.imgur.com/Io1L9.png" width="400">

Indeed the paper is very consistent in writing *"locally"*. It's never explicitly defined, but there's two interpretations: (a) scattering is invariant to _local_ shifts, i.e. $T < \infty$; (b) scattering is _locally invariant_ to local shifts.

Once (a) is shown, (b) automatically follows, since "locally invariant" just means the measure is applied over a subset of the signal, and any such subset is also a standalone signal. Still, I show it for each.

(a) is shown here. To reinforce the case, consider a signal with a segment that's just a zero-padded unit impulse, and pad length is greater than the effective support of all filters. If unit impulse is somehow an "exception" (which already invalidates the claim), this shows that the local measure can also fail.


I will now show (b). For this I define two distance measures, $D^{1d}(\lambda)$ and $D^{2d}(\tau)$, described in Appendix B. In summary, $D^{1d}$ is so we get an idea of the best case, worst case, and average scenario of distances due to shifts, on per-coefficient basis. $D^{2d}$ is so we get an idea of what happens with the entire scattering output over a time interval. $D^{1d}$ is more for "debug info", $D^{2d}$ is what "locally invariant" would actually mean.

Below are results for clean audio (`librosa.load(librosa.ex('trumpet'))`), first & second order scattering, with signal length $N=32768$ samples, lowpass $T=N$ (following ScatNet's definition), and shift $c=T/4$. The window of measurement (i.e. $\tau_0, \tau_1$) is over $[T/4, N - T/4]$ with respect to the input (which spans $[0, N]$), to be more favorable${}^1$:

<img src="https://i.stack.imgur.com/xxvaV.png">

  - Blue, orange, green = `max`, `min`, and `mean`. 
  - Red horizontal line = goal, relative Euclidean distance of $0.01$.

The orange curve on right may look like success, but it's the best case scenario. The claim by scattering is for the _blue_ curve to be below the red line (rather, purple, but idea's worst case).

Now with $c=T/40$, with only the favorable interval:

<img src="https://i.stack.imgur.com/AKyPE.png">

The best case succeeds, the worst case (of the already favorable case) doesn't. Now $T/400$:

<img src="https://i.stack.imgur.com/hGb04.png">

Finally, success.

So, for a 1 minute signal, if we want invariance over 1 second, we require a lowpass over 6.7 minutes. After "invariance" is clarified, some users may be content with $0.1$ as the distance threshold instead of $0.01$; then we require a lowpass over 40 seconds.

Here I went out of my way to make the best possible pragmatic case in favor of shift-invariance. There's also dependence on the quality factor, which I've also chosen favorably. If there's temptation to use a different threshold for validation, just a reminder that _a top scattering researcher_ was fooled.

There is no shift-invariance. There is shift-insensitivity, and that's already good.

<sub>1: in short, the main driver of distance due to shifts is whether unaveraged coefficients are locally time-limited. So, stay clear of edges, which expose finiteness</sub>


### If there _is_ some $T$ for any $c$, why not just use that?

As mentioned earlier, the resulting lowpass is tremendous relative to $c$. This introduces three problems: 

  1. Avoiding boundary effects will require padding by x10+ the input's length for most $c$, skyrocketing compute expense
  2. The loss of information due to unpadding grows
  3. The $T$ to $c$ relationship breaks down for $T > kN$ ($k$ depends on how $T$ is defined), per finiteness of $x$ and log behavior of Gaussian (as described here TODO), and the $T$ requirement quickly begins to shrink. This means that for some large $c_0$, invariance to $2c_0$ is achieved with much less than $2T$. It makes distances due to $2c_0$ quite close to qualifying for the same threshold of "invariance", such that there's no meaningful difference between being invariant to $c_0$ and $2c_0$. This also makes it difficult to target a given $c$ past some point. At that point it makes the most sense to go straight for global averaging and achieve actual and total shift-invariance. That "point" is $T=4N$ per ScatNet (rather 4.24), and $T=N$ per my library.


### Side-point: warp-stability

Vincent stated to me, and in his Ph.D dissertation, that warp stability is conditional upon $Q$.

Joakim and Mallat in DSS claim it's conditional upon $T$.

I disagree with both. The line of reasoning for both these claims is perfectly consistent with that of "scale of invariance": the idea that there's some sharp cutoff, a discontinuous behavior, in the very deliberately smooth Gaussian lowpass filter.

Mallat's GIS claims neither; it's possible Mallat glossed over Joakim's claim. Joakim and Mallat also haven't replied to my e-mail request for clarification. I followed Mallat's derivation of warp stability in full; I'll spare showing it all, but there's no mention of $Q$ or $T$, except in the way I had suspected:

<img src="https://i.stack.imgur.com/zuiid.png" width="500">

$h$ refers to the filterbank, and $C$ is the constant of proportionality in the theorem. Indeed, the upper bound has _proportionality dependence_ on $Q$ and $T$, as these control the widths of the filters. The theorem doesn't "stop working" past a certain shift $\propto T$ or warp $\propto Q$, it just stops being useful. It only stops working in the exact criterion mentioned in the theorem, which does correspond to discontinuous behavior: time reversal.


<hr>

### Appendix A

Striding by "half overlap" already sounds off, worst case if $T$ denotes _support_, but we can't tell from text alone. Looking into [ScatNet code](https://github.com/scatnet/scatnet/blob/v0.2/filters/morlet_filter_bank_1d.m#L53) (which the paper's linked site points to), we see `sigma0` defined more than 10 times as liberally as in Kymatio. This alone isn't enough as there's further modifications, so we inspect the lowpass filter (in frequency, trimmed) and the output directly:

<img src="https://i.stack.imgur.com/vFNRq.png">

Filter length is 32768, so per my definition, this lowpass is $T \approx 32768/128 = 256$. Signal length is 16384. ScatNet's output length is $8$, my definition's is $16384/T = 64$.

Since I've not fully understood the code, to be absolutely sure there's no other explanation, I check the first order impulse response (in time) with maximum oversampling - ScatNet vs my library:

<img src="https://i.stack.imgur.com/QWtFP.png">

Skipping some steps ahead, I reproduced ScatNet's $\phi(t)$ in my library, and more precisely, it has $T=483$. Length 8 output requires $16384/8=2048$: a x4.24 mismatch. **ScatNet is subsampling by 4 on a full-band signal!**

Lastly, we check what it looks like in time domain. Here we must distinguish between what $T$ should be (according to me) and what ScatNet thinks it is - to which we refer to the cited excerpt. It strides by $T/2$ instead of by $T$, and indeed the code defaults to (which is what the paper uses) `oversampling=1`. ScatNet vs mine:

<img src="https://i.stack.imgur.com/PMpBu.png">

Hence $T$ isn't the effective support either. It really doesn't fall under any precise metric. My best shot at reading intent:

  1. "half overlapping" is motivated by the STFT rule of thumb, which would make $T$ a very liberally (but not outlandishly) thresholded effective support. Also note that in some applications it's acceptable to call "cutoff" -3dB, which is 0.71, which I _do_ consider outlandish here, so by that standard their "support" is far safer.
  2. That it's called "oversampling", firstly, disqualifies $T$ as the subsampling factor, but is also either plain wrong or assumes an excessively liberal expected input bandwidth. 
  3. The paper does state intent of _"avoiding aliasing"_, yet later cites aliasing as the main source of error in inversion, meaning it's really "reducing" aliasing (i.e. making it far from negligible).
  4. The paper repeatedly writes _"duration on order of $T$"_, implying a time-domain definition.
  5. And of course, the paper heavily touts shift-invariance, and measures it by $T$: _"The interval of time-shift invariance is defined
by the size of the time averaging window $\phi$"_, and _"scattering transform ... is computed along time, over half-overlapping windows of size $T$"_. Recall from earlier, that even my much more conservative $T$ yields completely unacceptable distances for "shift invariance".

### Appendix B


$$
D_{Sx, Sx_c;I,\tau_0,\tau_1}^{\text{1d}}(\lambda) = 
\texttt{stat}_\tau \left\{
\texttt{rel_l2}_t \left\{
Sx(\lambda, t)\Pi_I(\tau), Sx_c(\lambda, t)\Pi_I(\tau)
\right\}
\right\},
$$
$$
\begin{align}
& \texttt{stat}(\cdot)\ \text{is one of: }
\ \inf (\cdot),\ \sup (\cdot),\  \overline{(\cdot)},\ 
\text{over}\ \tau_0 \leq \tau \leq \tau_1
\\
& \texttt{rel_l2}_t(a, b) = \|a - b\|_t / \|a\|_t, 
\\
& \Pi_I(\tau) = \Pi\left(\frac{t - \tau}{I}\right)
\tag{1}
\end{align}
$$

where the three $\texttt{stat}_\lambda$ ("statistics") are simply the max (infimum), min (supremum), and mean of input along $\lambda$; $\|\cdot\|_t$ is the L2 norm along $t$, $\sqrt{\int_{-\infty}^{\infty}|f(\lambda, t)|^2 dt}$ (which becomes Euclidean distance when applied on a difference); $\Pi$ is the [rectangle function](https://www.wikiwand.com/en/Rectangular_function); and $Sx$ and $Sx_c$ are scatterings of $x(t)$ and $x(t - c)$.

$$
D_{Sx, Sx_c;I,\tau_0,\tau_1}^{\text{2d}}(\tau) = 
\texttt{rel_l2}_{\lambda, t} \left\{
Sx(\lambda, t)\Pi_I(\tau), Sx_c(\lambda, t)\Pi_I(\tau)
\right\},\\
\tau_0 \leq \tau \leq \tau_1
\tag{2}
$$


These look fairly complicated, but the idea is simple - distances over subintervals:

   - In $(1)$, we compute distance over a time interval of size $I$, for every 1D scattering coefficient with center frequency (or path) $\lambda$ separately. This time interval is centered over every point from $\tau_0$ to $\tau_1$ (a sweep). In code, that's `rel_l2(a[:, slc], b[:, slc])`, where `slc = slice(tau - interval//2, tau + interval//2)`. The result is a 2D array, as in `out[lambda, tau]`. Then we compute one of the statistics over `tau`, e.g. `out = max(out, axis=1)`.
 - In $(2)$, we do a 2D version of this without a "stats" (summarizer) function, instead `rel_l2` is taken over a 2D slice: so instead of `a` and `b`, which are 1D slices of `Sx` and `SxT`, we do `Sx[:, slc]` and `SxT[:, slc]`.

<hr>

### Code

Available at Github. TODO
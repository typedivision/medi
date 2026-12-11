---
theme: default
title: Welcome to Slidev
class: text-center
transition: slide-left
comark: true
---

# Mathematik im Alltag

## Wie ein Medikament wirkt

---
layout: two-cols-header
layoutClass: gap-10 grid-cols-[2fr_3fr]!
clicks: 2
---

<h1 class="text-center">Aufnahmephase</h1>

::left::

<ClickVideo src="asterix.webm" poster="asterix.jpg" :play="$clicks >= 1" class="mt-10" />

::right::

- Die Blutkonzentration nimmt linear zu

<PlotlyLine :play="$clicks >= 1" :delay="1800" class="mt-4 w-11/12" />

<div v-click="2" class="mt-2 text-center text-2xl">

$$
c_{Aufnahme} = g(t) = a \cdot t
$$

</div>

---
layout: two-cols-header
layoutClass: gap-10 grid-cols-[2fr_3fr]!
clicks: 2
---

<h1 class="text-center">Abbauphase</h1>

::left::

<ClickVideo src="asterix2.webm" poster="asterix2.jpg" :play="$clicks >= 1" class="mt-10" />

::right::

- Die Blutkonzentration nimmt gleichzeitig exponentiell ab

<PlotlyLine :play="$clicks >= 1" mode="decay" duration=150 class="mt-4 w-11/12" />

<div v-click="2" class="mt-2 text-center text-2xl">

$$
c_{Abbau} = h(t) = e^{-k \cdot t}
$$

</div>

---
layout: two-cols-header
layoutClass: gap-10 grid-cols-[2fr_3fr]!
clicks: 2
---

<h1 class="text-center">Konzentration als Produkt</h1>

::left::

<div class="mt-2 text-center text-2xl">

$$
\begin{aligned}
c = f(t) &= g(t) \cdot h(t) \\[1.2em]
     &= a \cdot t \cdot e^{-k \cdot t}
\end{aligned}
$$

</div>

::right::

<PlotlyMax :play="$clicks >= 1" :derivative="$clicks >= 2" class="w-11/12" />

<div v-click="2" class="mt-2 text-center text-2xl">

$$
f'(t_{\max}) = 0
$$

</div>

---
layout: two-cols-header
class: grid-cols-[minmax(0,3fr)_minmax(0,2fr)]!
clicks: 5
---

<style>
.katex-display {
  margin: 0 0 !important;
}
</style>

<h1 class="text-center">Produktregel am Beispiel</h1>

::left::

<div v-click="1">

**Produktregel:** Ist $f = u \cdot v$, dann gilt

$$ f' = u' \cdot v + u \cdot v' $$

</div>

<div v-click="2">

**Faktoren wählen** ($a$ bleibt als Faktor stehen):

$$ \textcolor{#3b82f6}{u(t) = t} \qquad \textcolor{#ef4444}{v(t) = e^{-kt}} $$

</div>

<div v-click="3">

**Einzeln ableiten** (bei $v'$ greift die Kettenregel):

$$ \textcolor{#3b82f6}{u'(t) = 1} \qquad \textcolor{#ef4444}{v'(t) = -k\, e^{-kt}} $$

</div>

<div v-click="4">

**Einsetzen:**

$$ f'(t) = a \left( \textcolor{#3b82f6}{1} \cdot \textcolor{#ef4444}{e^{-kt}} + \textcolor{#3b82f6}{t} \cdot \textcolor{#ef4444}{(-k)\, e^{-kt}} \right) $$

</div>

<div v-click="5">

**$e^{-kt}$ ausklammern:**

$$ f'(t) = a\,(1 - k t)\,e^{-kt} $$

</div>

::right::

<div class="text-center text-xl mb-4">

$c = f(t) = a \cdot t \cdot e^{-kt}$

</div>

<PlotlyMax :play="false" :derivative="$clicks >= 5" :a="1" :k="1" class="mt-16 w-11/12" />

<div v-click="5" class="mt-2 text-center text-sm">

$f'(t) = 0 \;\Rightarrow\; 1 - kt = 0 \;\Rightarrow\; t_{\max} = \frac{1}{k}$

</div>

---
theme: default
title: Mathematik im Alltag
class: text-center
transition: slide-left
comark: true
---

# Mathematik im Alltag

## Wie ein Medikament wirkt:

## Aufnahme, Abbau, stärkste Wirkung

---
layoutClass: gap-10
class: text-2xl flex flex-col justify-center
---

# Leitfragen

- Wie ist der Verlauf der Blutkonzentration eines Medikaments über die Zeit?
- Zu welchem Zeitpunkt ist die Konzentration am höchsten?
- Welche Parameter beeinflussen den Verlauf der Konzentration?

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

<PlotlyLine :play="$clicks >= 1" mode="decay" :duration="150" class="mt-4 w-11/12" />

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

<div v-click="2" class="mt-8 text-2xl">

Es gilt:

$$
f'(t_{\max}) = 0
$$

</div>

::right::

<PlotlyMax :play="$clicks >= 1" :derivative="$clicks >= 2" class="w-11/12" />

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

$$ \textcolor{#3b82f6}{u(t) = t} \qquad \textcolor{#ef4444}{v(t) = e^{-kt}} $$

</div>

<div v-click="3">

**Einzeln ableiten** (bei $v'$ greift die Kettenregel):

$$ \textcolor{#3b82f6}{u'(t) = 1} \qquad \textcolor{#ef4444}{v'(t) = -k\, e^{-kt}} $$

<div class="bubble text-sm" v-click="[3, 4]" absolute>

**Kettenregel:** $f(t)=F(G(t)) \Rightarrow f'(t) = F'(G(t)) \cdot G'(t)$

Hier: äußere Funktion $F(x) = e^x$, innere $G(t) = -kt$.

Also $v' = e^{-kt} \cdot (-k)$.

</div>

</div>

<div v-click="4">

**Einsetzen:** ($a$ bleibt als Konstante stehen):

$$ f'(t) = a \left( \textcolor{#3b82f6}{1} \cdot \textcolor{#ef4444}{e^{-kt}} + \textcolor{#3b82f6}{t} \cdot \textcolor{#ef4444}{(-k)\, e^{-kt}} \right) $$

</div>

<div v-click="5">

**$e^{-kt}$ ausklammern:**

$$ f'(t) = a\,(1 - k t)\,e^{-kt} $$

</div>

::right::

<div class="text-center text-xl">

$c = f(t) = a \cdot t \cdot e^{-kt}$

</div>

<PlotlyMax :play="false" :derivative="$clicks >= 5" :a="1" :k="1" class="mt-2 w-11/12" />

<div v-click="5" class="mt-2 text-center">

$f'(t) = 0 \;\Rightarrow\; 1 - kt = 0 \;\Rightarrow\; \textcolor{#ef4444}{t_{\max} = \frac{1}{k}}$

</div>

---
layoutClass: gap-10
class: text-2xl flex flex-col justify-center [&_p]:leading-relaxed [&_li]:leading-relaxed
clicks: 1
---

<h1 class="text-center">Anwendung</h1>

<div class="mt-4 max-w-[80%] mx-auto">

Eine Person bekommt ein Medikament, das bei der Einnahme mit $7,5\,\frac{mg}{h}$ aufgenommen wird.
Gleichzeitig werden jede Stunde $15\%$ des Wirkstoffs abgebaut.

<div v-click="1" class="mt-6">

1. Bestimme die Funktion, welche die Konzentration $c$ des Medikaments nach $t$ Stunden beschreibt.

2. Bestimme, wann die Konzentration am höchsten ist.

3. Bestimme die maximale Konzentration.

</div>

</div>

---
layout: two-cols-header
layoutClass: gap-10
class: grid-cols-[minmax(0,3fr)_minmax(0,2fr)]!
clicks: 1
---

<h1 class="text-center">Lösung</h1>

::left::

**1. Funktion:**

Pro Stunde bleiben 85 % übrig, also $e^{-k} = 0{,}85$:

$k = -\ln(0{,}85) \approx 0{,}1625$

$c(t) = 7{,}5 \cdot t \cdot e^{-0{,}1625 \cdot t}$

<div v-click="1" class="mt-4">

**2. Maximum:**

$t_{\max} = \frac{1}{k} = \frac{1}{0{,}1625} \approx 6{,}2\,\text{h}$

$c(t_{\max}) = 7{,}5 \cdot 6{,}2 \cdot e^{-0{,}1625 \cdot 6{,}2} \approx 17{,}0\,\text{mg}$

</div>

::right::

<PlotlyMax :play="$clicks >= 1" :a="7.5" :k="0.1625"
  x-label="Zeit (t)"
  y-label="Konzentration (c)"
  t-label="t<sub>max</sub> = 6,2 h"
  c-label="c<sub>max</sub> = 17,0 mg"
  class="w-11/12"
/>

---
layout: two-cols-header
layoutClass: gap-10
class: grid-cols-[minmax(0,1fr)_minmax(0,1fr)]! text-lg [&_p]:leading-relaxed [&_li]:leading-relaxed
---

<h1 class="text-center">Ausblick</h1>

::left::

## Einfaches Modell

$$
c(t) = a \cdot t \cdot e^{-kt}
$$

- Die Konzentration **steigt zuerst, erreicht ein Maximum und fällt dann ab** (passt gut zur Realität)
- Das Maximum lässt sich mit der Produktregel einfach bestimmen
- Die Dosis kommt nicht direkt vor

::right::

<div v-click="1">

## Bateman-Funktion

Realistischer ist ein Modell mit **getrennten Raten** für Aufnahme $k_a$ und Abbau $k_e$ und der Dosis $D$:

$$
c(t) = \frac{D\,k_a}{k_a - k_e}\left(e^{-k_e t} - e^{-k_a t}\right)
$$

Je schneller die Aufnahme im Vergleich zum Abbau, desto früher und höher liegt das Maximum.

</div>

---
layoutClass: gap-10
class: text-center flex flex-col justify-center
---

# Vielen Dank!

<img src="/troubadix.png" class="mx-auto h-80 mt-6" />

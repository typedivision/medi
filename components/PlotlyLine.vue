<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import Plotly from 'plotly.js-dist-min'

const props = defineProps({
  play: { type: Boolean, default: false },
  duration: { type: Number, default: 60 },
  mode: { type: String, default: 'linear' }, // 'linear' | 'decay'
  lambda: { type: Number, default: 0.8 },
  delay: { type: Number, default: 0 },
})

const el = ref(null)
let timer = null

const N = 40
const xs = Array.from({ length: N + 1 }, (_, i) => (i * 4) / N)
const ys = xs.map((x) =>
  props.mode === 'decay' ? 60 * Math.exp(-props.lambda * x) : 15 * x,
)
//const ytitle = props.mode === 'decay' ? 'Konzentration (h)' : 'Konzentration (g)'
const ytitle = 'Konzentration (c)'

const textColor = 'rgba(128,128,128,0.9)'
const gridColor = 'rgba(128,128,128,0.25)'

const layout = {
  autosize: true,
  paper_bgcolor: 'rgba(0,0,0,0)',
  plot_bgcolor: 'rgba(0,0,0,0)',
  margin: { l: 55, r: 20, t: 10, b: 50 },
  font: { color: textColor, size: 14 },
  showlegend: false,
  xaxis: {
    title: { text: 'Zeit (t)' },
    range: [0, 4.2],
    showticklabels: false,
    dtick: 1,
    gridcolor: gridColor,
    zerolinecolor: textColor,
    fixedrange: true,
  },
  yaxis: {
    title: { text: ytitle },
    range: [0, 65],
    showticklabels: false,
    gridcolor: gridColor,
    zerolinecolor: textColor,
    fixedrange: true,
  },
  annotations: [
    {
      x: 4.4, y: 0, ax: 0, ay: 0,
      xref: 'x', yref: 'y', axref: 'x', ayref: 'y',
      showarrow: true,
      arrowhead: 5,
      arrowsize: 2,
      arrowwidth: 1,
      arrowcolor: textColor,
    },
    {
      x: 0, y: 68, ax: 0, ay: 0,
      xref: 'x', yref: 'y', axref: 'x', ayref: 'y',
      showarrow: true,
      arrowhead: 5,
      arrowsize: 2,
      arrowwidth: 1,
      arrowcolor: textColor,
    },
  ],
}

const trace = (x, y) => ({
  x,
  y,
  type: 'scatter',
  mode: 'lines', // 'lines+markers',
  line: { color: '#3b82f6', width: 4 },
  marker: { color: '#3b82f6', size: 9 },
})

async function reset() {
  clearTimeout(timer)
  if (!el.value) return
  // Leerer Plot: nur Achsen und Gitter
  await Plotly.react(el.value, [trace([], [])], layout, {
    displayModeBar: false,
    responsive: true,
  })
}

async function start() {
  await reset()
  await new Promise((resolve) => { timer = setTimeout(resolve, props.delay) })
  const frames = xs.map((_, i) => ({
    name: String(i),
    data: [{ x: xs.slice(0, i + 1), y: ys.slice(0, i + 1) }],
  }))
  await Plotly.addFrames(el.value, frames)
  Plotly.animate(el.value, frames.map((f) => f.name), {
    frame: { duration: props.duration, redraw: false },
    transition: { duration: 0 },
    mode: 'immediate',
  })
}

onMounted(async () => {
  await reset()
  if (props.play) start()
})

watch(
  () => props.play,
  (p) => (p ? start() : reset()),
)

onBeforeUnmount(() => {
  clearTimeout(timer)
  if (el.value) Plotly.purge(el.value)
})
</script>

<template>
  <div style="min-width: 0; overflow: hidden">
    <div ref="el" style="height: 240px; width: 100%" />
  </div>
</template>

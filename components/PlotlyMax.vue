<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import Plotly from 'plotly.js-dist-min'

const props = defineProps({
  play: { type: Boolean, default: false },       // Klick 1: Maximum
  derivative: { type: Boolean, default: false }, // Klick 2: Ableitung
  a: { type: Number, default: 1 },
  k: { type: Number, default: 1 },
  xLabel: { type: String, default: 't' },
  yLabel: { type: String, default: 'y' },
})

const el = ref(null)

const textColor = 'rgba(128,128,128,0.9)'
const blue = '#3b82f6'
const accent = '#ef4444'
const green = '#10b981'

const f = (t) => props.a * t * Math.exp(-props.k * t)
const df = (t) => props.a * (1 - props.k * t) * Math.exp(-props.k * t)

const tMax = 1 / props.k
const fMax = f(tMax)
const xEnd = 5 / props.k
const dfMin = df(2 / props.k) // Minimum der Ableitung: -a * e^-2

const N = 200
const xs = Array.from({ length: N + 1 }, (_, i) => (i * xEnd) / N)

const baseAxis = {
  showticklabels: false,
  ticks: '',
  showgrid: false,
  fixedrange: true,
}

function build() {
  const data = [
    {
      x: xs,
      y: xs.map(f),
      type: 'scatter',
      mode: 'lines',
      line: { color: blue, width: 4 },
      hoverinfo: 'skip',
    },
  ]
  const annotations = []

  if (props.play) {
    data.push({
      x: [tMax, tMax],
      y: [fMax, 0],
      type: 'scatter',
      mode: 'lines',
      line: { color: accent, width: 2, dash: 'dash' },
      hoverinfo: 'skip',
    })
    data.push({
      x: [tMax],
      y: [fMax],
      type: 'scatter',
      mode: 'markers',
      marker: { color: accent, size: 12 },
      hoverinfo: 'skip',
    })
    annotations.push({
      x: tMax, y: 0, xref: 'x', yref: 'y',
      yanchor: 'top', yshift: props.derivative ? -14 : -6,
      text: 't<sub>max</sub>',
      showarrow: false,
      font: { color: accent, size: 16 },
    })
  }

  if (props.derivative) {
    data.push({
      x: xs,
      y: xs.map(df),
      type: 'scatter',
      mode: 'lines',
      line: { color: green, width: 4 },
      hoverinfo: 'skip',
    })
    // Nullstelle der Ableitung
    data.push({
      x: [tMax],
      y: [0],
      type: 'scatter',
      mode: 'markers',
      marker: { color: accent, size: 12 },
      hoverinfo: 'skip',
    })
    annotations.push(
      {
        x: 2 / props.k, y: df(2 / props.k),
        xref: 'x', yref: 'y', xanchor: 'left', yshift: 20,
        text: "f′(t)", showarrow: false,
        font: { color: green, size: 16 },
      },
      {
        x: 3 / props.k, y: f(3 / props.k),
        xref: 'x', yref: 'y', xanchor: 'left', yshift: 16,
        text: 'f(t)', showarrow: false,
        font: { color: blue, size: 16 },
      },
    )
  }

  const yRange = [dfMin * 1.4, fMax * 1.25]
  // y-Achse: bei Ableitung nach unten erweitern
  /*
  const yRange = props.derivative
    ? [dfMin * 1.4, Math.max(props.a, fMax) * 1.1]
    : [0, fMax * 1.25]
  */
  const layout = {
    autosize: true,
    paper_bgcolor: 'rgba(0,0,0,0)',
    plot_bgcolor: 'rgba(0,0,0,0)',
    margin: { l: 45, r: 20, t: 20, b: 55 },
    font: { color: textColor, size: 14 },
    showlegend: false,
    xaxis: {
      ...baseAxis,
      title: { text: props.xLabel, standoff: 25 },
      range: [0, xEnd],
      zeroline: false,
      showline: false,
      //showline: !props.derivative, // sonst übernimmt die Nulllinie der y-Achse
      linecolor: textColor,
      linewidth: 2,
    },
    yaxis: {
      ...baseAxis,
      title: { text: props.yLabel, standoff: 10 },
      range: yRange,
      zeroline: true,
      zerolinecolor: textColor,
      zerolinewidth: 2,
      showline: true,
      linecolor: textColor,
      linewidth: 2,
    },
    annotations,
  }

  return { data, layout }
}

function render() {
  if (!el.value) return
  const { data, layout } = build()
  Plotly.react(el.value, data, layout, {
    displayModeBar: false,
    responsive: true,
  })
}

onMounted(render)
watch(() => [props.play, props.derivative, props.a, props.k], render)

onBeforeUnmount(() => {
  if (el.value) Plotly.purge(el.value)
})
</script>

<template>
  <div style="min-width: 0; overflow: hidden">
    <div ref="el" style="height: 260px; width: 100%" />
  </div>
</template>

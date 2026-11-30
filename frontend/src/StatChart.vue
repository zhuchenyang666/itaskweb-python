<script setup>
import { computed, ref, useId, watch } from 'vue'
const props = defineProps(['title','rows','label','value','kind','unit'])
const direction = ref('desc'), barList = ref(null)
const sortId = useId()
const values = computed(() => props.rows.map(r => Number(r[props.value]) || 0))
const max = computed(() => Math.max(1,...values.value))
const plot = ref(null), plotWidth = ref(740)
const plotLeft = 64, plotRight = 22
watch(plot, (element, _, onCleanup) => {
  if (!element) return
  const updateWidth = () => { plotWidth.value = Math.max(plotLeft + plotRight + 1, element.clientWidth) }
  const observer = new ResizeObserver(updateWidth)
  updateWidth()
  observer.observe(element)
  onCleanup(() => observer.disconnect())
}, { flush: 'post' })
const trendPoints = computed(() => values.value.map((value, index, all) => ({
  x: plotLeft + index / Math.max(1, all.length - 1) * (plotWidth.value - plotLeft - plotRight),
  y: 230 - value / max.value * 190,
})))
const points = computed(() => trendPoints.value.map(({ x, y }) => x + ',' + y).join(' '))
const bars = computed(() => {
  const entries = props.rows.map((row, i) => ({ label: row[props.label], value: values.value[i] }))
  if(direction.value === 'asc') entries.sort((a,b) => a.value - b.value)
  if(direction.value === 'desc') entries.sort((a,b) => b.value - a.value)
  return entries
})
function sortBy(next) {
  direction.value = next
  if(barList.value) barList.value.scrollTop = 0
}
function color(v) { return props.value === 'saturation' ? (v < .8 ? '#b59842' : v > 1 ? '#d32f2f' : '#267846') : '#459563' }
function display(v) { return props.unit === '%' ? (Number(v)*100).toFixed(1)+'%' : Number(v).toLocaleString('zh-CN',{maximumFractionDigits:1}) }
</script>
<template>
<section class="chart-section">
  <div class="chart-heading">
    <h2><svg viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path v-if="kind === 'line'" d="M3 4v16h18 M6 15l4-5 4 2 6-7" /><path v-else d="M4 4v16 M8 6h11 M8 12h7 M8 18h9" /></svg>{{ title }}</h2>
    <slot name="controls" />
    <div v-if="kind === 'bar' && rows.length > 1" class="chart-order" role="group" :aria-label="title + '排序'">
      <label><input type="radio" :name="sortId" value="asc" :checked="direction === 'asc'" @change="sortBy('asc')" />升序</label>
      <label><input type="radio" :name="sortId" value="desc" :checked="direction === 'desc'" @change="sortBy('desc')" />降序</label>
      <label><input type="radio" :name="sortId" value="none" :checked="direction === 'none'" @change="sortBy('none')" />不排序</label>
    </div>
  </div>
  <p v-if="!rows.length" class="subtitle">暂无数据</p>
  <template v-else>
    <svg v-if="kind === 'line'" ref="plot" class="trend-plot" :viewBox="'0 0 ' + plotWidth + ' 280'" role="img" :aria-label="title + '图表'">
      <defs><linearGradient :id="sortId + '-area'" x2="0" y2="1"><stop stop-color="#7b9d75" stop-opacity=".37" /><stop offset="1" stop-color="#7b9d75" stop-opacity=".03" /></linearGradient></defs>
      <line v-for="n in 5" :key="n" :x1="plotLeft" :y1="230-(n-1)*47.5" :x2="plotWidth-plotRight" :y2="230-(n-1)*47.5" stroke="#dfe8de" />
      <polygon :points="plotLeft + ',230 ' + points + ' ' + trendPoints.at(-1).x + ',230'" :fill="'url(#' + sortId + '-area)'" />
      <polyline :points="points" fill="none" stroke="var(--sage)" stroke-width="3" stroke-linejoin="round" />
      <text v-for="n in 5" :key="n" :x="plotLeft-10" :y="235-(n-1)*47.5" text-anchor="end">{{ display(max*(n-1)/4) }}</text>
      <g v-for="(point,index) in trendPoints" :key="index" class="trend-month">
        <circle :cx="point.x" :cy="point.y" r="5" :fill="color(values[index])" stroke="#fcfdf9" stroke-width="1.5"><title>{{ rows[index][label] }}：{{ display(values[index]) }}</title></circle>
        <text :x="point.x" y="260" text-anchor="middle">{{ String(rows[index][label]).slice(-2) }}月</text>
      </g>
    </svg>
    <div v-else ref="barList" class="bars">
      <div v-for="bar in bars" :key="bar.label" class="bar-row">
        <span>{{ bar.label }}</span>
        <div class="bar-track" aria-hidden="true"><div :style="{width:bar.value/max*100+'%',background:color(bar.value)}"></div></div>
        <b>{{ display(bar.value) }}{{ unit === '%' ? '' : unit }}</b>
      </div>
    </div>
  </template>
</section>
</template>
<style scoped>
.chart-section{min-width:0;padding:15px 16px;border:1px solid var(--line);border-radius:14px;background:var(--surface);container-type:inline-size}
.chart-heading{display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.chart-section h2{display:flex;align-items:center;gap:8px;font-size:16px;letter-spacing:0}
.chart-section h2 svg{flex:none;color:var(--sage)}
.chart-order{display:flex;flex-wrap:wrap;gap:3px;padding:3px;border-radius:8px;background:#edf2e9}
.chart-order label{display:flex;align-items:center;gap:4px;margin:0;padding:3px 5px;border-radius:5px;color:#435d4a;font-size:12px;font-weight:500;cursor:pointer}
.chart-order label:has(:checked){color:var(--sage-dark);background:#dbe8d8}
.chart-order label:hover{background:#e1ebdf}
.chart-order input{width:15px;height:15px;margin:0;padding:0;accent-color:#287646}
.trend-plot{display:block;width:100%;height:280px}
.trend-plot text{font:14px "Microsoft YaHei",sans-serif;fill:var(--muted)}
.bars{display:grid;grid-template-columns:fit-content(28%) minmax(0,1fr) max-content;column-gap:8px;max-height:320px;overflow:auto;padding-inline:2px;font-variant-numeric:tabular-nums}
.bar-row{grid-column:1/-1;display:grid;grid-template-columns:subgrid;align-items:center;padding-block:6px;font-size:13px}
.bar-row>span{justify-self:end;min-width:0;text-align:right;overflow-wrap:anywhere}
.bar-row b{text-align:right;font-weight:600}
.bar-track{height:8px;margin-inline-start:13px;background:#eaf0e6;border-radius:5px;overflow:hidden}
.bar-track div{height:100%;border-radius:inherit}
@container (max-width:460px){.trend-plot text{font-size:12px}}
@container (max-width:370px){.trend-month:nth-of-type(even):not(:last-child) text{display:none}}
</style>

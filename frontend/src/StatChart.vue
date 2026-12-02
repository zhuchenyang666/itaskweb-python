<script setup>
import { computed, ref, useId, watch } from 'vue'
const props = defineProps(['title','rows','label','value','kind','unit'])
const direction = ref('desc'), barList = ref(null)
const sortId = useId()
const values = computed(() => props.rows.map(r => Number(r[props.value]) || 0))
const isSaturationLine = computed(() => props.kind === 'line' && props.value === 'saturation')
const max = computed(() => Math.max(isSaturationLine.value ? 1.1 : 1, ...values.value))
const plot = ref(null), plotWidth = ref(740), hoveredIndex = ref(-1)
const plotLeft = 64, plotRight = 22
watch(plot, (element, _, onCleanup) => {
  if (!element) return
  const updateWidth = () => { plotWidth.value = Math.max(plotLeft + plotRight + 1, element.clientWidth) }
  const observer = new ResizeObserver(updateWidth)
  updateWidth()
  observer.observe(element)
  onCleanup(() => observer.disconnect())
}, { flush: 'post' })
const yFor = value => 230 - value / max.value * 190
const trendPoints = computed(() => values.value.map((value, index, all) => ({
  x: plotLeft + index / Math.max(1, all.length - 1) * (plotWidth.value - plotLeft - plotRight),
  y: yFor(value),
})))
const points = computed(() => trendPoints.value.map(({ x, y }) => x + ',' + y).join(' '))
const thresholds = computed(() => isSaturationLine.value ? [
  { value: 0.8, y: yFor(0.8), label: '80%', color: '#b59842' },
  { value: 1.0, y: yFor(1.0), label: '100%', color: '#c84b3e' },
] : [])
const hoveredPoint = computed(() => {
  const index = hoveredIndex.value
  if (index < 0 || index >= props.rows.length || !trendPoints.value[index]) return null
  const point = trendPoints.value[index], row = props.rows[index], val = values.value[index]
  const alignRight = point.x > plotWidth.value * 0.66
  return {
    index, x: point.x, y: point.y, row, value: val, alignRight,
    leftPct: (point.x / plotWidth.value * 100).toFixed(2) + '%',
    topPx: Math.max(12, Math.min(182, point.y - 16)),
  }
})
function columnBounds(index) {
  const pts = trendPoints.value
  if (!pts.length) return { x: plotLeft, width: 0 }
  const left = index === 0 ? plotLeft : (pts[index - 1].x + pts[index].x) / 2
  const right = index === pts.length - 1 ? plotWidth.value - plotRight : (pts[index].x + pts[index + 1].x) / 2
  return { x: left, width: Math.max(8, right - left) }
}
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
    <div v-if="kind === 'line'" class="trend-wrap" @mouseleave="hoveredIndex = -1">
      <svg ref="plot" class="trend-plot" :viewBox="'0 0 ' + plotWidth + ' 280'" role="img" :aria-label="title + '图表'">
        <defs><linearGradient :id="sortId + '-area'" x2="0" y2="1"><stop stop-color="#7b9d75" stop-opacity=".37" /><stop offset="1" stop-color="#7b9d75" stop-opacity=".03" /></linearGradient></defs>
        <line v-for="n in 5" :key="n" :x1="plotLeft" :y1="230-(n-1)*47.5" :x2="plotWidth-plotRight" :y2="230-(n-1)*47.5" stroke="#dfe8de" />
        <g v-for="line in thresholds" :key="line.label" class="trend-threshold">
          <line :x1="plotLeft" :y1="line.y" :x2="plotWidth-plotRight" :y2="line.y" :stroke="line.color" stroke-width="1.4" stroke-dasharray="5 4" stroke-opacity=".78" />
          <text :x="plotWidth-plotRight-4" :y="line.y-5" text-anchor="end" :fill="line.color" class="threshold-label">{{ line.label }}</text>
        </g>
        <polygon :points="plotLeft + ',230 ' + points + ' ' + trendPoints.at(-1).x + ',230'" :fill="'url(#' + sortId + '-area)'" />
        <polyline :points="points" fill="none" stroke="var(--sage)" stroke-width="3" stroke-linejoin="round" />
        <line v-if="hoveredPoint" :x1="hoveredPoint.x" y1="34" :x2="hoveredPoint.x" y2="230" stroke="var(--sage-300)" stroke-width="1.2" stroke-dasharray="3 3" />
        <text v-for="n in 5" :key="n" :x="plotLeft-10" :y="235-(n-1)*47.5" text-anchor="end">{{ display(max*(n-1)/4) }}</text>
        <g v-for="(point,index) in trendPoints" :key="index" class="trend-month">
          <circle v-if="hoveredIndex === index" :cx="point.x" :cy="point.y" r="10" :fill="color(values[index])" fill-opacity=".18" />
          <circle :cx="point.x" :cy="point.y" :r="hoveredIndex === index ? 6.5 : 4.8" :fill="color(values[index])" stroke="#fcfdf9" stroke-width="1.8" class="trend-dot" />
          <text :x="point.x" y="260" text-anchor="middle" :class="{ 'active-month': hoveredIndex === index }">{{ String(rows[index][label]).slice(-2) }}月</text>
          <rect :x="columnBounds(index).x" y="26" :width="columnBounds(index).width" height="214" fill="transparent" class="trend-hit" @mouseenter="hoveredIndex = index" />
        </g>
      </svg>
      <div v-if="hoveredPoint" class="trend-tooltip" :class="{ 'align-right': hoveredPoint.alignRight }" :style="{ left: hoveredPoint.leftPct, top: hoveredPoint.topPx + 'px' }">
        <div class="tooltip-title">{{ hoveredPoint.row[label] }}</div>
        <div class="tooltip-metric"><span class="tooltip-dot" :style="{ background: color(hoveredPoint.value) }"></span><span>饱和度</span><b>{{ display(hoveredPoint.value) }}</b></div>
        <div v-if="hoveredPoint.row.actualHours !== undefined" class="tooltip-sub">实际 {{ Number(hoveredPoint.row.actualHours).toLocaleString('zh-CN', { maximumFractionDigits: 1 }) }} h · 标准 {{ Number(hoveredPoint.row.expectedHours).toLocaleString('zh-CN', { maximumFractionDigits: 1 }) }} h</div>
      </div>
    </div>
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
.chart-section{min-width:0;padding:18px 20px 19px;border:1px solid var(--card-hairline);border-radius:var(--r-card);background:var(--card-bg);background-clip:padding-box;box-shadow:var(--shadow-card);container-type:inline-size;transition:transform .24s cubic-bezier(.22,1,.36,1),border-color .2s ease,box-shadow .24s cubic-bezier(.22,1,.36,1)}
.chart-section:hover{border-color:var(--card-hairline-hover);box-shadow:var(--shadow-card-hover);transform:translateY(-2px)}
.chart-heading{display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:13px;padding-bottom:10px;border-bottom:1px solid #e8efe2}
.chart-section h2{display:flex;align-items:center;gap:8px;font-size:15.5px;letter-spacing:0}
.chart-section h2 svg{flex:none;color:var(--sage)}
.chart-order{display:flex;flex-wrap:wrap;gap:2px 13px}
.chart-order label{display:flex;align-items:center;gap:5px;margin:0;padding:2px 4px;border-radius:var(--r-xs);color:var(--muted);font-size:12.5px;font-weight:500;cursor:pointer;user-select:none;transition:color .15s}
.chart-order label:hover{color:var(--ink)}
.chart-order label:has(:checked){color:var(--sage-dark);font-weight:600}
.chart-order input{width:14px;height:14px;min-height:0;margin:0;padding:0;border:0;background:none;box-shadow:none;accent-color:var(--sage);cursor:pointer}
.chart-order input:focus,.chart-order input:focus-visible{outline:none;box-shadow:none}
.chart-order label:has(:focus-visible){outline:2px solid var(--sage-light);outline-offset:2px}
.trend-wrap{position:relative}
.trend-plot{display:block;width:100%;height:280px}
.trend-plot text{font:13.5px "Microsoft YaHei",sans-serif;fill:var(--muted)}
.trend-plot .threshold-label{font-size:11.5px;font-weight:600}
.trend-plot .active-month{fill:var(--ink);font-weight:700}
.trend-dot{transition:r .12s ease}
.trend-hit{cursor:pointer}
.trend-tooltip{position:absolute;z-index:5;pointer-events:none;transform:translate(12px,-50%);min-width:146px;padding:9px 12px;border:1px solid var(--card-hairline-hover);border-radius:12px;background:var(--glass-bg);background-clip:padding-box;box-shadow:var(--shadow-float);font-size:12.5px;font-variant-numeric:tabular-nums;backdrop-filter:blur(16px) saturate(1.12)}
.trend-tooltip.align-right{transform:translate(calc(-100% - 12px),-50%)}
.tooltip-title{color:var(--muted);font-size:11.5px;font-weight:600;margin-bottom:4px}
.tooltip-metric{display:flex;align-items:center;gap:6px;color:var(--ink)}
.tooltip-metric b{margin-left:auto;font-size:14px}
.tooltip-dot{width:8px;height:8px;border-radius:50%;flex:none}
.tooltip-sub{margin-top:4px;padding-top:4px;border-top:1px solid #edf2e8;color:var(--muted);font-size:11.5px;white-space:nowrap}
.bars{display:grid;grid-template-columns:fit-content(28%) minmax(0,1fr) max-content;column-gap:8px;max-height:320px;overflow:auto;padding:2px 4px;font-variant-numeric:tabular-nums}
.bar-row{grid-column:1/-1;display:grid;grid-template-columns:subgrid;align-items:center;padding:6px 6px;border-radius:var(--r-xs);font-size:13px;transition:background .12s}
.bar-row:hover{background:#edf4e8}
.bar-row>span{justify-self:end;min-width:0;text-align:right;overflow-wrap:anywhere}
.bar-row b{text-align:right;font-weight:600}
.bar-track{height:8px;margin-inline-start:13px;background:#e4ede0;border-radius:5px;overflow:hidden}
.bar-track div{height:100%;border-radius:inherit}
@container (max-width:460px){.trend-plot text{font-size:12px}}
@container (max-width:370px){.trend-month:nth-of-type(even):not(:last-child) text{display:none}}
</style>

<script setup>
import { computed, ref, useId } from 'vue'
import PartialDateFilter from './PartialDateFilter.vue'
import { dateBoundary } from './table'
const props = defineProps({field:String,label:String,filters:Object,sort:Object,excluded:Object,options:Array,fetchOptions:Function})
const id = useId(), menu = ref(null)
const available = ref([]), loading = ref(false), optionError = ref('')
const isText = computed(() => props.field !== 'work_date' && !['hours','code_lines'].includes(props.field))
const allOptions = computed(() => {
  if(!props.options) return available.value
  const counts = new Map()
  for(const value of props.options) counts.set(value,(counts.get(value) || 0)+1)
  return [...counts].map(([value,count]) => ({value,count})).sort((a,b) => String(a.value).localeCompare(String(b.value),'zh-CN'))
})
const unchecked = computed(() => props.excluded?.[props.field] || [])
function toggle(value) {
  props.excluded[props.field] = unchecked.value.includes(value) ? unchecked.value.filter(item => item !== value) : [...unchecked.value,value]
}
function toggleAll() {
  const values = allOptions.value.map(option => option.value)
  props.excluded[props.field] = values.every(value => !unchecked.value.includes(value))
    ? [...new Set([...unchecked.value,...values])]
    : unchecked.value.filter(value => !values.includes(value))
}
const rangeKeys = computed(() => props.field === 'hours' ? ['hours_min','hours_max'] : ['code_min','code_max'])
const isRange = computed(() => ['hours','code_lines'].includes(props.field))
const active = computed(() => {
  if(unchecked.value.length) return true
  if(props.field === 'work_date') return props.filters.start.year !== '' || props.filters.end.year !== ''
  return isRange.value ? rangeKeys.value.some(key => props.filters[key] !== '') : false
})
const error = computed(() => {
  if(props.field === 'work_date') {
    const start = dateBoundary(props.filters.start), end = dateBoundary(props.filters.end,true)
    if(start === null || end === null) return '请输入有效的年份和日期'
    if(start > end) return '起始日期不能晚于结束日期'
  } else if(isRange.value) {
    const [low,high] = rangeKeys.value.map(key => props.filters[key])
    if(low !== '' && high !== '' && Number(low) > Number(high)) return '起始值不能大于结束值'
  }
  return ''
})
async function show(event) {
  const element = menu.value
  if(element.matches(':popover-open')) { element.hidePopover(); return }
  element.showPopover()
  const button = event.currentTarget.getBoundingClientRect()
  const bounds = element.getBoundingClientRect()
  element.style.left = Math.max(8,Math.min(button.left,innerWidth-bounds.width-8))+'px'
  const top = button.bottom+6
  element.style.top = Math.max(8,Math.min(top,innerHeight-bounds.height-8))+'px'
  element.querySelector('input')?.focus({preventScroll:true})
  if(isText.value && props.fetchOptions) {
    loading.value = true; optionError.value = ''
    try { available.value = await props.fetchOptions(props.field) }
    catch(e) { optionError.value = e.status === 404 ? '筛选接口未找到，请重启后端服务' : e.message || '选项加载失败' }
    finally { loading.value = false }
  }
}
function clear() {
  if(props.excluded) props.excluded[props.field]=[]
  if(props.field === 'work_date') {
    for(const parts of [props.filters.start,props.filters.end]) Object.assign(parts,{year:'',month:'',day:''})
  } else if(isRange.value) {
    for(const key of rangeKeys.value) props.filters[key]=''
  } else props.filters[props.field]=''
}
</script>
<template>
  <button type="button" class="filter-trigger" :class="{active}" :title="label+(sort?'筛选与排序':'筛选')+(active?'（已启用筛选）':'')" :aria-label="label+(sort?'筛选与排序':'筛选')" :aria-controls="id" @click="show">
    <svg viewBox="0 0 16 16" width="12" height="12" aria-hidden="true" fill="currentColor"><path d="M1 2h14L9.5 8v5L6.5 15V8z" /></svg>
  </button>
  <div :id="id" ref="menu" popover="auto" class="column-filter" :class="{'date-filter':field === 'work_date'}" role="dialog" :aria-label="label+'筛选'">
    <div class="filter-heading"><b>{{ label }}筛选</b><button type="button" class="close-button" aria-label="关闭筛选" @click="menu.hidePopover()">×</button></div>
    <fieldset v-if="sort" class="sort-choices">
      <legend>排序</legend>
      <label><input v-model="sort[field]" type="radio" :name="id+'-sort'" value="asc" />升序</label>
      <label><input v-model="sort[field]" type="radio" :name="id+'-sort'" value="desc" />降序</label>
      <label><input v-model="sort[field]" type="radio" :name="id+'-sort'" value="none" />不排序</label>
    </fieldset>
    <template v-if="isText && excluded">
      <label class="option-all"><input type="checkbox" :checked="allOptions.length > 0 && allOptions.every(option => !unchecked.includes(option.value))" :indeterminate="allOptions.some(option => !unchecked.includes(option.value)) && allOptions.some(option => unchecked.includes(option.value))" @change="toggleAll" />全选 <span>（{{ allOptions.length }}项）</span></label>
      <p v-if="loading" class="help">正在加载可选项…</p><p v-else-if="optionError" class="filter-error">{{ optionError }}</p>
      <div v-else class="option-list"><label v-for="option in allOptions" :key="option.value"><input type="checkbox" :checked="!unchecked.includes(option.value)" @change="toggle(option.value)" /><span :title="option.value">{{ option.value === '' ? '（空白）' : option.value }}</span><small>{{ option.count }}条</small></label><p v-if="!allOptions.length" class="help">暂无可选项</p></div>
    </template>
    <template v-if="field === 'work_date'">
      <PartialDateFilter :parts="filters.start" label="起始日期" />
      <PartialDateFilter :parts="filters.end" label="结束日期" />
      <p class="help">留空部分表示全部，范围包含起止日期。</p>
    </template>
    <div v-else-if="isRange" class="numeric-range">
      <label>起始<input v-model.number="filters[rangeKeys[0]]" type="number" min="0" :max="field === 'hours'?24:10000000" :step="field === 'hours'?0.1:1" placeholder="不限" /></label>
      <span>～</span>
      <label>结束<input v-model.number="filters[rangeKeys[1]]" type="number" min="0" :max="field === 'hours'?24:10000000" :step="field === 'hours'?0.1:1" placeholder="不限" /></label>
    </div>
    <p v-if="error" class="filter-error" role="status">{{ error }}</p>
    <button type="button" class="clear-filter" @click="clear">重置此列筛选</button>
  </div>
</template>
<style scoped>
.filter-trigger{display:inline-flex;align-items:center;flex-shrink:0;padding:3px;margin-left:3px;border-radius:var(--r-xs);color:#93a898;transition:background .12s,color .12s}
.filter-trigger:hover{background:var(--sage-50);color:var(--sage-dark)}
.filter-trigger.active{background:var(--sage-100);color:var(--sage-dark)}
.column-filter{position:fixed;inset:auto;margin:0;width:284px;max-width:calc(100vw - 16px);max-height:calc(100dvh - 16px);overflow:auto;padding:14px;border:1px solid var(--line);border-radius:var(--r-md);background:var(--surface);color:var(--ink);box-shadow:var(--shadow-3);font-size:13px;line-height:1.6;font-weight:400;white-space:normal;text-align:left}
.date-filter{width:404px}
.filter-heading{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:2px}
.filter-heading b{font-size:13.5px}
.column-filter input{height:var(--h-control);min-height:0;font-size:13px;margin-top:5px}
.numeric-range{display:grid;grid-template-columns:1fr auto 1fr;align-items:end;gap:8px;margin:12px 0 4px}
.numeric-range label{margin:0;font-size:12px;color:var(--muted);font-weight:500}
.numeric-range>span{padding-bottom:9px;color:var(--faint)}
.clear-filter{width:100%;margin-top:12px;padding:7px 10px;border:1px solid var(--line-strong);border-radius:var(--r-sm);color:var(--ink-2);font-size:12.5px;font-weight:600;transition:background .15s,border-color .15s}
.clear-filter:hover{background:var(--surface-2);border-color:var(--sage-300);color:var(--sage-dark)}
.help{color:var(--muted);font-size:12px;font-weight:400}
.filter-error{color:var(--danger);font-size:12px;font-weight:400}
.sort-choices{display:flex;gap:18px;border:0;border-bottom:1px solid var(--line);padding:6px 0 11px;margin:10px 0}
.sort-choices legend{float:left;margin-right:12px;padding:0;color:var(--muted);font-size:12px;font-weight:600}
.sort-choices label{display:flex;align-items:center;gap:5px;margin:0;padding:2px 4px;border-radius:var(--r-xs);color:var(--ink-2);font-size:12.5px;font-weight:500;cursor:pointer;user-select:none}
.sort-choices label:hover{color:var(--ink)}
.sort-choices label:has(:checked){color:var(--sage-dark);font-weight:600}
.sort-choices input{width:14px;height:14px;min-height:0;margin:0;padding:0;border:0;background:none;box-shadow:none;accent-color:var(--sage);cursor:pointer}
.sort-choices input:focus,.sort-choices input:focus-visible{outline:none;box-shadow:none}
.sort-choices label:has(:focus-visible){outline:2px solid var(--sage-light);outline-offset:2px}
.option-all{display:flex;align-items:center;gap:7px;margin:8px 0 0;padding:7px 9px;border:1px solid var(--line);border-radius:var(--r-xs);background:var(--surface-2);font-size:12.5px;font-weight:600}
.option-all span,.option-list small{color:var(--faint);font-size:11.5px;font-weight:400}
.option-list{max-height:222px;overflow:auto;border:1px solid var(--line);border-radius:var(--r-xs);margin:6px 0 0}
.option-list label{display:flex;align-items:center;gap:7px;padding:5px 9px;margin:0;font-weight:400;font-size:12.5px}
.option-list label:hover{background:var(--sage-50)}
.option-all input,.option-list input{width:15px;height:15px;min-height:0;margin:0;padding:0;accent-color:var(--sage)}
.option-list span{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
</style>

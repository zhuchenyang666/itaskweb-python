<script setup>
import { computed, nextTick, ref, useId, onMounted, onUnmounted } from 'vue'
const props = defineProps({modelValue:[String,Number,Boolean],options:{type:Array,required:true},disabled:Boolean,label:String})
const emit = defineEmits(['update:modelValue'])
const opened = ref(false), active = ref(0), root = ref(null)
const id = useId()
const upward = ref(false)
function outside(event) { if(!root.value?.contains(event.target)) opened.value = false }
onMounted(() => document.addEventListener('pointerdown',outside))
onUnmounted(() => document.removeEventListener('pointerdown',outside))
const selected = computed(() => props.options.findIndex(o => o.value === props.modelValue))
const text = computed(() => props.options[selected.value]?.label || '请选择')
let typed = '', typedAt = 0
async function reveal() {
  if(props.disabled) return
  const rect = root.value?.getBoundingClientRect()
  upward.value = rect && window.innerHeight-rect.bottom < 245 && rect.top > 245
  opened.value = true
  active.value = Math.max(0, selected.value)
  await scrollActive()
}
async function scrollActive() {
  await nextTick()
  root.value?.querySelector('[data-active="true"]')?.scrollIntoView({block:'nearest'})
}
function choose(index) {
  emit('update:modelValue',props.options[index].value)
  opened.value = false
}
function keydown(event) {
  if(props.disabled) return
  const key = event.key
  if(key === 'Tab') { opened.value = false; return }
  if(key === 'Escape') { opened.value = false; event.preventDefault(); return }
  if(['ArrowDown','ArrowUp','Home','End'].includes(key)) {
    event.preventDefault()
    if(!opened.value) { reveal(); return }
    active.value = key === 'Home' ? 0 : key === 'End' ? props.options.length-1 : Math.max(0,Math.min(props.options.length-1,active.value+(key === 'ArrowDown' ? 1 : -1)))
    scrollActive()
  } else if(key === 'Enter' || key === ' ') {
    event.preventDefault()
    if(opened.value) choose(active.value)
    else reveal()
  } else if(key.length === 1) {
    const now = Date.now()
    typed = now-typedAt > 700 ? key : typed+key
    typedAt = now
    const index = props.options.findIndex(o => String(o.label).toLowerCase().startsWith(typed.toLowerCase()))
    if(index >= 0) { active.value = index; if(opened.value) scrollActive(); else choose(index) }
  }
}
function blur(event) {
  if(!root.value?.contains(event.relatedTarget)) opened.value = false
}
</script>
<template>
<div ref="root" class="theme-select" @focusout="blur">
  <button type="button" class="select-trigger" role="combobox" aria-haspopup="listbox" :aria-expanded="opened" :aria-controls="id" :aria-activedescendant="opened ? id+'-'+active : undefined" :aria-label="label" :disabled="disabled" @click="opened ? opened = false : reveal()" @keydown="keydown">{{ text }}<span aria-hidden="true" class="chevron"></span></button>
  <Transition name="select-menu">
    <ul v-if="opened" :id="id" role="listbox" :aria-label="label" class="select-options" :class="{upward}">
      <li v-for="(o,i) in options" :id="id+'-'+i" :key="String(o.value)" role="option" :aria-selected="o.value === modelValue" :data-active="i === active" @mousedown.prevent @click.prevent.stop="choose(i)" @mousemove="active = i">{{ o.label }}</li>
    </ul>
  </Transition>
</div>
</template>
<style scoped>
.theme-select{position:relative;min-width:90px;width:100%;font-weight:400}
.select-trigger{display:flex;align-items:center;justify-content:space-between;gap:12px;width:100%;height:38px;padding:0 11px;color:var(--ink);border:1px solid var(--line-strong);border-radius:var(--r-sm);background:var(--surface);text-align:left;font-size:13.5px;transition:border-color .15s,box-shadow .15s,background .15s}
.select-trigger:hover:not(:disabled){border-color:var(--action-200);background:var(--action-50)}
.select-trigger:focus-visible{outline:none;border-color:var(--action-light);box-shadow:0 0 0 3px #4f945229}
.chevron{width:6px;height:6px;flex-shrink:0;border:solid var(--faint);border-width:0 1.5px 1.5px 0;transform:rotate(45deg) translate(-2px,-2px)}
.select-trigger:hover .chevron{border-color:var(--action)}
.select-options{position:absolute;top:calc(100% + 5px);left:0;z-index:20;min-width:100%;width:max-content;max-width:300px;max-height:232px;overflow:auto;list-style:none;margin:0;padding:5px;background:var(--glass-bg);background-clip:padding-box;backdrop-filter:blur(16px) saturate(1.12);border:1px solid var(--card-hairline-hover);border-radius:12px;box-shadow:var(--shadow-float)}
.select-options.upward{top:auto;bottom:calc(100% + 5px)}
.select-options li{padding:6px 11px;border-radius:var(--r-xs);cursor:pointer;font-size:13.5px;color:var(--ink-2);white-space:normal;transition:background .12s,color .12s}
.select-options li[aria-selected=true]{background:var(--action-50);color:var(--action-dark);font-weight:600}
.select-options li[data-active=true]{background:var(--action-100);color:#205c24;font-weight:600}
.select-menu-enter-active,.select-menu-leave-active{transition:opacity .12s,transform .12s}
.select-menu-enter-from,.select-menu-leave-to{opacity:0;transform:translateY(-4px)}
@media(prefers-reduced-motion:reduce){.select-menu-enter-active,.select-menu-leave-active{transition:none}}
</style>

<script setup>
import { ref, watch, nextTick } from 'vue'
const props = defineProps({open:Boolean,labelledby:String})
const emit = defineEmits(['close', 'closed'])
const element = ref(null), shown = ref(false)
let opener
watch(() => props.open, async value => {
  if(value) {
    opener = document.activeElement
    shown.value = true
    await nextTick()
    element.value?.showModal()
  } else shown.value = false
}, {immediate:true})
function finish(dialog) {
  dialog.close()
  opener?.focus?.()
  emit('closed')
}
</script>
<template>
<Transition name="dialog-fade" @after-leave="finish">
  <dialog v-if="shown" ref="element" class="theme-dialog" :aria-labelledby="labelledby" @cancel.prevent="emit('close')"><slot /></dialog>
</Transition>
</template>
<style>
.theme-dialog{margin:auto;width:min(600px,calc(100% - 32px));max-height:min(88svh,880px);overflow:auto;padding:22px 24px 24px;border:1px solid var(--card-hairline-hover);border-radius:var(--r-card);background:var(--glass-bg);background-clip:padding-box;backdrop-filter:blur(20px) saturate(1.14);color:var(--ink);box-shadow:var(--shadow-dialog);overscroll-behavior:contain}
.theme-dialog::backdrop{background:rgb(21 42 29 / .28);backdrop-filter:blur(3px)}
.dialog-fade-enter-active,.dialog-fade-leave-active{transition:opacity .18s,transform .18s}
.dialog-fade-enter-from,.dialog-fade-leave-to{opacity:0;transform:translateY(8px) scale(.985)}
.dialog-fade-enter-active::backdrop{animation:backdrop-in .18s}
.dialog-fade-leave-active::backdrop{animation:backdrop-out .18s forwards}
@keyframes backdrop-in{from{background:rgb(21 42 29 / 0)}to{background:rgb(21 42 29 / .28)}}
@keyframes backdrop-out{to{background:rgb(21 42 29 / 0)}}
@media(prefers-reduced-motion:reduce){.dialog-fade-enter-active,.dialog-fade-leave-active{transition:none}.dialog-fade-enter-active::backdrop,.dialog-fade-leave-active::backdrop{animation:none}}
</style>

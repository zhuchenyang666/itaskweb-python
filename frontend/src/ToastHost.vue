<script setup>
import { ref, watch, nextTick } from 'vue'
import { toast } from './toast'
const popup = ref(null)
watch(toast, async value => { await nextTick(); if(value) popup.value?.showPopover?.() })
</script>
<template>
<Teleport to="body"><Transition name="toast"><div v-if="toast" ref="popup" popover="manual" class="toast-popup" :class="toast.kind" :role="toast.kind === 'error' ? 'alert' : 'status'">{{ toast.message }}</div></Transition></Teleport>
</template>
<style>
.toast-popup{position:fixed;inset:auto;left:50%;top:20px;margin:0;transform:translateX(-50%);z-index:10000;max-width:min(460px,calc(100vw - 32px));padding:11px 18px;border:1px solid rgb(44 106 69 / .22);border-radius:999px;background:rgb(245 250 243 / .92);background-clip:padding-box;backdrop-filter:blur(14px) saturate(1.12);color:#215a34;box-shadow:var(--shadow-float);font-size:13px;line-height:1.6;text-align:center;pointer-events:none}
.toast-popup.error{border-color:rgb(178 60 44 / .24);background:rgb(253 242 239 / .94);color:#a43528}
.toast-enter-active,.toast-leave-active{transition:opacity .18s,transform .18s}
.toast-enter-from,.toast-leave-to{opacity:0;transform:translateX(-50%) translateY(-8px)}
@media(prefers-reduced-motion:reduce){.toast-enter-active,.toast-leave-active{transition:none}}
</style>

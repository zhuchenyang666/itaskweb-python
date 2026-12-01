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
.toast-popup{position:fixed;inset:auto;left:50%;top:20px;margin:0;transform:translateX(-50%);z-index:10000;max-width:min(460px,calc(100vw - 32px));padding:11px 18px;border:1px solid #bfd8c4;border-radius:999px;background:#f5faf3;color:#215a34;box-shadow:0 12px 32px #16301f26;font-size:13px;line-height:1.6;text-align:center;pointer-events:none}
.toast-popup.error{border-color:#e8b7ad;background:#fdf2ef;color:#a43528}
.toast-enter-active,.toast-leave-active{transition:opacity .18s,transform .18s}
.toast-enter-from,.toast-leave-to{opacity:0;transform:translateX(-50%) translateY(-8px)}
@media(prefers-reduced-motion:reduce){.toast-enter-active,.toast-leave-active{transition:none}}
</style>

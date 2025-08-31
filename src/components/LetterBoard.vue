<script setup>
const props = defineProps({
  alphabet: { type: Array, required: true },
  usedMap: { type: Object, required: true }, // { A: 'unused'|'correct'|'wrong', ...}
  disabled: { type: Boolean, default: false }
})
const emit = defineEmits(['guess'])

function onClick(l){
  if (props.disabled) return
  if (props.usedMap[l] !== 'unused') return
  emit('guess', l)
}
</script>

<template>
  <div class="grid letters">
    <button
      v-for="l in alphabet"
      :key="l"
      class="key"
      :data-state="usedMap[l]"
      :disabled="disabled || usedMap[l] !== 'unused'"
      @click="onClick(l)"
    >{{ l }}</button>
  </div>
</template>

<style scoped>
.letters{
  grid-template-columns: repeat(10, minmax(0,1fr));
}
.key{
  padding:.7rem 0; border-radius:10px; border:1px solid #2a376d; background:#121a33; color:#dbe3ff;
  font-weight:700; cursor:pointer; transition: transform .05s ease, background .2s ease, border-color .2s ease, opacity .2s ease;
}
.key:hover{ transform: translateY(-1px); }
.key:disabled{ opacity:.55; cursor:not-allowed; }

.key[data-state="correct"]{
  background: rgba(19,209,142,.12);
  border-color: rgba(19,209,142,.45);
  color: #b5f6de;
}
.key[data-state="wrong"]{
  background: rgba(255,107,107,.12);
  border-color: rgba(255,107,107,.45);
  color: #ffd1d1;
}
</style>

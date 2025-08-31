<script setup>
const props = defineProps({
  won: { type: Boolean, required: true },
  word: { type: String, required: true },
  wrong: { type: Number, required: true },
  maxWrong: { type: Number, required: true }
})
const emit = defineEmits(['restart'])
</script>

<template>
  <div class="overlay">
    <div class="modal card">
      <div class="emoji">{{ won ? '🏆' : '🪦' }}</div>
      <h2>{{ won ? 'Tebrikler! Bildin.' : 'Oyun bitti! Bilemedin.' }}</h2>
      <p class="desc">
        Doğru kelime: <strong>{{ word }}</strong><br>
        Yanlış sayısı: <strong>{{ wrong }}/{{ maxWrong }}</strong>
      </p>
      <div class="actions">
        <button class="button" @click="$emit('restart')">Yeniden Oyna</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.overlay{
  position:fixed; inset:0; background:rgba(6,10,24,.6); display:flex; align-items:center; justify-content:center; backdrop-filter: blur(6px);
}
.modal{
  width:min(95vw, 520px); padding:28px; text-align:center;
}
.emoji{ font-size:3rem; }
h2{ margin:.6rem 0 0 0; }
.desc{ color:var(--muted); }
.actions{ margin-top:16px; display:flex; gap:10px; justify-content:center; flex-wrap:wrap; }
</style>

<script setup>
const props = defineProps({
  word: { type: String, required: true },
  guessed: { type: Object, required: true }, // Set
  alphabet: { type: Array, required: true }
})
</script>

<template>
  <div class="slots">
    <span v-for="(ch, idx) in [...word]" :key="idx" class="slot">
      <template v-if="alphabet.includes(ch)">
        <span class="letter" :class="{ visible: guessed.has(ch) }">
          {{ guessed.has(ch) ? ch : '_' }}
        </span>
      </template>
      <template v-else>
        <!-- boşluk vs ise direkt göster -->
        <span class="letter visible">{{ ch }}</span>
      </template>
    </span>
  </div>
</template>

<style scoped>
.slots{
  display:flex;
  justify-content:center;
  flex-wrap:nowrap;   /* artık satır kırma yok */
  gap:6px;            /* araları daralt */
  font-size:1.8rem;   /* biraz küçült */
  letter-spacing:.05em;
  overflow-x:auto;    /* çok uzun olursa yana kaydırılabilir */
}
.slot{ min-width: 1ch; text-align:center; }
.letter{ color:#9fb0e9; }
.letter.visible{ color:#e8ecf8; }
</style>

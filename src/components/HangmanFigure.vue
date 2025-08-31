<script setup>
const props = defineProps({
  wrong: { type: Number, default: 0 }
})
</script>

<template>
  <div class="wrap">
    <svg viewBox="0 0 220 260" width="100%" height="100%" role="img" aria-label="Adam Asmaca">
      <!-- Zemin -->
      <line x1="10" y1="250" x2="210" y2="250" class="base"/>
      <!-- Direk -->
      <line x1="50" y1="250" x2="50" y2="20" class="pole"/>
      <line x1="48" y1="20" x2="150" y2="20" class="pole"/>
      <line x1="150" y1="20" x2="150" y2="50" class="pole"/>

      <!-- Parçalar: 6 yanlış -->
      <!-- 1: Kafa -->
      <circle v-if="wrong >= 1" cx="150" cy="75" r="24" class="stroke"/>
      <!-- 2: Gövde -->
      <line v-if="wrong >= 2" x1="150" y1="99" x2="150" y2="160" class="stroke"/>
      <!-- 3: Sol kol -->
      <line v-if="wrong >= 3" x1="150" y1="112" x2="122" y2="140" class="stroke"/>
      <!-- 4: Sağ kol -->
      <line v-if="wrong >= 4" x1="150" y1="112" x2="178" y2="140" class="stroke"/>
      <!-- 5: Sol bacak -->
      <line v-if="wrong >= 5" x1="150" y1="160" x2="128" y2="205" class="stroke"/>
      <!-- 6: Sağ bacak -->
      <line v-if="wrong >= 6" x1="150" y1="160" x2="172" y2="205" class="stroke"/>
    </svg>
  </div>
</template>

<style scoped>
.wrap{ width:100%; max-width:420px; }
.base{ stroke:#2a376d; stroke-width:6; }
.pole{ stroke:#3a4a85; stroke-width:8; }
.stroke{ stroke:#dbe3ff; stroke-width:6; stroke-linecap:round; fill:none; }
</style>

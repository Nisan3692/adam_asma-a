<script setup>
import { ref, computed } from 'vue'
import HangmanFigure from './components/HangmanFigure.vue'
import WordSlots from './components/WordSlots.vue'
import LetterBoard from './components/LetterBoard.vue'
import ResultModal from './components/ResultModal.vue'

// Türkçe alfabe (büyük)
const TR_ALPHABET = [
  'A','B','C','Ç','D','E','F','G','Ğ','H','I','İ','J','K','L','M','N','O','Ö','P','R','S','Ş','T','U','Ü','V','Y','Z'
]

// Basit bir kelime havuzu (istersen API ya da daha büyük listeyle değiştir)
const WORDS = [
  'BİLGİSAYAR','YAZILIM','MÜHENDİS','ALGORİTMA','VERİTABANI','MİKROSERVİS',
  'GELİŞTİRİCİ','ARAYÜZ','BULUT','BARKOD','ÖĞRENCİ','UYGULAMA','SUNUCU',
  'ŞİFRELEME','DOKÜMANTASYON','TEST','KALİTE','KÜTÜPHANE','BİLEŞEN','ÇERÇEVE',
  'ESNEKLİK','SÜRÜM','OPTİMİZASYON','KALICILIK','YENİLİK','ÇEVİK','SİMÜLASYON'
]

const maxWrong = 6

const gameId = ref(0) // yeniden başlatmayı kolaylaştırmak için
const secret = ref(randomWord())
const guessed = ref(new Set())
const wrongCount = ref(0)
const status = ref('playing') // 'playing' | 'won' | 'lost'

// doğru tahmin edilen benzersiz harfler seti
const lettersInWord = computed(() => {
  const s = new Set()
  for (const ch of [...secret.value]) {
    if (TR_ALPHABET.includes(ch)) s.add(ch)
  }
  return s
})

const revealedCount = computed(() => {
  let c = 0
  for (const ch of lettersInWord.value) {
    if (guessed.value.has(ch)) c++
  }
  return c
})

function randomWord(){
  return WORDS[Math.floor(Math.random() * WORDS.length)]
    .toLocaleUpperCase('tr-TR')
}

function reset(){
  gameId.value++
  secret.value = randomWord()
  guessed.value = new Set()
  wrongCount.value = 0
  status.value = 'playing'
}

function onGuess(letter){
  if (status.value !== 'playing') return
  if (guessed.value.has(letter)) return
  guessed.value.add(letter)

  if (secret.value.includes(letter)){
    // kazandı mı?
    if (revealedCount.value === lettersInWord.value.size){
      status.value = 'won'
    }
  } else {
    wrongCount.value++
    if (wrongCount.value >= maxWrong){
      status.value = 'lost'
    }
  }
}

const usedMap = computed(() => {
  // Butonların durumunu boyamak için: correct / wrong / unused
  const map = {}
  for (const l of TR_ALPHABET){
    if (!guessed.value.has(l)) { map[l] = 'unused'; continue }
    map[l] = secret.value.includes(l) ? 'correct' : 'wrong'
  }
  return map
})
</script>

<template>
  <div class="page">
    <header class="topbar">
      <div class="left">
        <div class="logo">🪢</div>
        <div class="title">Adam Asmaca</div>
      </div>
      <div class="right">
        <span class="badge">Yanlış hakkı: <strong style="margin-left:.35rem">{{ maxWrong - wrongCount }}</strong></span>
        <button class="button secondary" @click="reset">
          Yeniden Başlat
        </button>
      </div>
    </header>

    <main class="content">
      <section class="board card">
        <div class="board-inner">
          <div class="figure-wrap">
            <HangmanFigure :wrong="wrongCount" />
          </div>
          <div class="word-wrap">
            <WordSlots :word="secret" :guessed="guessed" :alphabet="TR_ALPHABET" />
            <div class="info-row">
              <span class="badge"><span class="dot" :style="{background:'#ff9f1c'}"></span> Kelime uzunluğu: {{ secret.length }}</span>
              <span class="badge"><span class="dot" :style="{background:'var(--good)'}"></span> Doğru: {{ [...guessed].filter(l => secret.includes(l)).length }}</span>
              <span class="badge"><span class="dot" :style="{background:'var(--danger)'}"></span> Yanlış: {{ wrongCount }}</span>
            </div>
          </div>
        </div>
      </section>

      <section class="letters card">
        <h3>Harfleri Seç</h3>
        <LetterBoard
          :alphabet="TR_ALPHABET"
          :used-map="usedMap"
          :disabled="status !== 'playing'"
          @guess="onGuess"
        />
        <!-- <div class="hints">
          <span class="kbd">Klavye kapalı</span>
          <span class="badge">Seçilen harfler otomatik kilitlenir</span>
        </div> -->
      </section>
    </main>

    <ResultModal
      v-if="status !== 'playing'"
      :won="status === 'won'"
      :word="secret"
      :wrong="wrongCount"
      :max-wrong="maxWrong"
      @restart="reset"
    />
  </div>
</template>

<style scoped>
.page{
  display:flex; flex-direction:column; gap:24px; padding:24px; max-width:1100px; margin:0 auto;
}
.topbar{
  display:flex; align-items:center; justify-content:space-between;
}
.left{ display:flex; align-items:center; gap:.8rem; }
.logo{ font-size:1.4rem; }
.title{ font-weight:800; letter-spacing:.3px; color:#dfe6ff; }
.right{ display:flex; align-items:center; gap:.8rem; }

.content{
  display:grid;
  grid-template-columns: 1.1fr .9fr;
  gap:24px;
}
@media (max-width: 900px){
  .content{ grid-template-columns: 1fr; }
}

.board{
  padding:24px;
}
.board-inner{
  display:grid; grid-template-columns: 1fr 1fr; gap:16px;
}
@media (max-width: 900px){
  .board-inner{ grid-template-columns: 1fr; }
}
.figure-wrap{
  padding:16px; border-radius:12px; border:1px dashed #2a376d;
  display:flex; align-items:center; justify-content:center;
}
.word-wrap{ display:flex; flex-direction:column; gap:18px; align-items:center; justify-content:center; }
.info-row{ display:flex; gap:10px; flex-wrap:wrap; justify-content:center; }
.dot{ width:10px; height:10px; border-radius:999px; display:inline-block; margin-right:.35rem; }

.letters{ padding:24px; }
.letters h3{ margin:0 0 12px 0; font-size:1.05rem; color:#cfe1ff; }
.hints{ display:flex; gap:10px; margin-top:10px; flex-wrap:wrap; }
</style>

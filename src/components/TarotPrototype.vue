<template>
  <div class="w-full mx-auto flex flex-col items-center gap-6 py-8">
    <!-- 🔸 頁籤 -->
    <div class="flex gap-4 pb-2">
      <button
        class="px-4 py-2 font-bold transition-all border-b-2"
        :class="
          activeTab === 'draw'
            ? 'text-yellow-900  border-yellow-600'
            : 'text-yellow-600 hover:text-yellow-800 border-transparent'
        "
        @click="activeTab = 'draw'"
      >
        抽牌區
      </button>
      <button
        class="px-4 py-2 font-bold transition-all border-b-2"
        :class="
          activeTab === 'result'
            ? 'text-yellow-900  border-yellow-600'
            : 'text-yellow-600 hover:text-yellow-800 border-transparent'
        "
        @click="activeTab = 'result'"
        :disabled="drawnCards.length === 0"
      >
        抽牌結果
      </button>
    </div>

    <!-- 🔹 抽牌區 -->
    <div
      v-if="activeTab === 'draw'"
      class="w-full flex flex-col items-center gap-6"
    >
      <!-- 抽牌陣選擇 -->
      <div class="flex gap-2 items-center">
        <button
          v-for="spread in spreads"
          :key="spread.name"
          @click="selectSpread(spread)"
          class="px-4 py-2 rounded-xl transition-all"
          :class="[
            selectedSpread?.name === spread.name
              ? 'bg-yellow-900 text-yellow-200 ring-2 ring-yellow-400'
              : 'bg-yellow-700 text-white hover:bg-yellow-800',
          ]"
        >
          {{ spread.name }}
        </button>
      </div>
      <p
        v-if="selectedSpread?.count"
        class="text-yellow-800 text-sm font-semibold"
      >
        還可抽 {{ selectedSpread?.count - drawnCards.length }}
      </p>

      <!-- 所有牌背面 -->
      <div
        v-if="selectedSpread"
        class="mt-6 grid grid-cols-6 sm:grid-cols-8 md:[grid-template-columns:repeat(16,minmax(0,1fr))] gap-3 justify-center"
      >
        <div
          v-for="(card, index) in shuffledDeck"
          :key="index"
          ref="cardRefs"
          class="relative w-20 h-32 sm:w-24 sm:h-36 cursor-pointer perspective card-item"
          :class="{ shuffle: isGathering }"
          @click="flipCard(index)"
        >
          <div
            class="transition-transform duration-700 transform-style-preserve-3d relative w-full h-full"
            :class="{ 'rotate-y-180': card.flipped }"
          >
            <!-- 背面 -->
            <div
              class="absolute inset-0 flex justify-center items-center bg-yellow-800 border-2 border-yellow-950 rounded-lg shadow-lg backface-hidden"
            >
              <span class="text-yellow-200 text-sm font-bold">背面</span>
            </div>

            <!-- 正面 -->
            <div
              class="absolute inset-0 flex flex-col justify-center items-center bg-yellow-50 border-2 border-yellow-600 rounded-lg shadow-lg backface-hidden rotate-y-180 p-2"
            >
              <p
                class="text-xs font-bold text-yellow-900 text-center"
                :class="{ 'rotate-180': card.isReversed }"
              >
                {{ card.name }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 🔸 抽牌結果 -->
    <div v-if="activeTab === 'result'" class="w-full h-screen">
      <h2 class="text-lg font-bold text-yellow-900 mb-4 text-center">
        抽到的牌
      </h2>
      <div class="flex flex-wrap justify-center gap-4">
        <div
          v-for="(card, i) in drawnCards"
          :key="i"
          class="w-28 text-center p-2 bg-yellow-50 rounded-lg shadow border border-yellow-400"
        >
          <p class="font-bold text-yellow-900">{{ card.name }}</p>
          <p class="font-bold text-rose-700">
            {{ card.isReversed ? "逆位" : "正位" }}
          </p>
          <p class="text-xs text-yellow-700 mt-1">
            {{ card.isReversed ? card.reversed : card.upright }}
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick } from "vue";
import cards from "../data/cards";

interface TarotCard {
  name: string;
  upright: string;
  reversed: string;
  flipped?: boolean;
  isReversed?: boolean;
}

const spreads = [
  { name: "單張牌", count: 1 },
  { name: "三張牌", count: 3 },
  { name: "五張牌", count: 5 },
  { name: "十張牌", count: 10 },
];

const selectedSpread = ref<{ name: string; count: number } | null>(null);
const shuffledDeck = ref<TarotCard[]>([]);
const drawnCards = ref<TarotCard[]>([]);
const isGathering = ref(false);
const activeTab = ref<"draw" | "result">("draw");

function selectSpread(spread: { name: string; count: number }) {
  if (shuffledDeck.value.length > 0) {
    shuffledDeck.value.forEach((card) => (card.flipped = false));
    setTimeout(() => {
      gatherAndSpread(() => shuffleDeck(spread));
    }, 400);
  } else {
    shuffleDeck(spread);
  }
}

function shuffleDeck(spread: { name: string; count: number }) {
  selectedSpread.value = spread;
  drawnCards.value = [];
  activeTab.value = "draw";

  const deck = cards.map((c) => ({
    ...c,
    flipped: false,
    isReversed: Math.random() > 0.5,
  }));
  
  // 洗牌原理是將每張牌與隨機位置的牌交換
  for (let i = deck.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [deck[i], deck[j]] = [deck[j], deck[i]];
  }
  shuffledDeck.value = deck;
}

/** 聚集再散開動畫 */
async function gatherAndSpread(callback: () => void) {
  isGathering.value = true;

  await nextTick();
  const cards = document.querySelectorAll(".card-item");
  const centerX = window.innerWidth / 2;
  const centerY = window.innerHeight / 2;

  cards.forEach((el: Element) => {
    const htmlEl = el as HTMLElement;
    const rect = htmlEl.getBoundingClientRect();
    const x = centerX - rect.left - rect.width / 2;
    const y = centerY - rect.top - rect.height / 2;

    htmlEl.style.transition = "transform 0.8s ease-in";
    htmlEl.style.transform = `translate(${x}px, ${y}px) scale(0.3) rotate(${
      Math.random() * 20 - 10
    }deg)`;
  });

  setTimeout(() => {
    callback();

    nextTick(() => {
      const newCards = document.querySelectorAll(".card-item");
      newCards.forEach((el: Element) => {
        const htmlEl = el as HTMLElement;
        htmlEl.style.transition =
          "transform 1.6s cubic-bezier(0.25, 1, 0.5, 1)";
        htmlEl.style.transform = "translate(0, 0) scale(1) rotate(0)";
      });
      setTimeout(() => (isGathering.value = false), 1200);
    });
  }, 900);
}

function flipCard(index: number) {
  const card = shuffledDeck.value[index];
  if (
    !card.flipped &&
    drawnCards.value.length < (selectedSpread.value?.count || 0) &&
    !isGathering.value
  ) {
    card.flipped = true;
    drawnCards.value.push(card);

    // 若抽完所有牌，自動切到結果頁
    if (drawnCards.value.length === selectedSpread.value?.count) {
      setTimeout(() => (activeTab.value = "result"), 800);
    }
  }
}
</script>

<style scoped>
.perspective {
  perspective: 800px;
}
.transform-style-preserve-3d {
  transform-style: preserve-3d;
}
.backface-hidden {
  backface-visibility: hidden;
}
.rotate-y-180 {
  transform: rotateY(180deg);
}
.card-item {
  transition: transform 1s ease;
  transform-origin: center center;
}
</style>

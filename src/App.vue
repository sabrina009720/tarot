<template>
  <div class='min-h-screen flex flex-col items-center  bg-gradient-to-b from-yellow-100 to-yellow-200'>
    <h1 class='text-4xl font-bold text-yellow-800 my-8'>🔮 抽牌系統 🔮</h1>
    <TarotPrototype />
    <threeD />
  </div>
</template>

<script setup lang="ts">
import TarotPrototype from './components/TarotPrototype.vue'
import threeD from './components/threeD.vue'
</script>

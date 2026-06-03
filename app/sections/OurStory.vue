<template>
    <div class="noto-serif-extra text-2xl bg-[url('/img/aldons4.PNG')] bg-opacity-50 bg-cover bg-center h-[90vh] flex justify-end flex-col text-center pb-[15rem] gap-14 text-[#fcfbf7]">
        <p>{{daysLeft}} DAYS TO THE EVENT</p>
        <h2 class="font-deco text-[9rem]">We're getting married!</h2>
        <p>September 2, 2026, 4:00PM | Sorana Resort Villa</p>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const eventDate = new Date('2026-09-02T16:00:00')

const daysLeft = computed(() => {
  const now = new Date()
  const diff = eventDate - now

  // convert milliseconds → days
  return Math.max(0, Math.ceil(diff / (1000 * 60 * 60 * 24)))
})
</script>

<style>
.noto-serif-extra {
    font-family: "Noto Serif", serif;
    font-optical-sizing: auto;
    font-weight: 100;
    font-style: normal;
    font-variation-settings:
        "wdth" 62.5;
}
h2 {
  font-family: "WindSong", cursive;
  font-weight: 400;
  font-style: normal;
}
</style>
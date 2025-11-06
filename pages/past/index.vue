<template>
  <div class="bg-[#0A1A44] text-white min-h-screen px-12 py-12">
    <!-- title -->
    <h1 class="text-3xl font-bold mb-8 text-blue-200">Past Matches</h1>

    <!-- Matches grid -->
    <div
      class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-6"
    >
      <NuxtLink
  v-for="match in matches"
  :key="match.id"
  :to="`/past/${match.id}`"
  class="bg-blue-900/30 rounded-lg overflow-hidden hover:scale-105 hover:shadow-lg hover:shadow-blue-700/30 transition cursor-pointer block"
>
  <div class="aspect-[3/4] overflow-hidden">
  <img
    :src="match.poster"
    :alt="match.teams"
    class="w-full h-full object-cover"
  />
</div>

  <div class="p-3">
    <h2 class="text-lg font-semibold mb-1 truncate text-blue-100">
      {{ match.teams }}
    </h2>
    <p class="text-sm text-gray-300">{{ match.date }}</p>
  </div>
</NuxtLink>
    </div>
  </div>
</template>

<script setup lang="ts">
const matches = [
  {
    id: 1,
    teams: "Inter Milan vs FC Kairat",
    date: "Nov 5, 2025",
    poster: "/inter_kairat.jpg",
  },
  {
    id: 2,
    teams: "Club Brugge vs Barcelona",
    date: "Nov 6, 2025",
    poster: "/brugge_barca.jpg",
  },
  {
    id: 3,
    teams: "Liverpool vs Real Madrid",
    date: "Nov 5, 2025",
    poster: "/liverpool_real.jpg",
  },
  {
    id: 4,
    teams: "PSG vs Bayern Munich",
    date: "Nov 5, 2025",
    poster: "/psg_bayern.jpg",
  },
  {
    id: 5,
    teams: "Qarabag vs Chelsea",
    date: "Nov 5, 2025",
    poster: "/qarabag_chelsea.jpg",
  },
  {
    id: 6,
    teams: "Man City vs BVB",
    date: "Nov 6, 2025",
    poster: "/mancity_bvb.jpg",
  },
];
</script>

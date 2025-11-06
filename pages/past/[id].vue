<template>
  <div class="min-h-screen bg-[#0A1A44] text-white px-8 py-12">
    <div v-if="match" class="max-w-4xl mx-auto">
      <!-- Постер -->
      <div class="text-center">
        <img
          :src="match.poster"
          :alt="match.teams"
          class="rounded-lg mb-4 w-64 sm:w-72 md:w-80 h-[420px] object-cover mx-auto shadow-lg"
        />

        <!-- Кнопка "Watch Review" -->
        <button
          @click="showVideo = !showVideo"
          class="bg-blue-600 hover:bg-blue-700 px-6 py-3 rounded-lg font-semibold transition transform hover:scale-105"
        >
          🎬 Watch Review
        </button>
      </div>

      <!-- Видео появляется под постером -->
      <transition name="fade">
        <div
          v-if="showVideo"
          class="mt-8 aspect-video rounded-xl overflow-hidden shadow-2xl"
        >
          <iframe
            :src="match.video"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="w-full h-full"
          ></iframe>
        </div>
      </transition>

      <!-- Информация о матче -->
      <h1 class="text-4xl font-bold mb-2 mt-8 text-center">{{ match.teams }}</h1>
      <p class="text-lg text-gray-300 mb-6 text-center">{{ match.date }}</p>

      <p class="text-xl mb-4 text-center">
        Final Score:
        <span class="text-blue-300 font-semibold">{{ match.score }}</span>
      </p>

      <!-- Линии состава -->
      <div class="grid grid-cols-2 gap-10 text-left">
        <div>
          <h2 class="text-lg font-semibold text-blue-400 mb-2">
            {{ match.teamA }} Lineup
          </h2>
          <ul class="text-gray-300 space-y-1">
            <li v-for="p in match.lineupA" :key="p">{{ p }}</li>
          </ul>
        </div>
        <div>
          <h2 class="text-lg font-semibold text-yellow-400 mb-2">
            {{ match.teamB }} Lineup
          </h2>
          <ul class="text-gray-300 space-y-1">
            <li v-for="p in match.lineupB" :key="p">{{ p }}</li>
          </ul>
        </div>
      </div>

      <!-- Кнопка возврата -->
      <div class="text-center mt-10">
        <NuxtLink
          to="/past"
          class="inline-block text-blue-400 hover:text-blue-200 transition"
        >
          ← Back to matches
        </NuxtLink>
      </div>
    </div>

    <div v-else class="text-center py-20 text-gray-400">
      <p>Match not found.</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const showVideo = ref(false);

const matches = [
  {
    id: 1,
    teams: "Inter Milan vs FC Kairat",
    date: "Nov 5, 2025",
    score: "2 - 1",
    teamA: "Inter Milan",
    teamB: "FC Kairat",
    poster: "/inter_kairat.jpg",
    video: "https://www.youtube.com/embed/rBybZeWetTM",
    lineupA: ["Martinez L.", "Dimarco F.", "Sommer Y.", "Esposito F."],
    lineupB: ["Satpayev D.", "Arad O.", "Anarbekov T.", "Gromyko V."],
  },
  {
    id: 2,
    teams: "Club Brugge vs Barcelona",
    date: "Nov 6, 2025",
    score: "3 - 3",
    teamA: "Club Brugge",
    teamB: "Barcelona",
    poster: "/brugge_barca.jpg",
    video: "https://www.youtube.com/embed/YOUR_VIDEO_ID2",
    lineupA: ["Vanaken H.", "Skov Olsen", "Jutgla F."],
    lineupB: ["Lewandowski R.", "Pedri", "Ter Stegen"],
  },
  {
    id: 3,
    teams: "Liverpool vs Real Madrid",
    date: "Nov 5, 2025",
    score: "1 - 0",
    teamA: "Liverpool",
    teamB: "Real Madrid",
    poster: "/liverpool_real.jpg",
    video: "https://www.youtube.com/embed/YOUR_VIDEO_ID3",
    lineupA: ["Salah M.", "Nunez D.", "Alisson B."],
    lineupB: ["Bellingham J.", "Vinicius Jr.", "Lunin A."],
  },
  {
    id: 4,
    teams: "PSG vs Bayern Munich",
    date: "Nov 5, 2025",
    score: "1 - 2",
    teamA: "PSG",
    teamB: "Bayern Munich",
    poster: "/psg_bayern.jpg",
    video: "https://www.youtube.com/embed/YOUR_VIDEO_ID4",
    lineupA: ["Mbappe K.", "Dembele O.", "Donnarumma G."],
    lineupB: ["Kane H.", "Musiala J.", "Neuer M."],
  },
  {
    id: 5,
    teams: "Qarabag vs Chelsea",
    date: "Nov 5, 2025",
    score: "2 - 2",
    teamA: "Qarabag",
    teamB: "Chelsea",
    poster: "/qarabag_chelsea.jpg",
    video: "https://www.youtube.com/embed/YOUR_VIDEO_ID5",
    lineupA: ["Kady R.", "Zoubir A.", "Medina A."],
    lineupB: ["Palmer C.", "Mudryk M.", "Sanchez R."],
  },
  {
    id: 6,
    teams: "Man City vs Borussia Dortmund",
    date: "Nov 6, 2025",
    score: "4 - 1",
    teamA: "Man City",
    teamB: "Borussia Dortmund",
    poster: "/mancity_bvb.jpg",
    video: "https://www.youtube.com/embed/YOUR_VIDEO_ID6",
    lineupA: ["Haaland E.", "Foden P.", "Ederson M."],
    lineupB: ["Reus M.", "Malen D.", "Kobel G."],
  },
];

const match = matches.find((m) => m.id === Number(route.params.id));
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>

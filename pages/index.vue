<template>
  <div class="min-h-screen bg-gray-950 text-gray-100">
    <!-- Hero Section -->
    <section
      class="relative w-full h-[70vh] flex flex-col justify-end bg-black overflow-hidden"
    >
      <!-- Background image (insert manually) -->
     <img src="/LC.jpg" alt="Main Match" class="absolute inset-0 w-full h-full object-cover opacity-70" />
      
      <div
        class="absolute inset-0 bg-black/60 flex flex-col justify-center items-center text-center px-6"
      >
        <h1 class="text-4xl md:text-5xl font-bold mb-4">
          Inter vs FC Kairat
        </h1>

        <p class="text-lg md:text-xl text-gray-300 mb-6">
          Final Score: <span class="font-semibold text-white">2 - 1</span>
        </p>

        <div class="flex flex-col items-center gap-4 mb-6">
          <div class="flex gap-10">
            <div>
              <h2 class="font-semibold text-lg mb-2 text-blue-400">Inter Lineup</h2>
              <ul class="text-gray-400 space-y-1">
                <li>Martinez L.</li>
                <li>Dimarco F.</li>
                <li>Sommer Y.</li>
                <li>Esposito F.</li>
              </ul>
            </div>

            <div>
              <h2 class="font-semibold text-lg mb-2 text-yellow-400">FC Kairat Lineup</h2>
              <ul class="text-gray-400 space-y-1">
                <li>Satpayev D.</li>
                <li>Arad O.</li>
                <li>Anarbekov T.</li>
                <li>Gromyko V.</li>
              </ul>
            </div>
          </div>
        </div>

        <NuxtLink
          to="/match/1"
          class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg text-lg font-semibold transition"
        >
          View Match Details
        </NuxtLink>
      </div>
    </section>

    <!-- Matches Section -->
    <section class="px-8 py-12 grid md:grid-cols-2 gap-12">
      <!-- Past Matches -->
      <div>
        <h2 class="text-2xl font-bold mb-6 border-b border-gray-700 pb-2">
          Past Matches
        </h2>
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-gray-700 text-gray-400">
              <th class="py-2">Date</th>
              <th>Teams</th>
              <th>Score</th>
            </tr>
          </thead>
          <tbody>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 6</td>
              <td>Club Brugge vs Barcelona</td>
              <td>3 - 3</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 5</td>
              <td>Liverpool vs Real Madrid</td>
              <td>1 - 0</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 5</td>
              <td>PSG vs Bayern Munich</td>
              <td>1 - 2</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 5</td>
              <td>Qarabag vs Chelsea</td>
              <td>2 - 2</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 6</td>
              <td>Man City vs BVB</td>
              <td>4 - 1</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Upcoming Matches -->
      <div>
        <h2 class="text-2xl font-bold mb-6 border-b border-gray-700 pb-2">
          Upcoming Matches
        </h2>
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-gray-700 text-gray-400">
              <th class="py-2">Date</th>
              <th>Teams</th>
              <th>Time</th>
            </tr>
          </thead>
          <tbody>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 26</td>
              <td>Chelsea vs Barcelona</td>
              <td>1:00</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 26</td>
              <td>Man City vs Bayer</td>
              <td>1:00</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 26</td>
              <td>FC Kairat vs FC Copenhagen</td>
              <td>22:45</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 27</td>
              <td>Tottentham vs PSG</td>
              <td>1:00</td>
            </tr>
            <tr class="border-b border-gray-800 hover:bg-gray-900 transition">
              <td class="py-2">Nov 27</td>
              <td>Atl. Madrid vs Inter</td>
              <td>1:00</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>



<template>
  <header
    class="flex items-center justify-between px-8 py-4 bg-gray-900 text-white shadow-md sticky top-0 z-50"
  >
    <!-- Логотип (с переходом на главную) -->
    <NuxtLink to="/" class="flex items-center gap-3 group">
      <img
        src="assets/img/logo.jpg"
        alt="Football Logo"
        class="w-10 h-10 rounded-full border border-gray-700 transition-transform group-hover:scale-110"
      />
      <h1
        class="text-2xl font-bold tracking-wide group-hover:text-blue-400 transition"
      >
        GoalTime
      </h1>
    </NuxtLink>

    <!-- Навигация -->
    <nav class="hidden md:flex gap-8 text-gray-300 font-medium">
      <NuxtLink
        to="/"
        class="hover:text-white transition"
        active-class="text-blue-400 border-b-2 border-blue-400 pb-1"
      >
        Main
      </NuxtLink>

      <NuxtLink
        to="/upcoming"
        class="hover:text-white transition"
        active-class="text-blue-400 border-b-2 border-blue-400 pb-1"
      >
        Upcoming matches
      </NuxtLink>

      <NuxtLink
        to="/past"
        class="hover:text-white transition"
        active-class="text-blue-400 border-b-2 border-blue-400 pb-1"
      >
        Past matches
      </NuxtLink>

      <NuxtLink
        to="/reviews"
        class="hover:text-white transition"
        active-class="text-blue-400 border-b-2 border-blue-400 pb-1"
      >
        Review
      </NuxtLink>
    </nav>

    <!-- Аккаунт -->
    <div class="flex items-center gap-3">
      <NuxtLink
        to="/login"
        class="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-lg font-semibold transition"
      >
        Log in
      </NuxtLink>

      <NuxtLink
        to="/register"
        class="border border-blue-600 hover:bg-blue-600 hover:text-white px-4 py-2 rounded-lg transition"
      >
        Register
      </NuxtLink>
    </div>
  </header>
</template>

<script setup>
// Всё статично, логика не требуется
</script>



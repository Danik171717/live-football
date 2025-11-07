<template>
  <header
    class="flex items-center justify-between px-6 sm:px-8 py-4 bg-gray-900 text-white shadow-md sticky top-0 z-50"
  >
    <!-- Логотип -->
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

    <!-- Навигация для ПК -->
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

    <!-- Аккаунт для ПК -->
    <div class="hidden md:flex items-center gap-3">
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

    <!-- Бургер для мобилы -->
    <button
      @click="isOpen = !isOpen"
      class="md:hidden text-gray-300 hover:text-white focus:outline-none"
    >
      <svg
        v-if="!isOpen"
        xmlns="http://www.w3.org/2000/svg"
        class="h-7 w-7"
        fill="none"
        viewBox="0 0 24 24"
        stroke="currentColor"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          stroke-width="2"
          d="M4 6h16M4 12h16M4 18h16"
        />
      </svg>
      <svg
        v-else
        xmlns="http://www.w3.org/2000/svg"
        class="h-7 w-7"
        fill="none"
        viewBox="0 0 24 24"
        stroke="currentColor"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          stroke-width="2"
          d="M6 18L18 6M6 6l12 12"
        />
      </svg>
    </button>

    <!-- Мобильное меню -->
    <transition name="slide-fade">
      <div
        v-if="isOpen"
        class="absolute top-full left-0 w-full bg-gray-900 border-t border-gray-800 shadow-lg md:hidden"
      >
        <nav class="flex flex-col text-gray-300 font-medium p-4 space-y-3">
          <NuxtLink
            to="/"
            class="hover:text-blue-400 transition"
            @click="isOpen = false"
          >
            Main
          </NuxtLink>

          <NuxtLink
            to="/upcoming"
            class="hover:text-blue-400 transition"
            @click="isOpen = false"
          >
            Upcoming matches
          </NuxtLink>

          <NuxtLink
            to="/past"
            class="hover:text-blue-400 transition"
            @click="isOpen = false"
          >
            Past matches
          </NuxtLink>

          <NuxtLink
            to="/reviews"
            class="hover:text-blue-400 transition"
            @click="isOpen = false"
          >
            Review
          </NuxtLink>

          <div class="flex flex-col gap-2 pt-3 border-t border-gray-700 mt-3">
            <NuxtLink
              to="/login"
              class="bg-blue-600 hover:bg-blue-700 text-center px-4 py-2 rounded-lg font-semibold transition"
              @click="isOpen = false"
            >
              Log in
            </NuxtLink>

            <NuxtLink
              to="/register"
              class="border border-blue-600 hover:bg-blue-600 hover:text-white text-center px-4 py-2 rounded-lg transition"
              @click="isOpen = false"
            >
              Register
            </NuxtLink>
          </div>
        </nav>
      </div>
    </transition>
  </header>
</template>

<script setup>
import { ref } from "vue";
const isOpen = ref(false);
</script>

<style scoped>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>

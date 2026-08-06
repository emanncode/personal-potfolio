<template>
  <transition name="modal-fade">
    <div
      v-if="isOpen"
      class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-black bg-opacity-80"
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
    >
      <!-- Modal Container -->
      <div
        class="w-full max-w-lg bg-primary border border-white border-opacity-10 rounded-xl p-6 md:p-8 text-white shadow-2xl relative overflow-hidden transition-all duration-300 transform"
      >
        <!-- Design Continuity Element: Red accent border top/accents -->
        <div class="absolute top-0 left-0 right-0 h-[6px] bg-accent"></div>

        <div class="flex flex-col items-center text-center mt-2">
          <!-- Icon matching design -->
          <div class="mb-5 flex justify-center">
            <div class="w-16 h-16 rounded-full bg-accent bg-opacity-10 flex items-center justify-center border border-accent border-opacity-20 animate-pulse">
              <!-- A clean external-link/portfolio icon -->
              <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-accent" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </div>
          </div>

          <h2
            id="modal-title"
            class="text-2xl md:text-3xl font-[Montserrat-Bold] text-white tracking-[0.48px] mb-4"
          >
            Looking for my <span class="text-accent">latest</span> work?
          </h2>

          <p class="font-[Montserrat-Regular] text-white text-opacity-70 text-sm md:text-base leading-relaxed tracking-[0.42px] mb-8">
            You are currently viewing an older version of my portfolio. I've built a new, enhanced portfolio with updated projects and modern features.
          </p>

          <div class="flex flex-col sm:flex-row gap-4 w-full justify-center">
            <!-- Button 1: Visit latest portfolio -->
            <a
              href="https://emann-portfolio.vercel.app"
              class="flex-1 px-6 py-3.5 bg-accent text-white text-sm font-[Montserrat-Bold] tracking-[0.48px] rounded-lg border border-accent hover:bg-opacity-90 hover:scale-[1.02] active:scale-[0.98] transition-all duration-200 text-center flex items-center justify-center gap-2"
            >
              <span>Visit Latest Portfolio</span>
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
              </svg>
            </a>

            <!-- Button 2: Continue in this portfolio -->
            <button
              @click="closeModal"
              class="flex-1 px-6 py-3.5 bg-white bg-opacity-[8%] border border-white border-opacity-20 text-white text-sm font-[Montserrat-Bold] tracking-[0.48px] rounded-lg hover:bg-opacity-[12%] hover:border-opacity-40 hover:scale-[1.02] active:scale-[0.98] transition-all duration-200 text-center flex items-center justify-center"
            >
              Continue Here
            </button>
          </div>
        </div>
      </div>
    </div>
  </transition>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const isOpen = ref(false);

const checkFirstVisitToday = () => {
  try {
    const today = new Date().toDateString();
    const lastVisit = localStorage.getItem('portfolio_visited_date');
    
    if (lastVisit !== today) {
      // It's the first visit of the day
      isOpen.value = true;
      // Set the date immediately so reload doesn't trigger it again
      localStorage.setItem('portfolio_visited_date', today);
    }
  } catch (error) {
    console.error('Storage access error:', error);
    // Fallback: If storage is blocked, show the modal to ensure it works
    isOpen.value = true;
  }
};

const closeModal = () => {
  isOpen.value = false;
};

onMounted(() => {
  checkFirstVisitToday();
});
</script>

<style scoped>
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.35s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}
</style>

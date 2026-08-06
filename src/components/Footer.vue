<template>
  <section class="px-5 pt-20 bottom-0 sm:px-10">
    <hr class="mx-auto max-w-7xl opacity-20" />
    <footer
      class="flex justify-between items-center max-w-7xl mx-auto h-[92px]"
    >
      <div
        class="text-xs sm:text-sm max-w-1/1 flex items-center tracking-[0.42px] font-[Montserrat-SemiBold]"
      >
        <p>
          <span class="mr-[5px] mt-2 text-sm text-center">©</span>2025 Olajubaje
          Ifeoluwa E. <span class="text-accent">EmannCode</span>
        </p>
      </div>

      <!-- Visit Latest Portfolio Button -->
      <a
        href="https://emann-potfolio.vercel.app"
        target="_blank"
        class="latest-portfolio-btn px-5 py-2.5 rounded-[100px] bg-accent text-white tracking-[0.42px] text-xs sm:text-sm font-[Montserrat-Bold] flex items-center gap-2 hover:scale-105 active:scale-95 shadow-md shadow-accent/20"
      >
        <span>Explore Latest Portfolio</span>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-4 h-4"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2.5"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M14 5l7 7m0 0l-7 7m7-7H3"
          />
        </svg>
      </a>

      <ul class="flex gap-5">
        <a
          href="https://linkedin.com/in/ifeoluwa-olajubaje-435547407"
          target="_blank"
          class="transition-all ease-in hover:text-accent hover:scale-110"
          ><i class="pi pi-linkedin"></i
        ></a>
        <a
          href="https://github.com/Emann-Code-01"
          target="_blank"
          class="transition-all ease-in hover:text-accent hover:scale-110"
          ><i class="pi pi-github"></i
        ></a>
        <a
          href="https://wa.link/cbphkn"
          target="_blank"
          class="transition-all ease-in hover:text-accent hover:scale-110"
          ><i class="pi pi-whatsapp"></i
        ></a>
        <a
          href="mailto:olajubajeifeoluwa93@gmail.com"
          class="transition-all ease-in hover:text-accent hover:scale-110"
          ><i class="pi pi-envelope"></i
        ></a>
      </ul>
    </footer>
  </section>
</template>

<script setup></script>

<style scoped>
.latest-portfolio-btn {
  /* Override global transition rule to prevent text/color fading, and only animate the scale transform */
  transition: transform 0.2s cubic-bezier(0.16, 1, 0.3, 1) !important;
}
</style>

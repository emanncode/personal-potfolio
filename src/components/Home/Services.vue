<template>
  <section
    class="max-w-7xl mx-auto pt-14 pb-20 flex flex-col items-center px-5 sm:px-10 justify-center"
  >
    <h2
      class="text-2xl font-bold tracking-[0.72px] mb-4 font-[Montserrat-Bold]"
    >
      My Services
    </h2>
    <p
      class="text-white opacity-30 text-sm tracking-[0.42px] mb-12 font-[Montserrat-SemiBold]"
    >
      Services I offer to my clients/employers
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 w-full cursor-default">
      <div
        v-for="service in services"
        :key="service.id"
        class="text-center py-10 px-8 bg-white bg-opacity-[4%] border border-transparent duration-300 hover:border-[#FFFFFF1A] rounded-[6px] hover:bg-primary hover:bg-opacity-40 transition-all ease-out flex flex-col items-center"
      >
        <div class="mb-4 text-red-500">
          <svg class="w-8 h-8 mx-auto" fill="currentColor" viewBox="0 0 24 24">
            <path :d="service.icon" />
          </svg>
        </div>
        <h4 class="mb-3 font-[Montserrat-Bold] text-white text-base">
          {{ service.title }}
        </h4>
        <p
          class="text-white text-opacity-40 text-xs mb-6! font-[Montserrat-SemiBold]"
        >
          Tools used to achieve this
        </p>
        <div class="flex flex-wrap gap-3 justify-center">
          <div
            v-for="tool in service.tools"
            :key="tool.name"
            class="flex gap-[6px] items-center"
          >
            <img
              :src="tool.icon"
              :alt="tool.name + ' logo'"
              loading="lazy"
              width="18"
              height="18"
              decoding="async"
              style="color: transparent"
            />
            <p
              class="text-white text-opacity-70 text-sm font-[Montserrat-SemiBold]"
            >
              {{ tool.name }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    id: 1,
    title: "Frontend Development",
    icon: "M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5",
    tools: [
      {
        name: "Javascript",
        icon: new URL("../../assets/javascript.svg", import.meta.url).href,
      },
      {
        name: "Vue.js",
        icon: new URL("../../assets/vue.png", import.meta.url).href,
      },
      {
        name: "ReactJs",
        icon: new URL("../../assets/react.png", import.meta.url).href,
      },
    ],
  },
  {
    id: 2,
    title: "Mobile Development",
    icon: "M17 2H7c-1.1 0-2 .9-2 2v16c0 1.1.9 2 2 2h10c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm-5 18c-.55 0-1-.45-1-1s.45-1 1-1 1 .45 1 1-.45 1-1 1zm5-3H7V5h10v12z",
    tools: [
      {
        name: "React Native",
        icon: new URL("../../assets/react.png", import.meta.url).href,
      },
    ],
  },
  {
    id: 3,
    title: "Backend Development",
    icon: "M20 6H4V4h16v2zm-2 4H6v2h12v-2zm2 6H4v2h16v-2z",
    tools: [
      {
        name: "PHP",
        icon: new URL("../../assets/php.png", import.meta.url).href,
      },
    ],
  },
  {
    id: 4,
    title: "Responsive Web Design",
    icon: "M4 6h16v2H4zm0 5h16v2H4zm0 5h16v2H4z",
    tools: [
      {
        name: "TailwindCSS",
        icon: new URL("../../assets/tailwind.svg", import.meta.url).href,
      },
    ],
  },
  {
    id: 5,
    title: "Web Performance",
    icon: "M13 2.05v2.02c3.95.49 7 3.85 7 7.93 0 3.21-1.81 6-4.72 7.72L13 17v5h5l-1.22-1.22C19.91 19.07 22 15.76 22 12c0-5.18-3.95-9.45-9-9.95zM11 2.05C5.95 2.55 2 6.82 2 12c0 3.76 2.09 7.07 5.22 8.78L6 22h5V2.05z",
    tools: [
      {
        name: "Git",
        icon: new URL("../../assets/git.svg", import.meta.url).href,
      },
    ],
  },
  {
    id: 6,
    title: "UI/UX",
    icon: "M12 3c-4.97 0-9 4.03-9 9s4.03 9 9 9 9-4.03 9-9-4.03-9-9-9zm0 16c-3.86 0-7-3.14-7-7s3.14-7 7-7 7 3.14 7 7-3.14 7-7 7zm1-11h-2v3H8v2h3v3h2v-3h3v-2h-3z",
    tools: [
      {
        name: "Figma",
        icon: new URL("../../assets/figma.svg", import.meta.url).href,
      },
    ],
  },
];
</script>

<style scoped></style>

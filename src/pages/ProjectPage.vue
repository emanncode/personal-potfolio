<template>
  <section class="px-5 pt-32 m:px-10">
    <div
      class="flex flex-col mx-auto max-w-7xl animate-fade-up animate-duration-[1500ms] animate-ease-out"
    >
      <div class="w-full mt-12">
        <div
          class="mb-8 text-center animate-fade-up animate-duration-[1500ms] animate-delay-[200ms] animate-ease-out"
        >
          <h2
            class="text-2xl font-[Montserrat-Bold] tracking-[0.54px] text-white mb-4"
          >
            Interactive Project Demo
          </h2>
          <p
            class="text-gray-400 tracking-[0.42px] font-[Montserrat-Regular] max-w-2xl mx-auto"
          >
            Experience my projects firsthand. Select a project below to interact
            with it directly in your browser.
          </p>
        </div>
        <div class="grid grid-cols-1 gap-4 mb-8 md:grid-cols-2 lg:grid-cols-3">
          <div
            @click="toggleCircle(index)"
            v-for="(project, index) in projects"
            :key="project.id"
            class="relative group cursor-pointer transition-all duration-300 ease-in-out bg-white bg-opacity-[8%] rounded-lg p-4 animate-fade-up animate-duration-[1500ms] animate-delay-[400ms] animate-ease-out border border-solid border-transparent hover:border-red-500 hover:bg-opacity-[12%] hover:scale-105"
          >
            <div class="relative mb-3 overflow-hidden rounded-lg">
              <img
                :src="project.url"
                :alt="project.title"
                loading="lazy"
                width="300"
                height="200"
                decoding="async"
                data-nimg="1"
                class="object-cover object-center w-full h-32 transition-transform duration-300 group-hover:scale-110"
                style="color: transparent"
              />
            </div>
            <div
              class="absolute inset-0 flex items-center justify-center transition-opacity duration-300 bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 rounded-lg"
            >
              <div class="text-center text-white">
                <div
                  class="w-8 h-8 mx-auto grid space-y-2 -my-16 justify-center place-items-center"
                >
                  <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M8 5v14l11-7z"></path>
                  </svg>
                  <span class="text-xs font-[Montserrat-Medium] text-nowrap"
                    >Launch Demo</span
                  >
                </div>
              </div>
            </div>
            <div>
              <h3 class="font-bold text-white tracking-[0.48px] mb-2">
                {{ project.title }}
              </h3>
              <p
                v-if="!expanded"
                class="text-sm text-gray-400 tracking-[0.42px] line-clamp-2"
              >
                <template v-if="index === 0">
                  {{ truncateText(project.description, 10) }}
                  <span v-if="project.description.split(' ').length > 10"
                    >...</span
                  >
                </template>
                <template v-else>
                  {{ project.description }}
                </template>
              </p>
            </div>
            <div
              v-if="activeIndex === index"
              class="absolute w-3 h-3 bg-red-500 rounded-full top-2 right-2 animate-pulse"
            ></div>
          </div>
        </div>
        <div>
          <div
            v-if="activeIndex !== null"
            ref="previewRef"
            class="relative animate-fade-up animate-duration-[1000ms] animate-ease-out"
          >
            <div
              class="relative mb-4 p-4 bg-white bg-opacity-[8%] rounded-lg border border-red-500 border-opacity-30"
            >
              <button
                @click.stop="cancelCircle"
                class="absolute p-2 text-gray-400 transition-colors duration-200 top-4 right-4 hover:text-white"
              >
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path
                    d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"
                  ></path>
                </svg>
              </button>
              <div class="pr-12">
                <h3
                  class="text-xl font-[Montserrat-Bold] text-white tracking-[0.48px]"
                >
                  {{ projects[activeIndex]?.title || "Project Name" }}
                </h3>
                <p class="text-sm text-gray-400 tracking-[0.42px] mt-1">
                  {{ projects[activeIndex]?.description }}
                </p>
                <p
                  v-if="projects[activeIndex]?.stack"
                  class="text-gray-400 tracking-wide mt-1"
                >
                  <span class="font-[Montserrat-SemiBold]">stacks</span>:
                  {{ projects[activeIndex]?.stack }}
                </p>
                <p
                  v-if="projects[activeIndex]?.API"
                  class="text-gray-400 tracking-wide mt-1"
                >
                  <span class="font-[Montserrat-SemiBold]">API</span>:
                  {{ projects[activeIndex]?.API }}
                </p>
                <p
                  v-if="projects[activeIndex]?.designTool"
                  class="text-gray-400 tracking-wide mt-1"
                >
                  <span class="font-[Montserrat-SemiBold]">Design Tool</span>:
                  {{ projects[activeIndex]?.designTool }}
                </p>
              </div>
              <div
                v-if="isLoading && !isGithubLink"
                class="flex flex-col items-center justify-center py-12 text-center"
              >
                <svg
                  class="w-8 h-8 animate-spin text-red-500 mb-3"
                  fill="none"
                  viewBox="0 0 24 24"
                >
                  <circle
                    class="opacity-25"
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="4"
                  ></circle>
                  <path
                    class="opacity-75"
                    fill="currentColor"
                    d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"
                  ></path>
                </svg>
                <p class="text-gray-300 text-sm">
                  Loading
                  <span class="font-semibold text-white">{{
                    projects[activeIndex]?.title
                  }}</span
                  >...
                </p>
              </div>
              <div class="mt-4">
                <a
                  :href="projects[activeIndex]?.link || ''"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="relative inline-flex items-center gap-1 group px-4 py-2 text-sm font-medium text-white transition-all duration-400 bg-red-600 rounded-lg hover:bg-red-700"
                >
                  <svg
                    class="overflow-hidden animate-pulse max-w-0 opacity-0 transition-all duration-300 group-hover:max-w-xs group-hover:opacity-100 w-4 h-4"
                    fill="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path
                      d="M10 6L8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z"
                    ></path>
                  </svg>
                  {{ isGithubLink ? "Open GitHub" : "Open Full Site" }}
                </a>
              </div>
              <div
                v-if="githubLink"
                v-show="!isLoading"
                class="absolute bottom-4 right-4 inline-block"
              >
                <div
                  class="relative px-2 font-[Montserrat-SemiBold] text-gray-400 border border-white border-opacity-30 rounded-full transition-all duration-300 animate-fade-up hover:text-white"
                >
                  <a
                    :href="projects[activeIndex]?.githubLink || ''"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1 group"
                  >
                    <span>GitHub</span>
                    <span
                      class="overflow-hidden max-w-0 opacity-0 transition-all duration-300 group-hover:max-w-xs group-hover:opacity-100"
                    >
                      Link
                    </span>
                  </a>
                </div>
              </div>
            </div>
            <div
              v-show="!isLoading"
              v-if="!isGithubLink"
              class="relative overflow-hidden bg-white border border-red-500 rounded-lg border-opacity-30"
            >
              <iframe
                :src="projects[activeIndex]?.link || ''"
                class="w-full h-[600px] border-0"
                :title="projects[activeIndex]?.title || 'Project Name'"
                sandbox="allow-scripts allow-same-origin allow-forms allow-popups allow-modals"
                @load="iframeLoaded"
              ></iframe>
            </div>
          </div>
          <div
            v-else
            class="py-12 text-center animate-fade-up animate-duration-[1500ms] animate-delay-[600ms] animate-ease-out"
          >
            <div class="w-16 h-16 mx-auto mb-4 text-gray-600">
              <svg
                class="w-full h-full"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-5 14H7v-2h7v2zm3-4H7v-2h10v2zm0-4H7V7h10v2z"
                ></path>
              </svg>
            </div>
            <p class="text-gray-400 tracking-[0.42px] max-w-md mx-auto">
              Choose any project from the grid above for a preview.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, nextTick, computed } from "vue";

const projects = [
  {
    id: 1,
    title: "Light & Dark Mode Navbar",
    url: new URL("@/assets/NavBar Design.png", import.meta.url).href,
    description:
      "A responsive navigation bar with seamless light and dark mode switching. Built with clean architecture and smooth transitions to enhance user experience across different themes.",
    link: "https://github.com/Emann-Code-01/nav-bar-design.git",
    stack: "HTML, CSS, Vanilla JavaScript",
  },
  {
    id: 2,
    title: "Personal Portfolio",
    url: new URL("@/assets/potfolio.png", import.meta.url).href,
    description:
      "My current portfolio website featuring an interactive project showcase with live demos. Built with modern frontend practices, fully responsive design, and smooth animations.",
    link: "https://emanncode.vercel.app",
    githubLink: "https://github.com/Emann-Code-01/personal-potfolio.git",
    stack: "Vue.js, Tailwind CSS",
  },
  {
    id: 3,
    title: "Ultimate Image Gallery",
    url: new URL("@/assets/image-gallery.png", import.meta.url).href,
    description:
      "Advanced image gallery with real-time search, category filters, and dual viewing modes (grid + slideshow). Demonstrates strong JavaScript logic and smooth user interactions.",
    link: "https://github.com/Emann-Code-01/Image-Gallery.git",
    stack: "HTML, CSS, Vanilla JavaScript",
  },
  {
    id: 4,
    title: "FilmRitz - Movie Discovery Platform",
    url: new URL("@/assets/FilmritzImage.png", import.meta.url).href,
    description:
      "A sleek Netflix-inspired movie exploration app that fetches trending movies, details, and posters from TMDB API. Features modern UI, smooth navigation, and responsive design.",
    link: "https://filmritz.vercel.app/ng/",
    githubLink: "https://github.com/Emann-Code-01/movie-explorer.git",
    stack: "Vue.js, TypeScript, Tailwind CSS, TMDB API",
  },
  {
    id: 5,
    title: "Food Delivery App Landing Screen",
    url: new URL("@/assets/ASS1.png", import.meta.url).href,
    description:
      "Modern mobile-first landing screen for a food delivery app showcasing key benefits and user value proposition. Designed with attention to typography, spacing, and visual hierarchy.",
    link: "https://www.figma.com/design/O8mZRk9aXGkeU3tKCBNb0V/ASS1?node-id=0-1&t=CZoc8hg4kIKm6ZbH-1",
    designTool: "Figma",
    stack: "UI/UX Design",
  },
  {
    id: 6,
    title: "EmannCode Image Gallery",
    url: new URL("@/assets/Galley.png", import.meta.url).href,
    description:
      "Feature-rich image gallery application built with React. Includes search functionality, clean UI, and smooth interactions. Demonstrates solid React and TypeScript skills.",
    link: "https://github.com/Emann-Code-01/image-gallery-react.git",
    stack: "React.js, TypeScript, Tailwind CSS",
  },
  {
    id: 7,
    title: "Mariam Bhadmus Portfolio",
    url: new URL("@/assets/mariam.png", import.meta.url).href,
    description:
      "High-end interactive portfolio website with advanced animations, 3D effects, and smooth page transitions. Built using modern React ecosystem and performance optimization techniques.",
    link: "https://mariam-potfolio.vercel.app/",
    githubLink: "https://github.com/Emann-Code-01/mariam-potfolio",
    stack: "React 19, TypeScript, Tailwind CSS, Framer Motion, GSAP, Three.js",
  },
  {
    id: 8,
    title: "Uniflow",
    url: new URL("@/assets/uniflow.png", import.meta.url).href,
    description:
      "Full-stack cross-platform platform featuring a React Native mobile app and Next.js web admin panel. Includes real-time synchronization, authentication, and smooth animations across devices.",
    link: "https://uniflow-ebon.vercel.app/",
    githubLink: "https://github.com/Emann-Code-01/uniflow",
    stack:
      "Next.js, React Native, Expo, TypeScript, Tailwind CSS, Supabase, Framer Motion",
  },
  {
    id: 9,
    title: "Macrozone",
    url: new URL("@/assets/macrozone.png", import.meta.url).href,
    description:
      "Cross-platform mobile application built with React Native and Expo. Features TypeScript best practices, smooth animations, responsive design, and excellent user experience across iOS, Android, and web.",
    githubLink: "https://github.com/Emann-Code-01/macrozone",
    stack: "React Native, Expo, TypeScript",
  },
];

const activeIndex = ref(null);
const previewRef = ref(null);
const isLoading = ref(false);
const expanded = ref(false);

function toggleCircle(index) {
  activeIndex.value = index;
  isLoading.value = true;
  nextTick(() => {
    if (previewRef.value) {
      previewRef.value.scrollIntoView({
        behavior: "smooth",
        block: "start",
      });
    }
  });
}

function cancelCircle() {
  activeIndex.value = null;
  isLoading.value = false;
}

function iframeLoaded() {
  isLoading.value = false;
}

const isGithubLink = computed(() => {
  if (activeIndex.value === null) return false;
  return projects[activeIndex.value]?.link?.includes(".git");
});

const githubLink = computed(() => {
  if (activeIndex.value === null) return true;
  return projects[activeIndex.value]?.githubLink?.includes(".git");
});

function truncateText(text, limit = 10) {
  const words = text.split(" ");
  return words.length > limit ? words.slice(0, limit).join(" ") : text;
}
</script>

<style scoped></style>

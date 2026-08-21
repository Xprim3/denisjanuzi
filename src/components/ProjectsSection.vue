<template>
  <section id="projects" class="py-20 sm:py-24 md:py-32 px-4 sm:px-6 lg:px-8 relative z-10">
    <div class="container mx-auto max-w-7xl">
      <!-- Section Header -->
      <div class="mb-16 sm:mb-20 md:mb-24" v-reveal>
        <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-accent-blue/10 border border-accent-blue/20 mb-6">
          <div class="w-2 h-2 rounded-full bg-accent-blue"></div>
          <span class="text-sm font-medium text-gray-300">Portfolio</span>
        </div>
        
        <h2 class="text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-bold mb-6 leading-tight">
          {{ $t('projects.title') }} 
          <span class="bg-gradient-to-r from-accent-blue via-accent-indigo to-accent-cyan bg-clip-text text-transparent">
            {{ $t('projects.titleHighlight') }}
          </span>
        </h2>
        
        <p class="text-gray-400 text-lg sm:text-xl md:text-2xl max-w-3xl leading-relaxed">
          {{ $t('projects.subtitle') }}
        </p>
      </div>

      <!-- Projects Grid - Asymmetric Layout -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-6 lg:gap-8">
        <a
          v-for="(project, index) in projects"
          :key="index"
          :href="project.liveUrl || '#'"
          target="_blank"
          rel="noopener noreferrer"
          v-reveal="index * 90"
          :class="[
            'group relative overflow-hidden rounded-2xl border border-gray-800/50 hover-lift card-glow cursor-pointer',
            index === 0 || index === 4 ? 'lg:col-span-7' : 'lg:col-span-5',
            'flex flex-col'
          ]"
        >
          <!-- Project Image -->
          <div class="relative overflow-hidden" :class="[index === 0 || index === 4 ? 'h-72 sm:h-80 md:h-96' : 'h-64 sm:h-72 md:h-80']">
            <!-- Gradient Overlay -->
            <div class="absolute inset-0 bg-gradient-to-t from-dark-card via-dark-card/60 to-transparent z-10 opacity-80 group-hover:opacity-70 transition-opacity duration-500"></div>
            
            <!-- Screenshot -->
            <img
              v-if="project.screenshot"
              :src="project.screenshot"
              :alt="`${getProjectTitle(project.key)} - ${getProjectDescription(project.key)}`"
              class="absolute inset-0 w-full h-full object-cover object-top transition-transform duration-700 group-hover:scale-110"
              loading="lazy"
            />
            
            <!-- Fallback -->
            <div v-else class="absolute inset-0 bg-gradient-to-br from-accent-blue/20 via-accent-indigo/20 to-accent-cyan/20 flex items-center justify-center">
              <div class="text-8xl opacity-20 group-hover:opacity-30 transition-opacity">
                {{ project.icon }}
              </div>
            </div>
            
            <!-- Corner Badge -->
            <div class="absolute top-4 right-4 z-20 px-3 py-1.5 rounded-lg bg-white/10 backdrop-blur-md border border-white/20 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
              <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </div>
          </div>

          <!-- Project Content -->
          <div class="relative z-20 p-6 sm:p-8 bg-gradient-to-br from-dark-card to-dark-secondary flex-1 flex flex-col">
            <div class="flex-1">
              <h3 class="text-xl sm:text-2xl font-bold text-white mb-3 group-hover:text-accent-blue transition-colors">
                {{ getProjectTitle(project.key) }}
              </h3>
              
              <p class="text-gray-400 text-sm sm:text-base leading-relaxed mb-4">
                {{ getProjectDescription(project.key) }}
              </p>
            </div>
            
            <!-- Website Link -->
            <div v-if="project.website" class="flex items-center gap-2 text-accent-blue text-sm font-medium group-hover:gap-3 transition-all">
              <span>{{ project.website }}</span>
              <svg class="w-4 h-4 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
              </svg>
            </div>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const screenshotErrors = ref<Record<number, boolean>>({})

const handleScreenshotError = (event: Event, index: number) => {
  screenshotErrors.value[index] = true
}

interface Project {
  key: string
  technologies: string[]
  icon: string
  liveUrl?: string
  githubUrl?: string
  screenshot?: string
  website?: string
}

const projects: Project[] = [
  {
    key: 'digitalMenu',
    technologies: [],
    icon: '🍽️',
    liveUrl: 'https://www.skanom.com',
    githubUrl: undefined,
    screenshot: '/skanom.png',
    website: 'www.skanom.com'
  },
  {
    key: 'adria',
    technologies: [],
    icon: '🍕',
    liveUrl: 'https://www.adriatrier.de',
    githubUrl: undefined,
    screenshot: '/adria.png',
    website: 'www.adriatrier.de'
  },
  {
    key: 'cleanGenerale',
    technologies: [],
    icon: '🧹',
    liveUrl: 'https://cleangenerale.com/',
    githubUrl: undefined,
    screenshot: '/Cleangenerale.png',
    website: 'www.cleangenerale.com'
  },
  {
    key: 'ivofresh',
    technologies: [],
    icon: '🥤',
    liveUrl: 'https://www.ivofresh.com',
    githubUrl: undefined,
    screenshot: 'https://www.ivofresh.com/logo.png',
    website: 'www.ivofresh.com'
  },
  {
    key: 'euromiti',
    technologies: [],
    icon: '⛽',
    liveUrl: 'https://euromitinew.vercel.app/',
    githubUrl: undefined,
    screenshot: '/euromiti.png',
    website: 'www.euromiti-ks.com'
  },
  {
    key: 'royalCeramics',
    technologies: [],
    icon: '🛁',
    liveUrl: 'https://royalceramica-ks.com/',
    githubUrl: undefined,
    screenshot: '/royal-ceramica.png',
    website: 'www.royalceramica-ks.com'
  },
  {
    key: 'yummyPita',
    technologies: [],
    icon: '🥙',
    liveUrl: 'https://yummy-six-pi.vercel.app/',
    githubUrl: undefined,
    screenshot: '/yummy-pita.png',
    website: 'www.yummypita-ks.com'
  },
]

const getProjectTitle = (key: string) => {
  return t(`projects.${key}.title`)
}

const getProjectDescription = (key: string) => {
  return t(`projects.${key}.description`)
}
</script>

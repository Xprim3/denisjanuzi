<template>
  <section id="about" class="py-20 sm:py-24 md:py-32 px-4 sm:px-6 lg:px-8 relative z-10">
    <div class="container mx-auto max-w-7xl">
      <!-- Section Header -->
      <div class="mb-16 sm:mb-20" v-reveal>
        <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-accent-indigo/10 border border-accent-indigo/20 mb-6">
          <div class="w-2 h-2 rounded-full bg-accent-indigo"></div>
          <span class="text-sm font-medium text-gray-300">About</span>
        </div>
        
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-bold mb-6 leading-tight">
          {{ $t('about.myStory') }}
        </h2>
      </div>

      <div class="grid lg:grid-cols-12 gap-8 lg:gap-12 items-start">
        <!-- Profile Card -->
        <div class="lg:col-span-4" v-reveal>
          <div class="sticky top-24">
            <div class="group relative overflow-hidden rounded-2xl border border-gray-800/50">
              <!-- Background Gradient -->
              <div class="absolute -inset-1 bg-gradient-to-br from-accent-blue/10 via-accent-indigo/10 to-accent-cyan/10 blur-xl opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
              
              <div class="relative bg-gradient-to-br from-dark-card to-dark-secondary">
                <!-- Profile Image -->
                <div class="relative h-80 overflow-hidden">
                  <img 
                    v-if="profileImage && !imageError"
                    :src="profileImage" 
                    alt="Denis Januzi"
                    class="w-full h-full object-cover object-[68%_18%] transition-transform duration-700 group-hover:scale-105"
                    @error="handleImageError"
                  />
                  <div v-else class="w-full h-full bg-gradient-to-br from-accent-blue/20 to-accent-indigo/20 flex items-center justify-center">
                    <div class="w-32 h-32 bg-gradient-to-br from-accent-blue to-accent-indigo rounded-full flex items-center justify-center shadow-lg">
                      <span class="text-white text-4xl font-bold">DJ</span>
                    </div>
                  </div>
                  
                  <!-- Overlay -->
                  <div class="absolute inset-0 bg-gradient-to-t from-dark-card via-dark-card/20 to-transparent"></div>
                </div>

                <!-- Personal Info -->
                <div class="p-6 sm:p-8 space-y-6">
                  <div>
                    <h3 class="text-2xl sm:text-3xl font-bold text-white mb-2">{{ personalInfo.name }}</h3>
                    <p class="text-accent-blue font-medium">Web Developer</p>
                  </div>
                  
                  <div class="space-y-4 text-sm">
                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-lg bg-accent-blue/10 flex items-center justify-center flex-shrink-0">
                        <svg class="w-4 h-4 text-accent-blue" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                        </svg>
                      </div>
                      <div>
                        <p class="text-gray-500 text-xs mb-1">{{ $t('about.birthday') }}</p>
                        <p class="text-white font-medium">{{ personalInfo.birthday }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-lg bg-accent-indigo/10 flex items-center justify-center flex-shrink-0">
                        <svg class="w-4 h-4 text-accent-indigo" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                        </svg>
                      </div>
                      <div>
                        <p class="text-gray-500 text-xs mb-1">{{ $t('about.location') }}</p>
                        <p class="text-white font-medium">{{ personalInfo.location }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="w-8 h-8 rounded-lg bg-accent-cyan/10 flex items-center justify-center flex-shrink-0">
                        <svg class="w-4 h-4 text-accent-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129" />
                        </svg>
                      </div>
                      <div class="flex-1">
                        <p class="text-gray-500 text-xs mb-2">{{ $t('about.languages') }}</p>
                        <div class="flex flex-wrap gap-1.5">
                          <span 
                            v-for="lang in personalInfo.languages" 
                            :key="lang.name"
                            class="px-2 py-1 text-xs font-medium bg-white/5 border border-white/10 rounded text-gray-300"
                          >
                            {{ lang.name }}
                          </span>
                        </div>
                      </div>
                    </div>
                  </div>
                  
                  <!-- Tech Stack -->
                  <div class="pt-6 border-t border-gray-800/50">
                    <p class="text-gray-500 text-xs mb-3">{{ $t('about.techStack') }}</p>
                    <div class="flex flex-wrap gap-2">
                      <span 
                        v-for="tech in personalInfo.primaryTech.slice(0, 6)" 
                        :key="tech"
                        class="px-3 py-1.5 text-xs font-medium bg-gradient-to-r from-accent-blue/10 to-accent-indigo/10 border border-accent-blue/20 rounded-lg text-gray-300"
                      >
                        {{ tech }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Story & Career Content -->
        <div class="lg:col-span-8 space-y-8" v-reveal="{ delay: 100 }">
          <!-- Story Paragraphs -->
          <div class="prose prose-lg prose-invert max-w-none space-y-6">
            <p class="text-gray-300 text-lg sm:text-xl leading-relaxed">
              {{ $t('about.story1') }}
            </p>
            <p class="text-gray-300 text-lg sm:text-xl leading-relaxed">
              {{ $t('about.story2') }}
            </p>
            <p class="text-gray-300 text-lg sm:text-xl leading-relaxed">
              {{ $t('about.story3') }}
            </p>
            <p class="text-gray-300 text-lg sm:text-xl leading-relaxed">
              {{ $t('about.story4') }}
            </p>
          </div>

          <!-- Career Cards Grid -->
          <div class="grid sm:grid-cols-2 gap-6 mt-12">
            <!-- Full-Time Career -->
            <div class="group relative overflow-hidden rounded-2xl border border-gray-800/50 bg-gradient-to-br from-dark-card to-dark-secondary p-8 hover-lift card-glow" v-reveal="{ delay: 180 }">
              <!-- Icon -->
              <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-accent-blue/20 to-accent-indigo/20 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <svg class="w-7 h-7 text-accent-blue" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              
              <h4 class="text-xl sm:text-2xl font-bold text-white mb-3">{{ $t('about.fullTimeCareer') }}</h4>
              
              <p class="text-accent-blue font-medium mb-4">
                {{ $t('about.fullTimeJobTitle') }} {{ $t('common.at') }} {{ $t('about.fullTimeJobCompany') }}
              </p>
              
              <p class="text-gray-400 leading-relaxed">
                {{ $t('about.fullTimeJobDescription') }}
              </p>
            </div>

            <!-- Coding Focus -->
            <div class="group relative overflow-hidden rounded-2xl border border-gray-800/50 bg-gradient-to-br from-dark-card to-dark-secondary p-8 hover-lift card-glow" v-reveal="{ delay: 260 }">
              <!-- Icon -->
              <div class="w-14 h-14 rounded-xl bg-gradient-to-br from-accent-indigo/20 to-accent-cyan/20 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <svg class="w-7 h-7 text-accent-indigo" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
                </svg>
              </div>
              
              <h4 class="text-xl sm:text-2xl font-bold text-white mb-3">{{ $t('about.codingFocus') }}</h4>
              
              <p class="text-gray-400 leading-relaxed mb-4">
                {{ $t('about.codingDescription1') }}
              </p>
              
              <p class="text-gray-400 leading-relaxed">
                {{ $t('about.codingDescription2') }}
              </p>
            </div>
          </div>

          <!-- Hobbies & Interests -->
          <div class="flex flex-wrap gap-3 pt-8 border-t border-gray-800/50" v-reveal="{ delay: 340 }">
            <span class="text-gray-500 text-sm font-medium">{{ $t('about.hobbies') }}:</span>
            <div class="flex flex-wrap gap-2">
              <span 
                v-for="hobby in hobbies" 
                :key="hobby"
                class="px-3 py-1.5 text-sm font-medium bg-white/5 border border-white/10 rounded-lg text-gray-300 hover:bg-white/10 transition-colors"
              >
                {{ hobby }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const imageError = ref(false)
// Profile image - place your image in the public folder as 'profile.png'
const profileImage = ref<string | null>('/profile.png')

const handleImageError = () => {
  imageError.value = true
}

const personalInfo = {
  name: 'Denis Januzi',
  birthday: 'May 15, 1989',
  location: 'Trier, Germany',
  languages: [
    { name: 'Albanian', level: 'Native' },
    { name: 'Croatian', level: 'Fluent' },
    { name: 'English', level: 'Fluent' },
    { name: 'German', level: 'Fluent' }
  ],
  primaryTech: [
    'HTML',
    'CSS',
    'JavaScript',
    'Vue.js',
    'TypeScript',
    'React',
    'Node.js',
    'PostgreSQL',
    'MongoDB',
    'Git',
    'Docker'
  ],
  availability: 'Available for remote projects outside working hours',
  email: 'denis@example.com' // Optional - set to null or empty string to hide
}

const hobbies = computed(() => [
  t('about.hobbyList.webDevelopment'),
  t('about.hobbyList.learning'),
  t('about.hobbyList.traveling')
])
</script>

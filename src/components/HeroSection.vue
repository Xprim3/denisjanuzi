<template>
  <section id="home" class="min-h-screen flex items-center justify-center pt-24 sm:pt-28 md:pt-32 pb-16 sm:pb-20 md:pb-24 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
    <!-- Modern Dot Pattern -->
    <div class="absolute inset-0 dot-pattern opacity-30"></div>
    
    <div class="container mx-auto max-w-7xl relative z-10">
      <div class="grid lg:grid-cols-12 gap-8 sm:gap-12 lg:gap-16 items-center">
        <!-- Left Content - Asymmetric -->
        <div class="lg:col-span-7 space-y-6 sm:space-y-8">
          <!-- Logo Badge -->
          <div class="inline-flex items-center gap-3 px-4 py-2 rounded-full bg-gradient-to-r from-accent-blue/10 via-accent-indigo/10 to-accent-cyan/10 border border-accent-blue/20 hero-enter hero-delay-1">
            <div class="w-2 h-2 rounded-full bg-accent-cyan animate-pulse"></div>
            <span class="text-sm font-medium text-gray-300">Available for projects</span>
          </div>
          
          <!-- Headline with Modern Typography -->
          <h1 class="hero-enter hero-delay-2">
            <span class="block text-5xl sm:text-6xl md:text-7xl lg:text-8xl font-bold leading-none tracking-tight">
              {{ $t('hero.headline') }}
            </span>
            <span class="block text-5xl sm:text-6xl md:text-7xl lg:text-8xl font-bold leading-none tracking-tight mt-2 bg-gradient-to-r from-accent-blue via-accent-indigo to-accent-cyan bg-clip-text text-transparent animate-gradient-shift" style="background-size: 200% auto;">
              {{ $t('hero.headlineHighlight') }}<span class="text-white">.</span>
            </span>
          </h1>

          <!-- Description -->
          <p class="text-gray-400 text-lg sm:text-xl md:text-2xl leading-relaxed max-w-2xl hero-enter hero-delay-3">
            {{ $t('hero.description') }}
          </p>

          <!-- CTA Buttons -->
          <div class="flex flex-col sm:flex-row gap-4 pt-6 hero-enter hero-delay-4">
            <button
              @click="smoothScroll('projects')"
              class="group relative px-8 py-4 bg-gradient-to-r from-accent-blue to-accent-indigo rounded-xl font-semibold text-base overflow-hidden transition-all duration-300 hover:shadow-lg hover:shadow-accent-blue/25 hover:scale-105"
            >
              <span class="relative z-10 flex items-center justify-center gap-2">
                {{ $t('hero.viewProjects') }}
                <svg class="w-5 h-5 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                </svg>
              </span>
            </button>
            <button
              @click="smoothScroll('about')"
              class="px-8 py-4 bg-transparent border-2 border-gray-700 hover:border-accent-blue text-white rounded-xl font-semibold text-base transition-all duration-300 hover:bg-accent-blue/5"
            >
              {{ $t('hero.aboutMe') }}
            </button>
          </div>
        </div>

        <!-- Right Visual - Modern Geometric Cards -->
        <div class="lg:col-span-5 relative hero-enter hero-delay-3">
          <!-- Main Featured Card -->
          <div class="relative group">
            <!-- Background Glow -->
            <div class="absolute -inset-1 bg-gradient-to-r from-accent-blue via-accent-indigo to-accent-cyan rounded-2xl blur-xl opacity-20 group-hover:opacity-30 transition duration-500"></div>
            
            <!-- Card Content -->
            <div class="relative bg-gradient-to-br from-dark-card to-dark-secondary rounded-2xl border border-gray-800/50 p-8 space-y-6 overflow-hidden">
              <!-- Decorative Elements -->
              <div class="absolute top-0 right-0 w-64 h-64 bg-accent-blue/5 rounded-full blur-3xl"></div>
              <div class="absolute bottom-0 left-0 w-48 h-48 bg-accent-indigo/5 rounded-full blur-3xl"></div>
              
              <!-- Content -->
              <div class="relative z-10 space-y-4">
                <div class="flex items-center gap-3">
                  <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-accent-blue to-accent-indigo flex items-center justify-center">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
                    </svg>
                  </div>
                  <div>
                    <div class="text-xs text-gray-500 font-medium uppercase tracking-wide">Developer</div>
                    <div class="text-xl font-bold text-white">Denis Januzi</div>
                  </div>
                </div>
                
                <!-- Tech Stack Badges -->
                <div class="flex flex-wrap gap-2">
                  <span v-for="tech in ['Vue.js', 'TypeScript', 'Node.js']" :key="tech" 
                    class="px-3 py-1.5 text-xs font-medium bg-white/5 border border-white/10 rounded-lg text-gray-300 hover:bg-white/10 transition-colors">
                    {{ tech }}
                  </span>
                </div>
                
                <!-- Stats -->
                <div class="grid grid-cols-3 gap-4 pt-4 border-t border-gray-800/50">
                  <div>
                    <div class="text-2xl font-bold text-accent-blue">7+</div>
                    <div class="text-xs text-gray-500">Projects</div>
                  </div>
                  <div>
                    <div class="text-2xl font-bold text-accent-indigo">4</div>
                    <div class="text-xs text-gray-500">Languages</div>
                  </div>
                  <div>
                    <div class="text-2xl font-bold text-accent-cyan">10+</div>
                    <div class="text-xs text-gray-500">Technologies</div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Floating Mini Cards -->
          <div class="hidden lg:block absolute -bottom-6 -left-12 w-48 h-32 bg-gradient-to-br from-accent-blue/10 to-transparent rounded-xl border border-accent-blue/20 p-4 backdrop-blur-sm animate-float-subtle" style="animation-delay: 0.5s;">
            <div class="text-xs text-gray-500 mb-2">Based in</div>
            <div class="text-lg font-bold text-white">Trier, Germany</div>
            <div class="text-xs text-gray-400 mt-1">🇩🇪 Available remotely</div>
          </div>
          
          <div class="hidden lg:block absolute -top-6 -right-8 w-40 h-28 bg-gradient-to-br from-accent-indigo/10 to-transparent rounded-xl border border-accent-indigo/20 p-4 backdrop-blur-sm animate-float-subtle" style="animation-delay: 1s;">
            <div class="text-xs text-gray-500 mb-2">Focus</div>
            <div class="text-sm font-semibold text-white">Full-Stack Web Development</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const smoothScroll = (id: string) => {
  const element = document.getElementById(id)
  if (element) {
    const headerOffset = 80
    const elementPosition = element.getBoundingClientRect().top
    const offsetPosition = elementPosition + window.pageYOffset - headerOffset

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    })
  }
}
</script>

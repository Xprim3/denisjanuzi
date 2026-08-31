<template>
  <div class="min-h-screen bg-dark-bg relative">
    <!-- Global Background Decorations -->
    <div class="fixed inset-0 pointer-events-none z-0">
      <div class="bg-gradient-orb bg-gradient-orb-1"></div>
      <div class="bg-gradient-orb bg-gradient-orb-2"></div>
      <div class="bg-gradient-orb bg-gradient-orb-3"></div>
      <div class="grid-pattern"></div>
      <div class="floating-shape floating-shape-1"></div>
      <div class="floating-shape floating-shape-2"></div>
      <div class="floating-shape floating-shape-3"></div>
    </div>

    <NavHeader />

    <HeroSection />

    <div class="relative">
      <div class="section-overlay"></div>
      <AboutSection />
    </div>

    <div class="relative">
      <div class="section-overlay"></div>
      <ProjectsSection />
    </div>

    <div class="relative">
      <div class="section-overlay"></div>
      <ContactSection />
    </div>

    <div class="relative z-10">
      <Footer />
    </div>

    <transition name="scroll-top">
      <button
        v-if="showScrollTop"
        @click="scrollToTop"
        class="fixed bottom-8 right-8 z-50 w-12 h-12 bg-accent-blue hover:bg-accent-light text-white rounded-full shadow-lg flex items-center justify-center transition-all duration-300 transform hover:scale-110 hover:shadow-accent-blue/40 animate-fade-in"
        aria-label="Scroll to top"
      >
        <i class="fas fa-arrow-up text-xl"></i>
      </button>
    </transition>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import NavHeader from '../components/NavHeader.vue'
import HeroSection from '../components/HeroSection.vue'
import AboutSection from '../components/AboutSection.vue'
import ProjectsSection from '../components/ProjectsSection.vue'
import ContactSection from '../components/ContactSection.vue'
import Footer from '../components/Footer.vue'

const showScrollTop = ref(false)

const handleScroll = () => {
  showScrollTop.value = window.scrollY > 300
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

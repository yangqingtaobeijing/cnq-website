<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import BusinessGrid from './components/BusinessGrid.vue'
import ThemesSection from './components/ThemesSection.vue'
import ProcessSection from './components/ProcessSection.vue'
import CaseStudies from './components/CaseStudies.vue'
import TeamSection from './components/TeamSection.vue'
import LeaderSection from './components/LeaderSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <div class="bg-background text-on-background font-body-md antialiased overflow-x-hidden selection:bg-vibrant-orange selection:text-cloud-white flex flex-col min-h-screen">
    <NavBar />
    
    <main class="flex-grow">
      <HeroSection />
      <AboutSection />
      <ThemesSection />
      <BusinessGrid />
      <ProcessSection />
      <CaseStudies />
      <TeamSection />
      <LeaderSection />
    </main>

    <FooterSection />
  </div>
</template>

<style>
/* Global styles for smooth scrolling and base text styles */
html {
  scroll-behavior: smooth;
}
</style>

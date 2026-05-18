<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}
</script>

<template>
  <nav class="sticky top-0 z-50 bg-cloud-white dark:bg-background shadow-sm full-width w-full transition-colors duration-300">
    <div class="flex justify-between items-center px-margin-mobile md:px-margin-desktop w-full max-w-max-width mx-auto h-20">
      <!-- Brand Logo -->
      <a class="flex items-center gap-2" href="#">
        <img alt="北京趁年轻户外运动 Logo" class="h-10 w-10 object-contain rounded-full" src="https://lh3.googleusercontent.com/aida/ADBb0uiH1eTMMeHVNpAjFyO0bIluO7vG5Rm5W98WjCvJL0OURFxpRnCXoFX2Mq4-J8UIhQRezJPjCjM2M8gIPYUROGdBNH89pEIq5HBdSUYAUuq8xe5LVcUHJb_smdXM8wPPUIwwnw9TYHWhj6HSDhgyjTEqGO90E517VBa8JSCWGWVoRbJep-o7lesFG57aAdwhLE4ob7MT24xY7CEmPBrdJDkzmuoR-RZAEWxIDemidmfp13sFI3MPCWAIH57a"/>
        <span class="text-headline-md font-headline-md font-bold text-vibrant-orange dark:text-inverse-primary hidden md:block">北京趁年轻户外运动</span>
      </a>

      <!-- Desktop Navigation -->
      <ul class="hidden md:flex items-center gap-8">
        <li><a class="font-label-bold text-label-bold text-vibrant-orange dark:text-inverse-primary border-b-2 border-vibrant-orange pb-1 hover:text-vibrant-orange transition-colors duration-200" href="#">首页</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray dark:text-on-surface-variant hover:text-vibrant-orange transition-colors duration-200" href="#business">团建业务</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray dark:text-on-surface-variant hover:text-vibrant-orange transition-colors duration-200" href="#cases">徒步路线</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray dark:text-on-surface-variant hover:text-vibrant-orange transition-colors duration-200" href="#about">关于我们</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray dark:text-on-surface-variant hover:text-vibrant-orange transition-colors duration-200" href="#contact">联系我们</a></li>
      </ul>

      <!-- Trailing Action -->
      <div class="flex items-center gap-4">
        <button class="hidden md:flex items-center justify-center h-12 px-6 rounded bg-vibrant-orange text-cloud-white font-label-bold hover:bg-surface-tint transition-colors duration-200 shadow-md shadow-vibrant-orange/10 transform hover:-translate-y-0.5">
          立即咨询
        </button>
        <!-- Mobile Menu Icon -->
        <button class="md:hidden text-on-background" @click="toggleMenu">
          <span class="material-symbols-outlined" style="font-size: 28px;">{{ isMenuOpen ? 'close' : 'menu' }}</span>
        </button>
      </div>
    </div>
    <!-- Mobile Menu Dropdown -->
    <div v-if="isMenuOpen" class="md:hidden bg-cloud-white border-t border-surface-container absolute w-full left-0 top-20 shadow-lg pb-4">
      <ul class="flex flex-col px-margin-mobile pt-4 gap-4">
        <li><a class="font-label-bold text-label-bold text-vibrant-orange block py-2" href="#" @click="toggleMenu">首页</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray block py-2" href="#business" @click="toggleMenu">团建业务</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray block py-2" href="#cases" @click="toggleMenu">徒步路线</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray block py-2" href="#about" @click="toggleMenu">关于我们</a></li>
        <li><a class="font-label-bold text-label-bold text-slate-gray block py-2" href="#contact" @click="toggleMenu">联系我们</a></li>
        <li class="pt-2"><button class="w-full py-3 rounded bg-vibrant-orange text-cloud-white font-label-bold">立即咨询</button></li>
      </ul>
    </div>
  </nav>
</template>

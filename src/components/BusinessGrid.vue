<template>
  <section id="business" class="py-24 px-margin-mobile md:px-margin-desktop bg-background">
    <div class="max-w-max-width mx-auto">
      <div class="text-center mb-16">
        <h2 class="font-headline-lg text-headline-lg text-on-surface mb-4">核心业务</h2>
        <p class="font-body-md text-body-md text-slate-gray max-w-2xl mx-auto">覆盖全场景的户外体验，满足不同层级的探索需求。</p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 auto-rows-[400px]">
        <!-- Card 1: 创意团建 (Spans 2 columns on desktop) - Main Focus -->
        <div class="md:col-span-2 relative group rounded-xl overflow-hidden shadow-sm border border-surface-container-highest bg-deep-earth flex flex-col hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
          <div class="absolute inset-0 z-0">
            <img alt="定制化创意团建" class="w-full h-full object-cover opacity-60 mix-blend-luminosity group-hover:scale-105 transition-transform duration-700" data-alt="A large, engaged group of corporate employees participating in an interactive, outdoor team-building activity." src="https://lh3.googleusercontent.com/aida-public/AB6AXuB_oHRp8ae5k-Z9Q51koktkOeLFWBU9aTAgB4A9R2bYjfODTA7fXvZteUamxmH_TZiwkPFPAUMzTlV8Kqcsq10hJmkczuieI_HecYacrmcW-MM4cNEaipY4fg5h6xNBYecfiSdN0ZTVbr-i9JpM-0Os-z0IZrJEKPuE3RW6o9E2w5SMPAnDFor3dd-OiR4v90NWnn5GZLq7CDDnkd1JalG0WLb8gKxItXlmVmV_h9gHbPEUClI7w1Q8DNeaL3xlxPH6sQ3EiX1rDaz9"/>
            <div class="absolute inset-0 bg-gradient-to-t from-deep-earth via-deep-earth/80 to-transparent"></div>
          </div>
          <div class="relative z-10 p-8 flex flex-col h-full justify-end">
            <div class="mb-4">
              <span class="bg-vibrant-orange text-cloud-white text-xs font-label-bold px-3 py-1 rounded-full mb-4 inline-block shadow-sm">企业专属</span>
              <h3 class="font-headline-lg text-headline-lg text-cloud-white mb-2">定制化创意团建</h3>
              <p class="font-body-md text-body-md text-surface-container-low max-w-lg">
                摒弃枯燥乏味的传统拓展。结合定向越野、纳斯卡巨画、F1方程式、荒野求生等新颖元素，为企业打造独一无二的沉浸式团队建设方案，有效提升团队凝聚力。
              </p>
            </div>
            <div class="mt-4">
              <button class="h-10 px-6 rounded bg-cloud-white text-deep-earth font-label-bold hover:bg-surface-container-low transition-colors duration-200">
                获取方案
              </button>
            </div>
          </div>
        </div>

        <!-- Card 2: 京郊徒步 -->
        <div class="relative group rounded-xl overflow-hidden shadow-sm border border-surface-container-highest bg-surface-container-lowest flex flex-col hover:shadow-lg hover:shadow-vibrant-orange/10 transition-all duration-300 transform hover:-translate-y-1">
          <div class="h-1/2 w-full overflow-hidden">
            <img alt="京郊徒步" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" data-alt="A scenic view of a well-maintained hiking trail winding through lush green mountains near Beijing." src="https://lh3.googleusercontent.com/aida-public/AB6AXuADPTU9aiRrBpGtc6raaT8YOAaxuKq4VKzHGDgRxL__7mPs_x09GJJJKLVgaAG4ouUTiMrBt3bHFeFZypTgBSNfcPb2bGTtwfrF_0qPWynqUWi-gB1h3t-z6JEnN8rxWmnzWGjRg_pR_KXiY81rxlEGEerWqNSt09aJqGBjIsRnjj4rlTbibiCyIZDyaXbDy99H3Fwalgxrx8s9vEl1-VOmhmC-1atgJbT3hE9bOlWp12Z24GyK3N1RK99cCLLublva68r9-R_KnuuJ"/>
          </div>
          <div class="p-6 flex flex-col flex-grow justify-between bg-cloud-white">
            <div>
              <div class="flex items-center justify-between mb-3">
                <h3 class="font-headline-md text-headline-md text-on-surface">京郊轻户外</h3>
                <span class="bg-forest-green/10 text-forest-green text-xs font-label-bold px-3 py-1 rounded-full">高频热门</span>
              </div>
              <p class="font-body-md text-body-md text-slate-gray line-clamp-3">
                金海湖俯瞰山水、珍珠湖穿越小三峡、夜爬东灵山看日出... 逃离都市喧嚣，精选北京周边优质野山路线。
              </p>
            </div>
            <a class="text-vibrant-orange font-label-bold flex items-center gap-1 group-hover:gap-2 transition-all" href="#">
              了解路线 <span class="material-symbols-outlined" style="font-size: 18px;">arrow_forward</span>
            </a>
          </div>
        </div>

        <!-- Card 3: 休闲露营/旅行 -->
        <div class="relative group rounded-xl overflow-hidden shadow-sm border border-surface-container-highest bg-surface-container-lowest flex flex-col hover:shadow-lg hover:shadow-forest-green/10 transition-all duration-300 transform hover:-translate-y-1">
          <div class="h-1/2 w-full overflow-hidden relative">
            <img alt="休闲露营" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" data-alt="A premium, luxurious glamping setup at twilight." src="https://lh3.googleusercontent.com/aida-public/AB6AXuAqYPyE-K--jMJYJjvjOOZK_e7nEZEqvSOB7RKf7ekAI2CjCn50ZaeU6_0b9eDX-xzBlM-EWcTUs3525utkHn1YimySTBLZfcNwWl2wd8JqA0uparmjWbWBfEK5mjYyYGtwMZd2UfINhhh0LV8MetenMuo1bu8ZK5HG1Ft74jFlwEKWmpwm__fwnfSm4vKnZuSLEEsYBTNtN02ugO4zIhUpIkEhw39H3UBrrX_8xIBeQa1r5rSpM3enucvSLVbq2X3mEGGVpoNOPmsT"/>
          </div>
          <div class="p-6 flex flex-col flex-grow justify-between bg-cloud-white">
            <div>
              <div class="flex items-center justify-between mb-3">
                <h3 class="font-headline-md text-headline-md text-on-surface">精致露营&长线</h3>
                <span class="bg-surface-tint/10 text-surface-tint text-xs font-label-bold px-3 py-1 rounded-full">极致体验</span>
              </div>
              <p class="font-body-md text-body-md text-slate-gray line-clamp-3">
                高品质 Glamping 露营体验，拎包入住。节假日新疆大环线、川西秘境等极致自然探索，提供管家式后勤保障。
              </p>
            </div>
            <a class="text-forest-green font-label-bold flex items-center gap-1 group-hover:gap-2 transition-all" href="#">
              查看排期 <span class="material-symbols-outlined" style="font-size: 18px;">calendar_month</span>
            </a>
          </div>
        </div>

        <!-- Card 4: 徒步路线精选 (List style) -->
        <div class="md:col-span-2 relative bg-cloud-white rounded-xl shadow-sm border border-surface-container-highest p-8 flex flex-col justify-center">
           <h3 class="font-headline-md text-headline-md text-on-surface mb-6">人气徒步线路精选</h3>
           <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="flex items-center p-3 rounded-lg hover:bg-surface-container-low transition-colors cursor-pointer border border-transparent hover:border-surface-variant">
                <div class="w-10 h-10 rounded bg-vibrant-orange/10 flex items-center justify-center text-vibrant-orange mr-4">
                  <span class="material-symbols-outlined">landscape</span>
                </div>
                <div>
                  <h4 class="font-label-bold text-on-surface">金海湖·锯齿崖</h4>
                  <p class="text-xs text-slate-gray">俯瞰湖光山色，绝美风景</p>
                </div>
              </div>
              <div class="flex items-center p-3 rounded-lg hover:bg-surface-container-low transition-colors cursor-pointer border border-transparent hover:border-surface-variant">
                <div class="w-10 h-10 rounded bg-forest-green/10 flex items-center justify-center text-forest-green mr-4">
                  <span class="material-symbols-outlined">water</span>
                </div>
                <div>
                  <h4 class="font-label-bold text-on-surface">珍珠湖·京西小三峡</h4>
                  <p class="text-xs text-slate-gray">打卡语文课本封面级风景</p>
                </div>
              </div>
              <div class="flex items-center p-3 rounded-lg hover:bg-surface-container-low transition-colors cursor-pointer border border-transparent hover:border-surface-variant">
                <div class="w-10 h-10 rounded bg-primary/10 flex items-center justify-center text-primary mr-4">
                  <span class="material-symbols-outlined">filter_hdr</span>
                </div>
                <div>
                  <h4 class="font-label-bold text-on-surface">东灵山·北京之巅</h4>
                  <p class="text-xs text-slate-gray">踩冰雪草甸，看云海日出</p>
                </div>
              </div>
              <div class="flex items-center p-3 rounded-lg hover:bg-surface-container-low transition-colors cursor-pointer border border-transparent hover:border-surface-variant">
                <div class="w-10 h-10 rounded bg-tertiary/10 flex items-center justify-center text-tertiary mr-4">
                  <span class="material-symbols-outlined">forest</span>
                </div>
                <div>
                  <h4 class="font-label-bold text-on-surface">大北梁·高山杜鹃</h4>
                  <p class="text-xs text-slate-gray">漫山粉紫，原始森林探秘</p>
                </div>
              </div>
           </div>
        </div>

      </div>
    </div>
  </section>
</template>

<template>
  <section class="py-20 bg-surface-container-low border-y border-surface-container">
    <div class="px-margin-mobile md:px-margin-desktop w-full max-w-max-width mx-auto">
      <div class="text-center mb-16">
        <span class="inline-block px-4 py-1 rounded-full bg-surface-container-highest text-vibrant-orange font-label-bold text-label-bold mb-4">服务保障</span>
        <h2 class="font-headline-lg text-headline-lg-mobile md:text-headline-lg text-on-surface mb-4">全流程专业服务</h2>
        <p class="font-body-md text-body-md text-slate-gray max-w-2xl mx-auto">从需求沟通到落地执行，我们包办一切繁琐细节，让 HR 更省心。</p>
      </div>

      <div class="relative">
        <!-- Progress Line Desktop -->
        <div class="hidden md:block absolute top-1/2 left-0 w-full h-1 bg-surface-variant -translate-y-1/2 z-0"></div>
        <!-- Animated progress line (visual touch) -->
        <div class="hidden md:block absolute top-1/2 left-0 w-1/3 h-1 bg-gradient-to-r from-vibrant-orange to-forest-green -translate-y-1/2 z-0 opacity-80"></div>

        <div class="grid grid-cols-2 md:grid-cols-6 gap-6 md:gap-4 relative z-10">
          <!-- Step 1 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-vibrant-orange flex items-center justify-center mb-4 shadow-sm group-hover:scale-110 transition-transform duration-300">
              <span class="material-symbols-outlined text-vibrant-orange">assignment</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">1. 需求提交</h4>
            <p class="font-body-md text-sm text-slate-gray">确认人数/预算/偏好</p>
          </div>
          <!-- Step 2 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-surface-variant flex items-center justify-center mb-4 shadow-sm group-hover:border-vibrant-orange transition-colors duration-300 group-hover:scale-110">
              <span class="material-symbols-outlined text-on-surface-variant group-hover:text-vibrant-orange transition-colors">design_services</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">2. 方案设计</h4>
            <p class="font-body-md text-sm text-slate-gray">1V1定制专属企划</p>
          </div>
          <!-- Step 3 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-surface-variant flex items-center justify-center mb-4 shadow-sm group-hover:border-vibrant-orange transition-colors duration-300 group-hover:scale-110">
              <span class="material-symbols-outlined text-on-surface-variant group-hover:text-vibrant-orange transition-colors">history_edu</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">3. 合同签订</h4>
            <p class="font-body-md text-sm text-slate-gray">正规流程/保障权益</p>
          </div>
          <!-- Step 4 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-surface-variant flex items-center justify-center mb-4 shadow-sm group-hover:border-vibrant-orange transition-colors duration-300 group-hover:scale-110">
              <span class="material-symbols-outlined text-on-surface-variant group-hover:text-vibrant-orange transition-colors">fact_check</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">4. 细节确认</h4>
            <p class="font-body-md text-sm text-slate-gray">行程/餐饮/物料核对</p>
          </div>
          <!-- Step 5 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-surface-variant flex items-center justify-center mb-4 shadow-sm group-hover:border-vibrant-orange transition-colors duration-300 group-hover:scale-110">
              <span class="material-symbols-outlined text-on-surface-variant group-hover:text-vibrant-orange transition-colors">directions_run</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">5. 活动执行</h4>
            <p class="font-body-md text-sm text-slate-gray">专业领队/全程护航</p>
          </div>
          <!-- Step 6 -->
          <div class="flex flex-col items-center text-center group cursor-default">
            <div class="w-16 h-16 rounded-full bg-cloud-white border-2 border-surface-variant flex items-center justify-center mb-4 shadow-sm group-hover:border-vibrant-orange transition-colors duration-300 group-hover:scale-110">
              <span class="material-symbols-outlined text-on-surface-variant group-hover:text-vibrant-orange transition-colors">verified_user</span>
            </div>
            <h4 class="font-label-bold text-label-bold text-on-surface mb-1">6. 售后保障</h4>
            <p class="font-body-md text-sm text-slate-gray">照片交付/回访反馈</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

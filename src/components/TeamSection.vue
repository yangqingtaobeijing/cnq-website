<template>
  <section class="py-24 px-margin-mobile md:px-margin-desktop bg-surface relative overflow-hidden">
    <!-- Dynamic background element -->
    <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-primary-fixed/20 to-transparent -skew-x-12 origin-top-right"></div>
    <div class="max-w-max-width mx-auto relative z-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center mb-16">
        <div class="lg:col-span-5">
          <h2 class="font-headline-lg text-headline-lg text-on-surface mb-6">为什么选择<br/><span class="text-vibrant-orange">趁年轻</span>？</h2>
          <p class="font-body-lg text-body-lg text-slate-gray mb-8">
            我们不仅仅是行程的规划者，更是企业文化的催化剂。凭借高效的服务体系和丰富的行业经验，为您打造无忧的户外体验。
          </p>
          <div class="h-2 w-full bg-surface-container rounded-full overflow-hidden mb-4">
            <div class="h-full bg-gradient-to-r from-forest-green to-vibrant-orange w-3/4"></div>
          </div>
          <p class="text-sm text-slate-gray font-label-bold">客户满意度高达 98%</p>
        </div>
        
        <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
          <div class="bg-cloud-white p-6 rounded-xl border border-surface-variant shadow-sm hover:border-vibrant-orange/50 transition-colors">
            <div class="w-12 h-12 rounded-full bg-primary-fixed flex items-center justify-center mb-4 text-surface-tint">
              <span class="material-symbols-outlined" data-icon="timer">timer</span>
            </div>
            <h4 class="font-headline-md text-[20px] font-bold text-on-surface mb-2">极速响应</h4>
            <p class="font-body-md text-sm text-slate-gray">专属顾问全天候待命，第一时间为您提供专业解答与建议。</p>
          </div>
          <div class="bg-cloud-white p-6 rounded-xl border border-surface-variant shadow-sm hover:border-vibrant-orange/50 transition-colors">
            <div class="w-12 h-12 rounded-full bg-tertiary-fixed flex items-center justify-center mb-4 text-tertiary">
              <span class="material-symbols-outlined" data-icon="description">description</span>
            </div>
            <h4 class="font-headline-md text-[20px] font-bold text-on-surface mb-2">高效出方案</h4>
            <p class="font-body-md text-sm text-slate-gray">依托丰富资源库，快速定制符合您预算和目标的活动方案。</p>
          </div>
          <div class="bg-cloud-white p-6 rounded-xl border border-surface-variant shadow-sm hover:border-vibrant-orange/50 transition-colors">
            <div class="w-12 h-12 rounded-full bg-surface-container flex items-center justify-center mb-4 text-on-surface">
              <span class="material-symbols-outlined" data-icon="account_balance_wallet">account_balance_wallet</span>
            </div>
            <h4 class="font-headline-md text-[20px] font-bold text-on-surface mb-2">透明报价</h4>
            <p class="font-body-md text-sm text-slate-gray">各项费用明细清晰列出，绝无隐形消费，让每一分预算花在刀刃上。</p>
          </div>
          <div class="bg-cloud-white p-6 rounded-xl border border-surface-variant shadow-sm hover:border-vibrant-orange/50 transition-colors">
            <div class="w-12 h-12 rounded-full bg-error-container flex items-center justify-center mb-4 text-error">
              <span class="material-symbols-outlined" data-icon="verified">verified_user</span>
            </div>
            <h4 class="font-headline-md text-[20px] font-bold text-on-surface mb-2">专业领队</h4>
            <p class="font-body-md text-sm text-slate-gray">全员具备WFA野外急救认证，丰富的千人级活动执行经验，保障安全。</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

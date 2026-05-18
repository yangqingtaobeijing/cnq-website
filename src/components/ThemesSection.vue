<template>
  <section class="py-20 px-margin-mobile md:px-margin-desktop w-full max-w-max-width mx-auto topo-pattern relative">
    <div class="text-center mb-16">
      <span class="inline-block px-4 py-1 rounded-full bg-surface-container text-vibrant-orange font-label-bold text-label-bold mb-4">核心业务</span>
      <h2 class="font-headline-lg text-headline-lg-mobile md:text-headline-lg text-on-surface mb-4">四大团建主题</h2>
      <p class="font-body-md text-body-md text-slate-gray max-w-2xl mx-auto">针对不同团队属性与目标，提供沉浸式、互动性强的多元化体验。</p>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:grid-rows-2">
      <!-- Theme 1 (Large) -->
      <div class="md:col-span-2 md:row-span-1 bg-cloud-white rounded-xl shadow-sm border border-surface-container-highest overflow-hidden group relative flex flex-col md:flex-row h-full min-h-[300px]">
        <div class="w-full md:w-1/2 h-48 md:h-full relative overflow-hidden">
          <img alt="山野体验" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" src="https://lh3.googleusercontent.com/aida/ADBb0ujonyBClr5UDdCuYypN5-ubAlEwwiHY8-00b4ArZXPBPG7CrirQ0EaB7ccFALShhU9feE1MUmPe9yHU1gxXjI3AZGtGoAh89mVZSJTjVbzg84rbpLvtj_6p-XrbeWTubhok2VWTK3Z7GCRMoKCM8qk_CCfuCV5m7VVQgJY22m0DPjsfq_Z-o0HSRtiduUCRiXQbvhQ9xOI66iD5uxGi-erv394zgJpIZbzuphEFeMn6GGGn5kyacLzhsS0"/>
          <div class="absolute top-4 left-4">
            <span class="bg-forest-green text-cloud-white px-3 py-1 rounded-full font-label-bold text-xs shadow-sm">核心推荐</span>
          </div>
        </div>
        <div class="p-8 flex flex-col justify-center w-full md:w-1/2">
          <div class="flex items-center mb-4 text-vibrant-orange">
            <span class="material-symbols-outlined mr-2">hiking</span>
            <h3 class="font-headline-md text-headline-md">山野体验</h3>
          </div>
          <p class="font-body-md text-body-md text-slate-gray mb-6">徒步露营 / 寻宝解密</p>
          <p class="font-body-md text-body-md text-on-surface-variant mb-6 flex-grow">回归自然，挑战自我。在山野之间释放压力，通过互助协作完成徒步挑战，建立深厚的战友情谊。</p>
          <a class="font-label-bold text-label-bold text-vibrant-orange hover:text-surface-tint flex items-center transition-colors" href="#">
            了解详情 <span class="material-symbols-outlined ml-1 text-sm">arrow_forward</span>
          </a>
        </div>
      </div>
      <!-- Theme 2 -->
      <div class="md:col-span-1 md:row-span-1 bg-cloud-white rounded-xl shadow-sm border border-surface-container-highest overflow-hidden group relative flex flex-col h-full">
        <div class="w-full h-48 relative overflow-hidden">
          <img alt="休闲旅行" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" src="https://lh3.googleusercontent.com/aida/ADBb0ui9y0BOEu7PaEpaRX2w9N0juAPVjyzTuD9rYmzn_It-rxVirkfsAJ5jbzK6IMfcQHryAzS61wRDcJRv56uoMKyUf39Lxz5Zx31t1StAvcDUT9gcWurF_WQDvJeEVsRWS8cdrbNlxpY6XFScjSXafvNeyiPG4nGwNLWxyk2xP2jsolysLdKyqR_pxKaQTDCKe1H7obYGTOMmDA93I7nmHjrhk6nPD62o9BgzjJGp3omS9qMsPwtMXDWeuvZA"/>
        </div>
        <div class="p-6 flex flex-col flex-grow">
          <div class="flex items-center mb-3 text-secondary">
            <span class="material-symbols-outlined mr-2">nature_people</span>
            <h3 class="font-headline-md text-headline-md text-xl">休闲旅行</h3>
          </div>
          <p class="font-body-md text-body-md text-slate-gray mb-4">赏花看水 / 轻松社交</p>
          <p class="font-body-md text-body-md text-on-surface-variant mb-4 flex-grow">慢节奏的周边游，适合放松身心，增进跨部门交流。</p>
        </div>
      </div>
      <!-- Theme 3 -->
      <div class="md:col-span-1 md:row-span-1 bg-cloud-white rounded-xl shadow-sm border border-surface-container-highest overflow-hidden group relative flex flex-col h-full">
        <div class="w-full h-48 relative overflow-hidden">
          <img alt="创意团建" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" src="https://lh3.googleusercontent.com/aida/ADBb0uirE13PQ-j8PXjr6E4sGF40dnZIfuffWnQZ1t8DumbrzIfKuFYH7wlkSRcbKpEQ6vczEDGjrLNHMeIDFuN958PH55JwIYdz2Lyv7gxwKeitryfZvE6yZfCIOCLWAYdPB6BvJv3p1xsLfoTrJx3w4K7RQdU287Ib8HYRo2eRCiWBoiqS1JEi9V-B9cYXuPlZvhSv9asikIuWLNFOpvIZmr-RhWC1IOduG8RvwzcbnKQHK9JXsd2gy8GBvw5N"/>
        </div>
        <div class="p-6 flex flex-col flex-grow">
          <div>
            <div class="flex items-center mb-3 text-primary">
              <span class="material-symbols-outlined mr-2">palette</span>
              <h3 class="font-headline-md text-headline-md text-xl">创意团建</h3>
            </div>
            <p class="font-body-md text-body-md text-slate-gray mb-4">纳斯卡巨画 / F1方程式</p>
            <p class="font-body-md text-body-md text-on-surface-variant mb-4 flex-grow">脑洞大开的共创体验，需要高度分工与协作，直观展现团队向心力。</p>
          </div>
          <div class="mt-auto pt-4 border-t border-surface-container-highest">
            <a class="font-label-bold text-label-bold text-primary hover:text-vibrant-orange transition-colors flex items-center" href="#">查看案例 <span class="material-symbols-outlined ml-1 text-sm">arrow_forward</span></a>
          </div>
        </div>
      </div>
      <!-- Theme 4 -->
      <div class="md:col-span-2 md:row-span-1 bg-cloud-white rounded-xl shadow-sm border border-surface-container-highest overflow-hidden group relative flex flex-col md:flex-row-reverse h-full min-h-[250px]">
        <div class="w-full md:w-5/12 h-48 md:h-full relative overflow-hidden">
          <img alt="基地拓展" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" src="https://lh3.googleusercontent.com/aida/ADBb0uiQOHvEJ5_5_4f6GLctelHM7lx46n0Ci-tWibM5XkYbx3qlbFNxXQ-2ISgwjhAgh415YzUmj7wmk3i_0Fle8n_ax3Qb-ifLOdADGLyQI3pSxhTWJPkoNYFhYE82hrEGYdQzd8qE-9uliTOov5q7GFIR1dJQ8CtbEaDmZCaXKMKP6TTFy2R7C73yuRSXIXJRRwotX6AZZdOJ33ppzlfiWxo8Ur6TUC0wqOQ0dq1KWwsisSCBHyFGa1ttLKJv"/>
        </div>
        <div class="p-8 flex flex-col justify-center w-full md:w-7/12">
          <div class="flex items-center mb-4 text-tertiary">
            <span class="material-symbols-outlined mr-2">sports_kabaddi</span>
            <h3 class="font-headline-md text-headline-md">基地拓展</h3>
          </div>
          <p class="font-body-md text-body-md text-slate-gray mb-4">真人CS / 飞盘运动 / 极速旱雪</p>
          <p class="font-body-md text-body-md text-on-surface-variant mb-6 flex-grow">专业基地的竞技挑战，培养团队竞争意识与执行力，点燃激情。</p>
        </div>
      </div>
    </div>
  </section>
</template>

<template>
  <div>
    <!-- Contact Form -->
    <section id="contact" class="py-24 px-margin-mobile md:px-margin-desktop bg-surface-container-low border-t border-surface-container">
      <div class="max-w-max-width mx-auto">
        <div class="grid grid-cols-1 lg:grid-cols-10 gap-16 items-start">
          <div class="lg:col-span-6 bg-cloud-white p-8 md:p-12 rounded-xl shadow-sm border border-surface-container-highest">
            <h2 class="font-headline-lg text-headline-lg text-on-surface mb-8">立即获取团建方案</h2>
            <form class="grid grid-cols-1 sm:grid-cols-2 gap-6" @submit.prevent>
              <div class="flex flex-col gap-2">
                <label class="text-sm font-label-bold text-slate-gray">企业/团队名称</label>
                <input class="rounded border-surface-variant focus:border-vibrant-orange focus:ring-vibrant-orange px-4 py-2 bg-surface-bright" placeholder="您的公司或团队名" type="text"/>
              </div>
              <div class="flex flex-col gap-2">
                <label class="text-sm font-label-bold text-slate-gray">联系电话 <span class="text-error">*</span></label>
                <input class="rounded border-surface-variant focus:border-vibrant-orange focus:ring-vibrant-orange px-4 py-2 bg-surface-bright" placeholder="我们将尽快联系您" required type="tel"/>
              </div>
              <div class="flex flex-col gap-2 sm:col-span-2">
                <label class="text-sm font-label-bold text-slate-gray">意向业务</label>
                <select class="rounded border-surface-variant focus:border-vibrant-orange focus:ring-vibrant-orange px-4 py-2 bg-surface-bright">
                  <option>企业定制团建</option>
                  <option>京郊周末徒步</option>
                  <option>精致露营 (Glamping)</option>
                  <option>长线户外旅行</option>
                </select>
              </div>
              <div class="flex flex-col gap-2 sm:col-span-2">
                <label class="text-sm font-label-bold text-slate-gray">需求描述 (可选)</label>
                <textarea class="rounded border-surface-variant focus:border-vibrant-orange focus:ring-vibrant-orange px-4 py-2 bg-surface-bright" placeholder="例如：预算、人数、期望的活动形式..." rows="4"></textarea>
              </div>
              <div class="sm:col-span-2 mt-2">
                <button class="w-full h-12 bg-vibrant-orange text-cloud-white font-label-bold rounded hover:bg-surface-tint transition-all shadow-lg shadow-vibrant-orange/20 hover:-translate-y-0.5" type="submit">
                  提交预约
                </button>
              </div>
            </form>
          </div>

          <div class="lg:col-span-4">
            <h3 class="font-headline-md text-headline-md text-on-surface mb-6">联系我们</h3>
            <div class="space-y-8">
              <div class="flex gap-4 items-start">
                <div class="w-10 h-10 rounded-full bg-vibrant-orange/10 flex items-center justify-center shrink-0">
                  <span class="material-symbols-outlined text-vibrant-orange">location_on</span>
                </div>
                <div>
                  <p class="font-label-bold text-on-surface text-lg">办公地址</p>
                  <p class="text-slate-gray mt-1">北京市朝阳区建国路88号</p>
                </div>
              </div>
              <div class="flex gap-4 items-start">
                <div class="w-10 h-10 rounded-full bg-vibrant-orange/10 flex items-center justify-center shrink-0">
                  <span class="material-symbols-outlined text-vibrant-orange">call</span>
                </div>
                <div>
                  <p class="font-label-bold text-on-surface text-lg">咨询热线</p>
                  <p class="text-slate-gray mt-1 font-headline-md text-xl">400-888-8888</p>
                </div>
              </div>
              <div class="mt-8 pt-8 border-t border-surface-container">
                <p class="font-label-bold text-on-surface mb-4 text-lg">关注微信公众号，获取最新路线</p>
                <div class="w-40 h-40 bg-cloud-white border border-surface-variant p-2 rounded-xl flex items-center justify-center text-xs text-slate-gray text-center shadow-sm">
                  [公众号二维码]
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-deep-earth w-full mt-auto">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12 px-margin-mobile md:px-margin-desktop py-20 w-full max-w-max-width mx-auto">
        <!-- Brand -->
        <div class="flex flex-col gap-4 col-span-1 md:col-span-2">
          <span class="text-headline-md font-headline-md text-cloud-white">北京趁年轻户外运动</span>
          <p class="text-cloud-white/80 font-body-md text-sm max-w-sm mt-2">
            趁年轻，去野外。我们致力于提供最专业的户外探索与企业定制团建服务，让团队在自然中凝聚力量。
          </p>
        </div>
        
        <!-- Links -->
        <div class="flex flex-col gap-4">
          <h4 class="font-label-bold text-label-bold text-cloud-white tracking-widest uppercase mb-2">业务范围</h4>
          <ul class="flex flex-col gap-3">
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">企业定制团建</a></li>
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">京郊周末徒步</a></li>
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">精致露营体验</a></li>
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">国内长线旅行</a></li>
          </ul>
        </div>
        
        <!-- Social -->
        <div class="flex flex-col gap-4">
          <h4 class="font-label-bold text-label-bold text-cloud-white tracking-widest uppercase mb-2">更多信息</h4>
          <ul class="flex flex-col gap-3">
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">关于我们</a></li>
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">成为领队</a></li>
            <li><a class="font-body-md text-sm text-cloud-white/80 hover:text-vibrant-orange transition-colors duration-200" href="#">加入我们</a></li>
          </ul>
        </div>
      </div>
      
      <!-- Copyright -->
      <div class="border-t border-cloud-white/10 px-margin-mobile md:px-margin-desktop py-6">
        <div class="max-w-max-width mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="font-body-md text-sm text-cloud-white/60">© 2024 北京趁年轻户外运动有限公司 版权所有</p>
          <div class="flex gap-6">
            <a class="font-body-md text-sm text-cloud-white/60 hover:text-cloud-white transition-colors" href="#">京ICP备xxxxxxxx号</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<template>
  <section id="servicios" class="services-section">
    <div class="wrap">
      <div class="heading"><span class="eyebrow">Servicios</span><h2>Soluciones digitales para cada etapa de tu negocio</h2><p>Desde tu sitio web hasta la automatización de procesos y tu presencia en redes.</p></div>
      <div class="grid"><RouterLink v-for="category in categories" :key="category.slug" class="card" :to="`/servicios/${category.slug}`"><v-icon :icon="category.icon" size="32" class="icon"/><h3>{{ category.title }}</h3><p>{{ category.summary }}</p><span>Explorar servicios →</span></RouterLink></div>
    </div>
  </section>
</template>
<script setup>
import { categories } from '../../data/categories'
</script>
<style scoped>
.services-section{padding:96px 0;background:radial-gradient(circle at 15% 15%,#f0ebff,transparent 35%),radial-gradient(circle at 90% 10%,#e9f7ff,transparent 35%),#f8faff;color:#10182f}.wrap{width:min(1180px,calc(100% - 42px));margin:auto}.heading{text-align:center;max-width:760px;margin:auto}.eyebrow{display:inline-block;border:1px solid #c7e9ff;border-radius:30px;padding:8px 14px;color:#137ec8;background:#edf8ff;font-size:13px;font-weight:800}.heading h2{font-size:clamp(30px,3.5vw,44px);line-height:1.16;letter-spacing:-.03em;margin:20px 0}.heading p,.card p{color:#566178;line-height:1.7}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:48px}.card{display:flex;flex-direction:column;gap:14px;background:white;border:1px solid #e2e9f2;border-radius:20px;padding:30px;color:inherit;text-decoration:none;box-shadow:0 18px 46px #0d153010;transition:transform .2s,box-shadow .2s}.card:hover,.card:focus-visible{transform:translateY(-5px);box-shadow:0 24px 50px #0d153020}.icon{color:#7c4dff}.card h3{font-size:22px}.card p{margin:0}.card span{margin-top:auto;padding-top:18px;color:#137ec8;font-weight:800;font-size:14px}@media(max-width:720px){.grid{grid-template-columns:1fr}.services-section{padding:72px 0}.heading{text-align:left}}
</style>

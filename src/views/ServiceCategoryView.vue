<template>
  <AppHeader />
  <main class="category-page" v-if="category">
    <div class="wrap"><RouterLink class="back" to="/#servicios">← Todos los servicios</RouterLink>
      <div class="intro"><span class="eyebrow">SERVICIOS / {{ category.title.toUpperCase() }}</span><h1>{{ category.title }}</h1><p>{{ category.summary }}</p></div>
      <div class="cards"><article v-for="service in category.services" :id="service.id" :key="service.id" class="card"><span class="price">{{ service.price }}</span><h2>{{ service.title }}</h2><p>{{ service.description }}</p><ul><li v-for="detail in service.details" :key="detail">{{ detail }}</li></ul><p v-if="service.note" class="note">{{ service.note }}</p><button class="action" type="button" @click="contactOpen = true">Solicitar información →</button></article></div>
      <p class="disclaimer">El alcance y la cotización se definen según las necesidades de cada proyecto.</p>
    </div>
  </main>
  <main v-else class="category-page"><div class="wrap"><h1>Servicio no encontrado</h1><RouterLink to="/#servicios">Ver todos los servicios</RouterLink></div></main>
  <AppFooter /><ContactModal :open="contactOpen" @close="contactOpen = false" />
</template>
<script setup>
import { computed, ref } from 'vue'
import { useRoute } from 'vue-router'
import { categories } from '../data/categories'
import AppHeader from '../components/layout/AppHeader.vue'
import AppFooter from '../components/layout/AppFooter.vue'
import ContactModal from '../components/layout/ContactModal.vue'
const route = useRoute()
const category = computed(() => categories.find(item => item.slug === route.params.category))
const contactOpen = ref(false)
</script>
<style scoped>
.category-page{min-height:75vh;padding:140px 0 90px;background:radial-gradient(circle at 10% 5%,#eee9ff,transparent 32%),radial-gradient(circle at 90% 10%,#e6f7ff,transparent 30%),#f8faff;color:#10182f}.wrap{width:min(1180px,calc(100% - 42px));margin:auto}.back{color:#137ec8;text-decoration:none;font-weight:700;font-size:14px}.intro{max-width:700px;margin:44px 0}.eyebrow{color:#137ec8;font-size:12px;font-weight:800;letter-spacing:.06em}.intro h1{font-size:clamp(38px,5vw,60px);line-height:1.1;letter-spacing:-.04em;margin:14px 0}.intro p,.card p,.card li{color:#566178;line-height:1.7}.intro p{font-size:18px}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:22px}.card{scroll-margin-top:110px;display:flex;flex-direction:column;background:white;border:1px solid #e3e9f2;border-radius:20px;padding:28px;box-shadow:0 18px 45px #0d15300d}.price{color:#137ec8;font-size:13px;font-weight:800}.card h2{font-size:22px;line-height:1.2;margin:14px 0}.card ul{padding-left:20px;margin:20px 0}.card li{margin:7px 0}.note{font-size:13px}.action{align-self:flex-start;margin-top:auto;padding:12px 17px;border:0;border-radius:10px;background:#172449;color:white;font:inherit;font-size:14px;font-weight:800;cursor:pointer}.action:hover{background:#6540d9}.disclaimer{margin-top:30px;color:#566178;font-size:14px}@media(max-width:700px){.category-page{padding-top:110px}.intro{margin:32px 0}.cards{grid-template-columns:1fr}}
</style>

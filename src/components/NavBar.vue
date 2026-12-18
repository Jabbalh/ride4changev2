<template>
  <nav class="navbar" :class="{ scrolled: isScrolled, 'menu-open': menuOpen }" aria-label="Navigation principale" @keydown.esc="closeMenu(true)">
    <div class="nav-inner">
      <router-link to="/" class="nav-logo" @click="menuOpen = false">
        <span class="logo-icon" aria-hidden="true">⚙</span>
        <span class="logo-text"><strong>Ride 4 Change</strong></span>
      </router-link>
      <button ref="burger" type="button" class="burger" :aria-label="menuOpen ? 'Fermer le menu' : 'Ouvrir le menu'" :aria-expanded="menuOpen" aria-controls="nav-menu" @click="menuOpen = !menuOpen">
        <span></span><span></span><span></span>
      </button>
      <ul id="nav-menu" class="nav-links" :class="{ open: menuOpen, hidden: !menuOpen }">
        <li v-for="link in NAV_LINKS" :key="link.to">
          <router-link :to="link.to" @click="menuOpen = false">{{ link.label }}</router-link>
        </li>
        <li>
          <router-link :to="{ path: '/contact', query: { objet: 'adhesion' } }" class="btn btn-primary nav-cta" @click="menuOpen = false">Nous rejoindre</router-link>
        </li>
      </ul>
    </div>
  </nav>
  <ProgressScroll />
</template>

<script setup lang="ts">
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import ProgressScroll from "@/components/ProgressScroll.vue";
import { NAV_LINKS } from "@/lib/navLinks";
const isScrolled = ref(false)
const menuOpen = ref(false)
const burger = ref<HTMLButtonElement>()

// Échap ferme le menu et rend le focus au bouton ; tout changement de page le ferme aussi (y compris « Retour »)
function closeMenu(restoreFocus = false) {
  if (!menuOpen.value) return
  menuOpen.value = false
  if (restoreFocus) burger.value?.focus()
}
const route = useRoute()
watch(() => route.fullPath, () => closeMenu())
const handleScroll = () => { isScrolled.value = window.scrollY > 50 }
onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.navbar {
  padding:.85rem 1.5rem;
  position: fixed; top: 0; left: 0; right: 0;
  z-index: 1000;
  transition: all 0.4s ease;
}
nav{
  padding:.75rem 1.75rem;
  background:rgba(20,20,20,0.85);
  backdrop-filter:blur(14px);
  border:1px solid rgba(255,255,255,0.07);

  border-radius: 0 0 50px 50px;
  box-shadow:0 4px 30px rgba(0,0,0,0.4);
}

.navbar.scrolled {
  background: rgba(13,13,13,0.97);
  padding: 0.7rem 0;
  border-bottom: 1px solid rgba(230,57,70,0.3);
  border-left: 1px solid rgba(230,57,70,0.3);
  border-right: 1px solid rgba(230,57,70,0.3);
  backdrop-filter: blur(10px);
}
.nav-inner {
  max-width: 1400px; margin: 0 auto; padding: 0 2rem; gap: 2rem;
  display: flex; align-items: center; justify-content: space-between;
}
.nav-logo { display: flex; align-items: center; gap: 0.75rem; }
.logo-icon { font-size: 1.8rem; color: var(--red); animation: spin 12s linear infinite; }
@keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
.logo-text { font-family: 'Barlow Condensed',sans-serif; font-size: 1.1rem; letter-spacing: 0.15em; text-transform: uppercase; white-space: nowrap; }
.logo-text strong { color: var(--red); }
.nav-links { list-style: none; display: flex; align-items: center; gap: 1.25rem; }
.nav-links a {
  font-family: 'Barlow Condensed',sans-serif; font-size: 0.85rem;
  letter-spacing: 0.1em; text-transform: uppercase; color: var(--grey-light);
  white-space: nowrap;
  transition: color 0.3s; position: relative;
}
.nav-links a::after {
  content: ''; position: absolute; bottom: -4px; left: 0;
  width: 0; height: 2px; background: var(--red); transition: width 0.3s ease;
}
.nav-links a:hover, .nav-links a.router-link-exact-active { color: var(--white); }
.nav-links a:hover::after, .nav-links a.router-link-exact-active::after { width: 100%; }
.nav-cta { padding: 0.55rem 1.25rem !important; font-size: 0.8rem !important; color: var(--white) !important; }
.nav-cta::after { display: none !important; }
.burger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: pointer; padding: 10px; margin: -6px; position: relative; z-index: 2; }
.burger span { display: block; width: 24px; height: 2px; background: var(--white); transition: all 0.3s ease; }
/* 8 liens + bouton (environ 1135 px nécessaires) : bascule en menu burger avant que la barre ne déborde */
@media (max-width: 1250px) {
  .burger { display: flex; }
  .nav-links {
    position: fixed; top: 0; right: 0; width: 280px; height: 100vh;
    background: var(--dark); flex-direction: column; align-items: flex-start;
    padding: 5rem 2rem 2rem; gap: 0.5rem;
    transform: translateX(100%); transition: transform 0.4s ease;
    border-left: 2px solid var(--red);
  }
  .nav-links.open { transform: translateX(0); }
  /* Menu fermé : hors de l'écran et inaccessible au clavier (visibility), sans casser la transition */
  .nav-links.hidden { visibility: hidden; transition: transform 0.4s ease, visibility 0s linear 0.4s; }
  .nav-links a { font-size: 1.1rem; padding: 0.5rem 0; }
  .menu-open .burger span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
  .menu-open .burger span:nth-child(2) { opacity: 0; }
  .menu-open .burger span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
}
</style>

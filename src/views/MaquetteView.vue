<template>
  <!-- Maquette : proposition de mise en page « une seule page », sur fond photo fixe et flouté.
       Contenu repris des autres pages ; seul le calendrier vient de Supabase (useEvents). -->
  <div class="maquette">
    <div class="mq-backdrop" aria-hidden="true" :style="{ backgroundImage: `url(${baseUrl}lemans-grand.webp)` }"></div>

    <!-- HERO -->
    <section class="mq-box mq-hero" aria-labelledby="mq-title">
      <img :src="baseUrl + 'accuei.webp'" alt="" class="mq-hero-img" width="1920" height="1280" decoding="async" fetchpriority="high">
      <div class="mq-hero-content">
        <h1 id="mq-title">
          <!-- alt vide : le titre se lit « Ride 4 Change », le logo est décoratif -->
          <img :src="baseUrl + 'logo.svg'" alt="" class="mq-logo" width="240" height="222">
          Ride 4 Change
        </h1>
        <p class="mq-hero-sub">Le handicap ne doit pas être une limite à la passion</p>
        <div class="mq-hero-actions">
          <router-link to="/initiation-roulage" class="mq-btn">inscription initiation <span aria-hidden="true">→</span></router-link>
          <router-link to="/boutique" class="mq-btn">Boutique <span aria-hidden="true">→</span></router-link>
          <router-link :to="{ path: '/contact', query: { objet: 'evenement' } }" class="mq-btn">Devenir partenaire <span aria-hidden="true">→</span></router-link>
        </div>
      </div>
    </section>

    <!-- CHIFFRES -->
    <section class="mq-box mq-stats" aria-label="Ride 4 Change en chiffres">
      <div v-for="s in stats" :key="s.value" class="mq-stat">
        <span class="mq-stat-value">{{ s.value }}</span>
        <span class="mq-stat-label">{{ s.label }}</span>
      </div>
    </section>

    <div class="mq-inner">
      <!-- QUI SOMMES-NOUS -->
      <section class="mq-about" aria-labelledby="mq-about-title">
        <img :src="baseUrl + 'Bassin.webp'" alt="Les membres de l'association réunis autour de la moto n° 99" class="mq-photo mq-about-img1" width="1200" height="675" loading="lazy" decoding="async">
        <div class="mq-about-text">
          <h2 id="mq-about-title">Qui sommes-nous ?</h2>
          <p>Ride 4 Change est une association de passionnés de moto et de compétition, née en 2025 d'un défi personnel :
            prouver que la vitesse à moto reste possible malgré le handicap.</p>
          <p>Aujourd'hui, nous défendons une moto de vitesse accessible à tous, personnes en situation de handicap comme valides,
            sur les plus beaux circuits d'Europe.</p>
        </div>
        <div class="mq-about-goal">
          <h2>Notre ambition</h2>
          <p>Montrer que la passion n'a pas de barrières : courses, initiations, roulages et actions solidaires,
            dans le respect de la sécurité et de l'exigence du pilotage.</p>
          <div class="mq-follow">
            <span class="mq-follow-title">Suivez l'équipe</span>
            <FacebookSocialLink :display-image="false" />
            <InstagramSocialLink :display-image="false" />
            <TiktokSocialLink :display-image="false" />
          </div>
        </div>
        <img :src="baseUrl + 'lemans.webp'" alt="La moto de l'équipe sur le circuit du Mans" class="mq-photo mq-about-img2" width="900" height="600" loading="lazy" decoding="async">
      </section>

      <!-- CALENDRIER (Supabase) -->
      <section class="mq-section" aria-labelledby="mq-cal-title">
        <h2 id="mq-cal-title">Notre calendrier</h2>
        <p class="mq-lead">Courses, roulages et rendez-vous de l'association, à venir et passés.</p>
        <p v-if="loading" class="mq-state">Chargement…</p>
        <p v-else-if="error" class="mq-state">{{ error }}</p>
        <p v-else-if="!rows.length" class="mq-state">Aucun événement publié pour le moment.</p>
        <ul v-else class="mq-results">
          <li v-for="e in rows" :key="e.id" class="mq-result" :class="{ upcoming: !e.past }">
            <div class="mq-result-name">
              <router-link v-if="e.has_details" :to="`/evenements/${e.id}`">{{ e.title }}</router-link>
              <span v-else>{{ e.title }}</span>
              <span class="mq-result-year">{{ e.year }}<template v-if="e.location"> · {{ e.location }}</template></span>
            </div>
            <span class="mq-result-date">{{ e.day }} {{ e.month }}</span>
            <span class="mq-result-status">{{ e.past ? 'Terminé' : 'À venir' }}</span>
          </li>
        </ul>
      </section>

      <!-- PARTENAIRES -->
      <section class="mq-section" aria-labelledby="mq-partner-title">
        <h2 id="mq-partner-title">Devenez partenaire</h2>
        <p class="mq-lead">Associez votre image à un projet sportif et solidaire. Nous recherchons des partenaires financiers et matériels.</p>
        <div class="mq-cards">
          <article v-for="c in partnerCards" :key="c.title" class="mq-card">
            <h3>{{ c.title }}</h3>
            <p class="mq-card-sub">{{ c.sub }}</p>
            <p>{{ c.desc }}</p>
          </article>
        </div>
        <p class="mq-strong">Pour recevoir notre dossier et parler des formules possibles, contactez-nous.</p>
        <router-link :to="{ path: '/contact', query: { objet: 'evenement' } }" class="mq-btn">Demander le dossier partenaire</router-link>
      </section>
    </div>

    <!-- BANDEAU D'ACTIONS -->
    <section class="mq-box mq-band" aria-label="Accès rapides">
      <router-link to="/initiation-roulage" class="mq-btn mq-btn-outline">Initiation &amp; roulages <span aria-hidden="true">→</span></router-link>
      <router-link to="/boutique" class="mq-btn mq-btn-outline">Commander nos vêtements <span aria-hidden="true">→</span></router-link>
      <router-link :to="{ path: '/contact', query: { objet: 'adhesion' } }" class="mq-btn mq-btn-outline">Nous rejoindre <span aria-hidden="true">→</span></router-link>
    </section>

    <div class="mq-inner">
      <!-- CONTACT -->
      <section class="mq-contact" aria-labelledby="mq-contact-title">
        <div>
          <h2 id="mq-contact-title">Contact</h2>
          <p class="mq-lead">Une question, un partenariat, une envie de rejoindre l'équipe ? Écrivez-nous.</p>
          <router-link to="/contact" class="mq-contact-line">Formulaire de contact <span aria-hidden="true">→</span></router-link>
          <router-link to="/evenements" class="mq-contact-line">Tous nos événements <span aria-hidden="true">→</span></router-link>
          <div class="mq-follow">
            <span class="mq-follow-title">Suivez l'équipe</span>
            <FacebookSocialLink :display-image="false" />
            <InstagramSocialLink :display-image="false" />
            <TiktokSocialLink :display-image="false" />
          </div>
        </div>
        <figure>
          <img :src="baseUrl + 'solidarite.webp'" alt="Bénévoles et pilotes de Ride 4 Change réunis" class="mq-photo" width="900" height="600" loading="lazy" decoding="async">
          <figcaption>Toute l'équipe de Ride 4 Change, bénévoles et pilotes.</figcaption>
        </figure>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useEvents } from '@/composables/useEvents'
import FacebookSocialLink from '@/components/FacebookSocialLink.vue'
import InstagramSocialLink from '@/components/InstagramSocialLink.vue'
import TiktokSocialLink from '@/components/TiktokSocialLink.vue'

const baseUrl = import.meta.env.BASE_URL

const stats = [
  { value: '2025', label: "création de l'association, en Bretagne" },
  { value: '10+', label: 'membres actifs, pilotes et bénévoles' },
  { value: '#99', label: "le numéro de la moto de l'équipe" },
]

const partnerCards = [
  { title: 'Visibilité', sub: 'Sur la moto et au-delà', desc: 'Votre marque sur la moto, les équipements, le stand et nos réseaux sociaux.' },
  { title: 'Engagement', sub: 'Une cause qui a du sens', desc: "Soutenez l'accès à la moto de vitesse pour les personnes en situation de handicap." },
]

// Calendrier : événements à venir d'abord, puis les derniers passés
const { upcoming, past, loading, error } = useEvents()
const rows = computed(() => [...upcoming.value, ...past.value])
</script>

<style scoped>
.maquette {
  position: relative;
  padding: 0 1rem;
  --mq-title: 'Barlow Condensed', sans-serif;
}

/* Photo de fond fixe, floutée et assombrie, derrière tout le contenu */
.mq-backdrop {
  position: fixed; inset: -20px; z-index: -1;
  background-size: cover; background-position: center;
  filter: blur(8px) brightness(0.35);
}

h1, h2, h3, .mq-follow-title, .mq-stat-value, .mq-result-date, .mq-result-name > :first-child {
  font-family: var(--mq-title); font-weight: 700; font-style: italic;
  line-height: 1.05;
}
h2 { font-size: clamp(2rem, 4vw, 3rem); margin-bottom: 0.75rem; }

/* Blocs pleine largeur de la boîte (hero, chiffres, bandeau) */
.mq-box { max-width: 1120px; margin: 0 auto; }
/* Contenu en retrait, comme sur la référence */
.mq-inner { max-width: 1020px; margin: 0 auto; padding: 4rem 0; }

/* HERO */
.mq-box.mq-hero {
  /* Pleine largeur : annule le max-width de .mq-box et la marge latérale de .maquette ;
     l'image remonte sous la barre de menu (fixe et semi-transparente) */
  max-width: none; margin: 0 -1rem;
  position: relative; overflow: hidden; min-height: min(80vh, 760px);
  padding-top: var(--nav-height);
  display: flex; align-items: flex-end;
}
.mq-hero-img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.mq-hero::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(to bottom, transparent 40%, rgba(13, 13, 13, 0.85));
}
.mq-hero-content { position: relative; z-index: 1; width: 100%; padding: 2rem; text-align: center; }
.mq-hero h1 {
  display: flex; align-items: center; justify-content: center; gap: 0.3em;
  font-size: clamp(2.5rem, 6vw, 4.5rem); text-shadow: 0 2px 12px rgba(0, 0, 0, 0.6);
}
.mq-logo { width: 1.4em; height: auto; filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.6)); }
.mq-hero-sub {
  font-family: var(--font-condensed); text-transform: uppercase; letter-spacing: 0.2em;
  margin: 0.25rem 0 1.5rem; color: var(--white);
}
.mq-hero-actions { display: flex; gap: 1.5rem; justify-content: center; flex-wrap: wrap; }

/* Boutons */
.mq-btn {
  display: inline-block; padding: 0.6rem 1.5rem;
  background: var(--red); color: var(--white); border: 3px solid var(--red);
  font-family: var(--mq-title); font-weight: 700; font-style: italic; font-size: 1.05rem;
  transition: background var(--transition), transform var(--transition);
}
.mq-btn:hover { background: var(--red-dark); border-color: var(--red-dark); transform: translateY(-2px); }
.mq-btn-outline { background: transparent; }
.mq-btn-outline:hover { background: var(--red); border-color: var(--red); }

/* CHIFFRES */
.mq-box.mq-stats {
  /* Fond pleine largeur, comme l'image du dessus ; les chiffres restent dans la colonne de 1120 px */
  max-width: none; margin: 0 -1rem;
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem;
  background: rgba(20, 20, 24, 0.95);
  padding: 1.25rem max(3rem, calc((100% - 1120px) / 2 + 3rem));
}
.mq-stat { display: flex; align-items: center; gap: 0.75rem; }
.mq-stat-value { font-size: 2.6rem; }
.mq-stat-label { font-weight: 600; font-size: 0.85rem; line-height: 1.3; max-width: 14rem; }

/* QUI SOMMES-NOUS : photos décalées */
.mq-about { display: grid; grid-template-columns: 1fr 1fr; gap: 2.5rem 3rem; align-items: start; }
.mq-about p, .mq-lead { color: #dcdce2; font-size: 1.05rem; line-height: 1.7; }
.mq-about-text p + p { margin-top: 0.75rem; }
.mq-about-goal { align-self: center; }
.mq-about-img2 { margin-top: 1rem; }
.mq-photo { width: 100%; border-radius: 12px; object-fit: cover; box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5); }

/* Réseaux sociaux : liens des composants partagés, habillés en boutons */
.mq-follow { display: flex; flex-wrap: wrap; align-items: center; gap: 0.6rem; margin-top: 1.5rem; }
.mq-follow-title { font-size: 1.4rem; margin-right: 0.5rem; }
.mq-follow :deep(a) {
  padding: 0.5rem 1.1rem; background: var(--red);
  font-weight: 700; font-size: 0.95rem; transition: background var(--transition);
}
.mq-follow :deep(a:hover) { background: var(--red-dark); }

/* SECTIONS */
.mq-section { margin-top: 5rem; }
.mq-lead { margin-bottom: 1.5rem; }
.mq-state { color: var(--grey-light); }

/* CALENDRIER, présenté comme un tableau de résultats */
.mq-results { list-style: none; display: grid; gap: 6px; }
.mq-result {
  display: grid; grid-template-columns: 1fr 9rem 9rem; align-items: center; gap: 1rem;
  padding: 0.9rem 1rem; background: rgba(36, 36, 40, 0.95);
  border-left: 4px solid transparent;
}
.mq-result.upcoming { border-left-color: var(--red); }
.mq-result-name { display: flex; flex-direction: column; }
.mq-result-name > :first-child { font-size: 1.5rem; }
.mq-result-name a:hover { color: var(--red); }
.mq-result-year { color: var(--grey-light); font-weight: 600; font-size: 0.9rem; }
.mq-result-date { font-size: 1.9rem; }
.mq-result-status {
  font-family: var(--mq-title); font-weight: 700; font-style: italic; font-size: 1.4rem;
  color: var(--grey-light);
}
.mq-result.upcoming .mq-result-status { color: var(--red); }

/* PARTENAIRES */
.mq-cards { display: grid; grid-template-columns: repeat(2, minmax(0, 420px)); gap: 1.75rem; margin-bottom: 2.5rem; }
.mq-card { background: rgba(20, 20, 24, 0.9); border-top: 6px solid var(--red); padding: 1.5rem 1.75rem 2rem; }
.mq-card h3 { font-size: 2.2rem; color: var(--red); }
.mq-card-sub { font-family: var(--mq-title); font-weight: 700; font-style: italic; font-size: 1.25rem; margin: 0.25rem 0; }
.mq-card p:last-child { color: var(--grey-light); font-size: 0.95rem; }
.mq-strong { font-weight: 700; margin-bottom: 1.25rem; }

/* BANDEAU */
.mq-band {
  display: flex; flex-wrap: wrap; gap: 1.25rem;
  background: rgba(20, 20, 24, 0.95); padding: 1.25rem 3rem;
}

/* CONTACT */
.mq-contact { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: start; }
.mq-contact-line {
  display: table; margin-bottom: 0.6rem; padding: 0.6rem 1rem;
  background: rgba(36, 36, 40, 0.95); border-left: 5px solid var(--red);
  font-weight: 700; font-size: 1.1rem; transition: color var(--transition);
}
.mq-contact-line:hover { color: var(--red); }
.mq-contact figcaption { margin-top: 0.6rem; font-size: 0.85rem; color: var(--grey-light); }

@media (max-width: 900px) {
  .mq-box.mq-hero { min-height: 480px; }
  .mq-box.mq-stats, .mq-band { padding: 1.25rem 1.5rem; }
  .mq-box.mq-stats { grid-template-columns: 1fr; gap: 0.75rem; }
  .mq-about, .mq-contact { grid-template-columns: 1fr; }
  .mq-about-img2 { margin-top: 0; }
  .mq-cards { grid-template-columns: 1fr; }
  .mq-result { grid-template-columns: 1fr auto; }
  .mq-result-status { display: none; }
}
@media (max-width: 600px) {
  .mq-hero-actions { flex-direction: column; align-items: stretch; gap: 0.75rem; }
  .mq-result-date { font-size: 1.4rem; }
}
</style>

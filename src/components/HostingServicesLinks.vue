<template>
  <!--
    Crawlable internal-link section: real <a href> anchors (NOT window.open) with
    keyword-rich anchor text pointing to each dedicated hosting landing site.
    Rendered on the prerendered homepage so the links are in the static snapshot
    and pass link equity from cloud.runonflux.com to the games hub and the
    product subdomains.
    Links are followed on purpose (no rel="nofollow") — these are first-party
    related properties we want search engines to associate and rank.
    Each card shows the destination's social share image (og:image) as a banner
    on top, hot-linked from the destination, lazily loaded and hidden on load error.
  -->
  <section class="hosting-links" aria-labelledby="hosting-links-title">
    <div class="container">
      <h2 id="hosting-links-title" class="section-title">
        {{ t('hostingLinks.title') }}
      </h2>
      <p class="section-subtitle">{{ t('hostingLinks.subtitle') }}</p>

      <ul class="links-grid">
        <li
          v-for="service in services"
          :key="service.url"
          class="link-item"
        >
          <a
            :href="service.url"
            target="_blank"
            rel="noopener noreferrer"
            class="service-link"
          >
            <img
              :src="service.img"
              :alt="service.anchor"
              class="service-thumb"
              width="400"
              height="210"
              loading="lazy"
              decoding="async"
              @error="onImgError"
            >
            <span class="service-text">
              <span class="service-name-row">
                <span class="service-name">{{ service.anchor }}</span>
                <VIcon size="small" class="service-arrow">mdi-arrow-top-right</VIcon>
              </span>
              <span class="service-desc">{{ service.desc }}</span>
            </span>
          </a>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

// Hide a thumbnail if the cross-origin image fails to load (e.g. the subdomain
// is temporarily unreachable) so no broken-image icon is shown.
const onImgError = e => {
  e.target.style.display = 'none'
}

// Every game site now lives under the runonflux.com/games hub; the old
// <game>.runonflux.com subdomains only 301 into it, so link to the hub URL
// directly and skip the redirect hop. The same happened to n8n, WordPress, OpenClaw
// and Hermes on 2026-09-17: they are sections of runonflux.com/apps now. Orbit still
// has its own subdomain and stays as it is.
const GAMES_HUB = 'https://runonflux.com/games'
const APPS_HUB = 'https://runonflux.com/apps'

// Anchor text is intentionally hardcoded English keyword phrasing: these are
// the exact commercial search terms each destination targets, and they must stay
// stable across locales for SEO. `img` is each destination's og:image (social
// share preview), hot-linked from the site itself. Descriptions are translatable.
const services = [
  { anchor: 'Minecraft Server Hosting', url: `${GAMES_HUB}/minecraft`, img: `${GAMES_HUB}/apps/minecraft/og/home.webp`, desc: 'minecraft' },
  { anchor: 'Palworld Server Hosting', url: `${GAMES_HUB}/palworld`, img: `${GAMES_HUB}/apps/palworld/og/home.webp`, desc: 'palworld' },
  { anchor: 'Enshrouded Server Hosting', url: `${GAMES_HUB}/enshrouded`, img: `${GAMES_HUB}/apps/enshrouded/og/home.webp`, desc: 'enshrouded' },
  { anchor: 'Rust Server Hosting', url: `${GAMES_HUB}/rust`, img: `${GAMES_HUB}/apps/rust/og/home.webp`, desc: 'rust' },
  { anchor: 'Windrose Server Hosting', url: `${GAMES_HUB}/windrose`, img: `${GAMES_HUB}/apps/windrose/og/home.webp`, desc: 'windrose' },
  { anchor: 'Project Zomboid Server Hosting', url: `${GAMES_HUB}/zomboid`, img: `${GAMES_HUB}/apps/zomboid/og/home.webp`, desc: 'projectzomboid' },
  { anchor: 'Valheim Server Hosting', url: `${GAMES_HUB}/valheim`, img: `${GAMES_HUB}/apps/valheim/og/home.webp`, desc: 'valheim' },
  { anchor: 'Terraria Server Hosting', url: `${GAMES_HUB}/terraria`, img: `${GAMES_HUB}/apps/terraria/og/home.webp`, desc: 'terraria' },
  { anchor: 'FiveM Server Hosting', url: `${GAMES_HUB}/fivem`, img: `${GAMES_HUB}/apps/fivem/og/home.webp`, desc: 'fivem' },
  { anchor: 'RuneScape: Dragonwilds Server Hosting', url: `${GAMES_HUB}/dragonwilds`, img: `${GAMES_HUB}/apps/dragonwilds/og/home.webp`, desc: 'dragonwilds' },
  { anchor: 'V Rising Server Hosting', url: `${GAMES_HUB}/vrising`, img: `${GAMES_HUB}/apps/vrising/og/home.webp`, desc: 'vrising' },
  { anchor: 'Satisfactory Server Hosting', url: `${GAMES_HUB}/satisfactory`, img: `${GAMES_HUB}/apps/satisfactory/og/home.webp`, desc: 'satisfactory' },
  { anchor: '7 Days to Die Server Hosting', url: `${GAMES_HUB}/7-days-to-die`, img: `${GAMES_HUB}/apps/7dtd/og/home.webp`, desc: 'sevendaystodie' },
  { anchor: 'ARK: Survival Ascended Server Hosting', url: `${GAMES_HUB}/ark`, img: `${GAMES_HUB}/apps/ark/og/home.webp`, desc: 'ark' },
  { anchor: 'Hytale Server Hosting', url: `${GAMES_HUB}/hytale`, img: `${GAMES_HUB}/apps/hytale/og/home.webp`, desc: 'hytale' },
  { anchor: 'Arma Reforger Server Hosting', url: `${GAMES_HUB}/arma-reforger`, img: `${GAMES_HUB}/apps/arma-reforger/og/home.webp`, desc: 'armareforger' },
  { anchor: "Garry's Mod Server Hosting", url: `${GAMES_HUB}/garrys-mod`, img: `${GAMES_HUB}/apps/garrys-mod/og/home.webp`, desc: 'garrysmod' },
  { anchor: 'Factorio Server Hosting', url: `${GAMES_HUB}/factorio`, img: `${GAMES_HUB}/apps/factorio/og/home.webp`, desc: 'factorio' },
  { anchor: 'Unturned Server Hosting', url: `${GAMES_HUB}/unturned`, img: `${GAMES_HUB}/apps/unturned/og/home.webp`, desc: 'unturned' },
  { anchor: "Don't Starve Together Server Hosting", url: `${GAMES_HUB}/dont-starve-together`, img: `${GAMES_HUB}/apps/dont-starve-together/og/home.webp`, desc: 'dontstarvetogether' },
  { anchor: 'Core Keeper Server Hosting', url: `${GAMES_HUB}/core-keeper`, img: `${GAMES_HUB}/apps/core-keeper/og/home.webp`, desc: 'corekeeper' },
  { anchor: 'tModLoader Server Hosting', url: `${GAMES_HUB}/tmodloader`, img: `${GAMES_HUB}/apps/tmodloader/og/home.webp`, desc: 'tmodloader' },
  { anchor: 'The Isle Server Hosting', url: `${GAMES_HUB}/the-isle`, img: `${GAMES_HUB}/apps/the-isle/og/home.webp`, desc: 'theisle' },
  { anchor: 'Euro Truck Simulator 2 Server Hosting', url: `${GAMES_HUB}/euro-truck-simulator-2`, img: `${GAMES_HUB}/apps/euro-truck-simulator-2/og/home.webp`, desc: 'eurotrucksimulator2' },
  { anchor: 'Team Fortress 2 Server Hosting', url: `${GAMES_HUB}/team-fortress-2`, img: `${GAMES_HUB}/apps/team-fortress-2/og/home.webp`, desc: 'teamfortress2' },
  { anchor: 'ARK: Survival Evolved Server Hosting', url: `${GAMES_HUB}/ark-survival-evolved`, img: `${GAMES_HUB}/apps/ark-survival-evolved/og/home.webp`, desc: 'arksurvivalevolved' },
  { anchor: 'Vintage Story Server Hosting', url: `${GAMES_HUB}/vintage-story`, img: `${GAMES_HUB}/apps/vintage-story/og/home.webp`, desc: 'vintagestory' },
  { anchor: 'BeamMP Server Hosting', url: `${GAMES_HUB}/beammp`, img: `${GAMES_HUB}/apps/beammp/og/home.webp`, desc: 'beammp' },
  { anchor: 'Soulmask Server Hosting', url: `${GAMES_HUB}/soulmask`, img: `${GAMES_HUB}/apps/soulmask/og/home.webp`, desc: 'soulmask' },
  { anchor: 'Conan Exiles Server Hosting', url: `${GAMES_HUB}/conan-exiles`, img: `${GAMES_HUB}/apps/conan-exiles/og/home.webp`, desc: 'conanexiles' },
  { anchor: 'Sons of the Forest Server Hosting', url: `${GAMES_HUB}/sons-of-the-forest`, img: `${GAMES_HUB}/apps/sons-of-the-forest/og/home.webp`, desc: 'sonsoftheforest' },
  { anchor: 'Counter-Strike 2 Server Hosting', url: `${GAMES_HUB}/counter-strike-2`, img: `${GAMES_HUB}/apps/counter-strike-2/og/home.webp`, desc: 'counterstrike2' },
  { anchor: 'Abiotic Factor Server Hosting', url: `${GAMES_HUB}/abiotic-factor`, img: `${GAMES_HUB}/apps/abiotic-factor/og/home.webp`, desc: 'abioticfactor' },
  { anchor: 'SCUM Server Hosting', url: `${GAMES_HUB}/scum`, img: `${GAMES_HUB}/apps/scum/og/home.webp`, desc: 'scum' },
  { anchor: 'The Forest Server Hosting', url: `${GAMES_HUB}/the-forest`, img: `${GAMES_HUB}/apps/the-forest/og/home.webp`, desc: 'theforest' },
  { anchor: 'Icarus Server Hosting', url: `${GAMES_HUB}/icarus`, img: `${GAMES_HUB}/apps/icarus/og/home.webp`, desc: 'icarus' },
  { anchor: 'Killing Floor 2 Server Hosting', url: `${GAMES_HUB}/killing-floor-2`, img: `${GAMES_HUB}/apps/killing-floor-2/og/home.webp`, desc: 'killingfloor2' },
  { anchor: 'FOUNDRY Server Hosting', url: `${GAMES_HUB}/foundry`, img: `${GAMES_HUB}/apps/foundry/og/home.webp`, desc: 'foundry' },
  { anchor: 'Web3 WordPress Hosting', url: `${APPS_HUB}/wordpress`, img: `${APPS_HUB}/apps/wordpress/banner.webp`, desc: 'wordpress' },
  { anchor: 'n8n Hosting', url: `${APPS_HUB}/n8n`, img: `${APPS_HUB}/apps/n8n/banner.webp`, desc: 'n8n' },
  { anchor: 'OpenClaw AI Assistant Hosting', url: `${APPS_HUB}/openclaw`, img: `${APPS_HUB}/apps/openclaw/banner.webp`, desc: 'openclaw' },
  { anchor: 'Hermes AI Agent Hosting', url: `${APPS_HUB}/hermes`, img: `${APPS_HUB}/apps/hermes/banner.webp`, desc: 'hermes' },
  { anchor: 'Orbit — Deploy with Git', url: `${APPS_HUB}/orbit`, img: `${APPS_HUB}/apps/orbit/banner.webp`, desc: 'orbit' },
].map(s => ({ ...s, desc: t(`hostingLinks.services.${s.desc}`) }))
</script>

<style scoped>
.hosting-links {
  padding: 4rem 1rem 5rem;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 700;
  text-align: center;
  margin: 0 0 0.5rem;
  color: rgb(var(--v-theme-on-surface));
}

.section-subtitle {
  text-align: center;
  color: rgba(var(--v-theme-on-surface), 0.7);
  margin: 0 auto 2.5rem;
  max-width: 640px;
}

.links-grid {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 1.25rem;
}

.link-item {
  display: flex;
}

.service-link {
  display: flex;
  flex-direction: column;
  width: 100%;
  padding: 0.75rem;
  border-radius: 14px;
  text-decoration: none;
  background: rgba(var(--v-theme-on-surface), 0.03);
  border: 1px solid rgba(var(--v-theme-on-surface), 0.08);
  transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
}

.service-link:hover {
  transform: translateY(-3px);
  border-color: rgba(var(--v-theme-primary), 0.6);
  background: rgba(var(--v-theme-primary), 0.06);
}

.service-thumb {
  inline-size: 100%;
  block-size: auto;
  aspect-ratio: 40 / 21;
  border-radius: 10px;
  object-fit: cover;
  background: rgba(var(--v-theme-on-surface), 0.06);
}

.service-text {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  padding: 0.85rem 0.5rem 0.35rem;
}

.service-name-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.service-name {
  font-weight: 600;
  color: rgb(var(--v-theme-on-surface));
}

.service-desc {
  font-size: 0.85rem;
  color: rgba(var(--v-theme-on-surface), 0.65);
}

.service-arrow {
  color: rgba(var(--v-theme-on-surface), 0.4);
  flex-shrink: 0;
}

.service-link:hover .service-arrow {
  color: rgb(var(--v-theme-primary));
}
</style>

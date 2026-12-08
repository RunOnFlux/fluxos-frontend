<script setup>
import fluxSymbol from '@images/fluxcloud_symbol.svg?url'

/**
 * The 404 picture: the Flux network, its nodes linked to the Flux symbol, and one link that runs out to an empty
 * spot, where the page would be. Drawn in the theme's colours, so it suits light and dark; it only moves when the
 * person allows motion.
 */
const nodes = [
  { x: 90, y: 70, r: 14 },
  { x: 70, y: 200, r: 11 },
  { x: 170, y: 262, r: 12 },
  { x: 300, y: 262, r: 10 },
  { x: 250, y: 38, r: 10 },
]
</script>

<template>
  <svg
    class="flux-404-art"
    viewBox="0 0 480 300"
    role="img"
    aria-hidden="true"
    focusable="false"
  >
    <g class="links">
      <line
        v-for="(n, i) in nodes"
        :key="`l${i}`"
        x1="210"
        y1="150"
        :x2="n.x"
        :y2="n.y"
      />
      <line
        x1="90"
        y1="70"
        x2="250"
        y2="38"
      />
      <line
        x1="70"
        y1="200"
        x2="170"
        y2="262"
      />
      <line
        x1="170"
        y1="262"
        x2="300"
        y2="262"
      />
    </g>
    <line
      class="lost-link"
      x1="210"
      y1="150"
      x2="388"
      y2="128"
    />
    <circle
      v-for="(n, i) in nodes"
      :key="`n${i}`"
      class="node"
      :style="{ animationDelay: `${i * 0.4}s` }"
      :cx="n.x"
      :cy="n.y"
      :r="n.r"
    />
    <circle
      class="lost-node"
      cx="410"
      cy="125"
      r="26"
    />
    <circle
      class="halo"
      cx="210"
      cy="150"
      r="62"
    />
    <image
      :href="fluxSymbol"
      x="162"
      y="102"
      width="96"
      height="96"
    />
  </svg>
</template>

<style lang="scss" scoped>
.flux-404-art {
  display: block;
  inline-size: min(480px, 100%);
  block-size: auto;
  margin-inline: auto;
}

.links line {
  stroke: rgba(var(--v-theme-primary), 0.35);
  stroke-width: 2;
}

.lost-link {
  stroke: rgba(var(--v-theme-on-surface), 0.35);
  stroke-dasharray: 6 8;
  stroke-linecap: round;
  stroke-width: 2;
}

.node {
  fill: rgb(var(--v-theme-surface));
  stroke: rgb(var(--v-theme-primary));
  stroke-width: 2.5;
}

.lost-node {
  fill: none;
  stroke: rgba(var(--v-theme-on-surface), 0.4);
  stroke-dasharray: 5 7;
  stroke-width: 2;
}

.halo {
  fill: rgba(var(--v-theme-primary), 0.1);
}

@media (prefers-reduced-motion: no-preference) {
  .node {
    animation: node-pulse 3.2s ease-in-out infinite;
    transform-box: fill-box;
    transform-origin: center;
  }

  .lost-link {
    animation: link-search 1.6s linear infinite;
  }
}

@keyframes node-pulse {
  0%,
  100% {
    transform: scale(1);
  }

  50% {
    transform: scale(1.18);
  }
}

@keyframes link-search {
  to {
    stroke-dashoffset: -28;
  }
}
</style>

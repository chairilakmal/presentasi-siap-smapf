<!--
  Header for every content slide: section label, title, one-line context, rule.
  Kept in one component so the rhythm cannot drift between slides.

  Usage:
    <SlideHead
      eyebrow="PEMBAGIAN PERAN"
      title="Pembagian Tugas & Peran"
      lead="Sinergi antara guru mata pelajaran, operator sekolah, dan murid."
    />

  `meta` is optional and sits at the right end of the eyebrow line
  (used for the ASAS Ganjil period).
-->
<script setup>
defineProps({
  eyebrow: { type: String, required: true },
  title: { type: String, required: true },
  lead: { type: String, default: '' },
  meta: { type: String, default: '' },
})
</script>

<template>
  <header class="slide-head">
    <p class="slide-eyebrow">
      <span class="eyebrow-label">{{ eyebrow }}</span>
      <span v-if="meta" class="eyebrow-meta">{{ meta }}</span>
    </p>
    <h1 class="slide-title">{{ title }}</h1>
    <p v-if="lead" class="slide-sub">{{ lead }}</p>
  </header>
</template>

<style scoped>
.slide-head {
  border-bottom: 1px solid var(--line);
  padding-bottom: 1.1rem;
  margin-bottom: 2rem;
}

.slide-head .slide-eyebrow {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 2rem;
  margin: 0 0 0.75rem;
  font-family: 'Inter', sans-serif;
  font-size: 0.6875rem;
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: 0.13em;
  text-transform: uppercase;
  color: var(--soft);
}

.slide-head .eyebrow-meta {
  letter-spacing: 0.05em;
  font-weight: 500;
  white-space: nowrap;
}

.slide-head .slide-title {
  margin: 0;
  max-width: 34ch;
  font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
  font-size: 2rem;
  font-weight: 700;
  line-height: 1.14;
  letter-spacing: -0.025em;
  color: var(--ink);
  text-wrap: balance;
}

.slide-head .slide-sub {
  margin: 0.45rem 0 0;
  max-width: 62ch;
  font-family: 'Inter', sans-serif;
  font-size: 0.9375rem;
  line-height: 1.5;
  color: var(--muted);
}
</style>

<template>
  <nav v-if="socials.length" class="pod-socials" aria-label="Social media">
    <a
      v-for="social in socials"
      :key="social.name"
      :href="social.href"
      :aria-label="social.name"
      :title="social.name"
      v-bind="podcastLinkAttrs(social.href)"
    >
      <i :class="social.icon" aria-hidden="true"></i>
    </a>
  </nav>
</template>

<script setup>
import content from "~/assets/podcast.json";

// Add accounts once in podcast.json; every social area uses this list.
const socials = content.socials ?? [];
</script>

<style scoped>
.pod-socials {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.pod-socials a,
.pod-socials a:link,
.pod-socials a:visited {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  color: var(--pod-text);
  font-size: 1.4rem;
  text-decoration: none;
}

.pod-socials a:hover {
  opacity: 0.75;
}

.pod-socials a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
</style>

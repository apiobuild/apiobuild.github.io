<template>
  <article :id="station.id" class="pod-station" :class="{ 'is-arrived': arrived }" :lang="station.copyLang">
    <!-- The platform in the hero's frame. Decorative: the copy below repeats
      what matters, and carries the title for screen readers. -->
    <div class="pod-station-stage" aria-hidden="true">
      <PodcastBezel :name="labels.frameName" :tag="labels.frameTag">
        <div class="pod-station-scene">
          <div class="pod-station-frieze"></div>
          <div class="pod-station-pillar pod-station-pillar-a"></div>
          <div class="pod-station-pillar pod-station-pillar-b"></div>

          <div class="pod-station-floor"></div>

          <div class="pod-station-poster">
            <div class="pod-station-poster-title">{{ station.posterTitle || station.title }}</div>
            <template v-if="station.posterSubtitle || station.guest">
              <div class="pod-station-poster-rule"></div>
              <div class="pod-station-poster-guest">{{ station.posterSubtitle || station.guest }}</div>
            </template>
            <span v-if="language.badge" class="pod-station-lang" :lang="language.htmlLang">{{ language.label }}</span>
          </div>

          <!-- Extras on the platform (a pet, a prop), placed in scene pixels
            from the config: its left edge, how far above the scene's bottom
            it stands, and its height. -->
          <img
            v-for="(prop, index) in station.props"
            :key="index"
            class="pod-station-prop"
            :src="prop.image"
            :style="{ left: `${prop.left}px`, bottom: `${prop.bottom}px`, height: `${prop.height}px` }"
            alt=""
            draggable="false"
          />

          <img
            v-if="station.character"
            class="pod-station-character"
            :src="station.character"
            :style="{ '--pod-character-scale': station.characterScale ?? 1, left: station.characterLeft != null ? `${station.characterLeft}px` : null }"
            alt=""
            draggable="false"
          />
        </div>
      </PodcastBezel>
    </div>

    <div class="pod-station-details">
      <div class="pod-station-copy">
        <h2 class="pod-station-title" :lang="language.htmlLang">
          {{ station.title }}<template v-if="station.guest">{{ labels.withGuest.replace("{guest}", station.guest) }}</template>
        </h2>
        <p v-if="date || language.badge" class="pod-eyebrow">
          {{ date }}
          <span v-if="language.badge" class="pod-station-lang" :lang="language.htmlLang">{{ language.label }}</span>
        </p>
        <p v-if="station.headline" class="pod-station-headline" :lang="language.htmlLang">
          {{ station.headline }}
        </p>
        <p v-if="station.description" class="pod-station-description" :lang="language.htmlLang">
          <template v-for="(part, index) in descriptionParts" :key="index"><a v-if="part.href" :href="part.href" target="_blank" rel="noopener">{{ part.text }}</a><template v-else>{{ part.text }}</template></template>
        </p>
      </div>

      <!-- Listen and Share, at the bottom right. On a phone they're round
        buttons beside the headline; the words stay for screen readers. -->
      <div class="pod-station-foot">
        <a v-if="live" class="pod-station-listen" :href="station.spotify" target="_blank" rel="noopener">
          <i class="fas fa-play" aria-hidden="true"></i>
          <span class="pod-station-button-label">{{ labels.listen }}</span>
        </a>
        <span v-else class="pod-station-listen pod-station-soon">{{ labels.comingSoon }}</span>
        <button v-if="live" type="button" class="pod-station-share" @click="share">
          <i class="fas fa-arrow-up-from-bracket" aria-hidden="true"></i>
          <span class="pod-station-button-label">{{ labels.share }}</span>
        </button>
      </div>
    </div>
  </article>
</template>

<script setup>
import { computed, watch } from "vue";
import { formatAirDate } from "~/utils/airDate";

const props = defineProps({
  // One entry of podcast-episodes.json's "stations", with `character`
  // already resolved to a built URL by the page.
  station: { type: Object, required: true },
  labels: { type: Object, required: true },
  // This station's entry from podcast-episodes.json's "languages", resolved
  // by the page; `badge` is false for the show's default language.
  language: { type: Object, required: true },
  // Set once the station first scrolls into view, so the character steps
  // onto the platform as it arrives rather than all of them at page load.
  arrived: { type: Boolean, default: false }
});

// "#" or a missing link is an episode that isn't out yet.
const live = computed(() => !!props.station.spotify && props.station.spotify !== "#");

const descriptionParts = computed(() => {
  const description = props.station.description || "";
  const link = props.station.descriptionLink;
  if (!link?.text) return [{ text: description }];
  return description.split(link.text).flatMap((text, index) =>
    index ? [{ text: link.text, href: link.href }, { text }] : [{ text }]
  );
});

const date = computed(() =>
  formatAirDate(props.station.date, { month: "short", day: "numeric", year: "numeric" }, props.labels.dateLocale)
);

// ---- Share ---------------------------------------------------------------

// The station's share card (scripts/share-cards.mjs), fetched as it scrolls
// into view rather than on tap: iPhones drop a share that waits after the
// tap for its file. Stays null until an image arrives, so a dev server,
// which has no cards and answers with a page, never hands one out.
let cardFile = null;
let cardRequested = false;
watch(
  () => props.arrived,
  (arrived) => {
    if (!arrived || !live.value || cardRequested) return;
    cardRequested = true;
    fetch(props.station.shareCard)
      .then((res) => (res.ok && res.headers.get("content-type")?.startsWith("image/") ? res.blob() : null))
      .then((blob) => {
        if (blob) cardFile = new File([blob], `${props.station.id}.jpg`, { type: blob.type });
      })
      .catch(() => {});
  },
  { immediate: true }
);

// The card and the Spotify link to the share sheet, where Instagram, WhatsApp
// and the rest live. Until the card is in, or without file sharing, just the
// link. With no share sheet (most desktop browsers), the card downloads, or
// Spotify opens if there's no card.
async function share() {
  const text = `${props.station.headline}\n${props.station.spotify}`;
  useTrackEvent("share", { content_type: "episode", item_id: props.station.id });
  try {
    if (cardFile && navigator.canShare?.({ files: [cardFile] })) {
      await navigator.share({ files: [cardFile], text });
    } else if (navigator.share) {
      await navigator.share({ title: props.station.title, text: props.station.headline, url: props.station.spotify });
    } else if (cardFile) {
      const link = document.createElement("a");
      link.href = URL.createObjectURL(cardFile);
      link.download = cardFile.name;
      link.click();
      URL.revokeObjectURL(link.href);
    } else {
      window.open(props.station.spotify, "_blank", "noopener");
    }
  } catch {
    // Closing the share sheet rejects; nothing to do.
  }
}
</script>

<script>
export default {
  name: "PodcastStation"
};
</script>

<style scoped>
.pod-station {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  /* Clears the sticky bar when a jump lands on this station. */
  scroll-margin-top: 6rem;
}

/* PodcastBezel fits its 488x620 frame in here. Capped to the screen height
   left by the bar and the copy. */
.pod-station-stage {
  width: 100%;
  aspect-ratio: 488 / 620;
  max-height: max(15rem, calc(100svh - var(--pod-bar-h, 4.5rem) - var(--pod-station-copy-h, 15.75rem)));
}

/* The frame's 460x499 viewport, drawn in the same pixels as the hero's
   platforms (NinthTrain.vue). */
.pod-station-scene {
  position: absolute;
  inset: 0;
  overflow: hidden;
  background-color: #efece5;
  background-image:
    repeating-linear-gradient(0deg, rgba(32, 38, 48, 0.1) 0 1px, transparent 1px 22px),
    repeating-linear-gradient(90deg, rgba(32, 38, 48, 0.1) 0 1px, transparent 1px 22px);
}

.pod-station-scene > * {
  position: absolute;
}

.pod-station-frieze {
  left: 0;
  right: 0;
  top: 132px;
  height: 26px;
  background: #2b3340;
}

.pod-station-pillar {
  top: 0;
  width: 22px;
  height: 400px;
  background: #39414e;
}

.pod-station-pillar-a {
  left: 36px;
}
.pod-station-pillar-b {
  right: 36px;
}

.pod-station-floor {
  left: 0;
  right: 0;
  top: 360px;
  bottom: 0;
  background: #5f636b;
  border-top: 15px solid #e8b33a;
  box-shadow: inset 0 3px 0 rgba(0, 0, 0, 0.22);
}

/* The hero's dark card, with the same skewed edges standing in for depth. */
.pod-station-poster {
  left: 70px;
  top: 40px;
  width: 168px;
  box-sizing: border-box;
  padding: 13px 15px;
  background: #0c0f16;
  color: #fdfbf7;
}

.pod-station-poster::before,
.pod-station-poster::after {
  content: "";
  position: absolute;
}

.pod-station-poster::before {
  left: 0;
  top: 100%;
  width: 100%;
  height: 9px;
  background: #2a2f36;
  transform: skewX(45deg);
  transform-origin: top left;
}

.pod-station-poster::after {
  left: 100%;
  top: 0;
  width: 9px;
  height: 100%;
  background: #1a1e24;
  transform: skewY(45deg);
  transform-origin: left top;
}

.pod-station-poster-guest {
  font-size: 18px;
  font-weight: 900;
  letter-spacing: 0.06em;
  color: #ffc694;
}

.pod-station-poster-rule {
  height: 2px;
  margin: 10px 0;
  background: rgba(253, 251, 247, 0.5);
}

.pod-station-poster-title {
  font-size: 21px;
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -0.02em;
}


/* Feet on the platform; characterScale in the config shrinks a pet, and
   characterLeft moves the character in from the right. */
.pod-station-character,
.pod-station-prop {
  left: 280px;
  bottom: 40px;
  height: calc(320px * var(--pod-character-scale));
  width: auto;
  pointer-events: none;
  user-select: none;
  opacity: 0;
  transform: translateY(10%);
  transition:
    opacity 0.5s ease-out,
    transform 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.pod-station-prop {
  left: auto;
  bottom: auto;
  height: auto;
  /* In just after the character. */
  transition-delay: 0.15s;
}

.pod-station.is-arrived .pod-station-character,
.pod-station.is-arrived .pod-station-prop {
  opacity: 1;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  .pod-station-character,
  .pod-station-prop {
    transition: none;
  }
}

/* Desktop: the portrait platform sits beside its copy instead of above it,
   a station per screen as on a phone, the frame capped well short of it. */
@media (min-width: 60.01rem) {
  .pod-station {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr);
    align-items: center;
    gap: 2.5rem;
    box-sizing: border-box;
    min-height: calc(100svh - var(--pod-bar-h, 4.5rem));
    padding-block: 1.5rem;
    scroll-snap-align: start;
    scroll-margin-top: var(--pod-bar-h, 4.5rem);
  }
  .pod-station-stage {
    width: auto;
    height: min(calc(100svh - var(--pod-bar-h, 4.5rem) - 8rem), 30rem);
    max-height: none;
  }
}

/* One column: a station per screen, copy trimmed to fit. */
@media (max-width: 60rem) {
  .pod-station {
    scroll-snap-align: start;
    scroll-margin-top: var(--pod-bar-h, 9.5rem);
    gap: 0.9rem;
    padding-block: 1rem 1.5rem;
    /* A screen tall under the bar: the frame centred in the room above the
       copy, and the copy at the bottom. dvh, not svh: once the browser's
       address bar slides away on scroll, svh is short of the screen by the
       bar's height and the next station shows under this one. The frame
       stays capped by svh (above), so it doesn't resize as the bar comes
       and goes; the room around it does. */
    box-sizing: border-box;
    min-height: calc(100svh - var(--pod-bar-h, 4.5rem));
    min-height: calc(100dvh - var(--pod-bar-h, 4.5rem));
  }
  .pod-station-stage {
    margin-block: auto;
  }
  .pod-station-copy {
    gap: 0.35rem;
  }
  .pod-station-headline {
    font-size: 1.25rem;
  }
  /* Headline and the buttons only: on a phone the description is one thing
     too many. */
  .pod-station-description {
    display: none;
  }
  /* The play button sits to the right of the copy, level with the
     headline's last line, instead of on a row of its own. Scoped under
     .pod-station so these win over the base rules further down the file. */
  .pod-station .pod-station-details {
    flex-direction: row;
    align-items: flex-end;
    gap: 1rem;
  }
  .pod-station .pod-station-copy {
    flex: 1 1 auto;
  }
  .pod-station .pod-station-foot {
    flex: 0 0 auto;
    flex-wrap: nowrap;
    gap: 0.6rem;
  }
  .pod-station-listen {
    font-size: 0.95rem;
    padding: 0.6rem 1.1rem 0.6rem 0.9rem;
  }
  /* Just the play icon in an orange circle. */
  a.pod-station-listen {
    justify-content: center;
    width: 3.25rem;
    height: 3.25rem;
    padding: 0;
    font-size: 1.15rem;
  }
  /* The triangle's visual centre sits left of its box. */
  a.pod-station-listen .fa-play {
    margin-left: 0.15em;
  }
  /* Share, an outlined circle the same size after it. */
  .pod-station .pod-station-share {
    justify-content: center;
    width: 3.25rem;
    height: 3.25rem;
    padding: 0;
  }
  .pod-station-button-label {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
}

.pod-station-details {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.pod-station-foot {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.pod-station-copy {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

/* For screen readers; the frame shows the title. */
.pod-station-title {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.pod-station-headline {
  font-family: var(--pod-display);
  font-weight: 800;
  font-size: clamp(1.5rem, 3vw, 2.1rem);
  line-height: 1.1;
  letter-spacing: -0.02em;
  text-wrap: balance;
}

.pod-station-description {
  color: var(--pod-text-muted);
  font-size: 1rem;
  line-height: 1.5;
  max-width: 36rem;
}

.pod-station-description a {
  color: var(--pod-accent);
  text-decoration: underline;
  text-underline-offset: 0.15em;
}

.pod-station-listen {
  flex-shrink: 0;
  margin-left: auto;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.3rem 0.65rem 1.05rem;
  border-radius: 999px;
  background: var(--pod-accent);
  font-weight: 800;
  font-size: 1rem;
  line-height: 1.2;
  transition: background-color 0.2s;
}

.podcast-page a.pod-station-listen:link,
.podcast-page a.pod-station-listen:visited {
  color: #fff;
}

.podcast-page a.pod-station-listen:hover {
  background: var(--pod-accent-strong);
  color: #fff;
}

.pod-station-listen .fa-play {
  font-size: 0.85em;
}

.pod-station-share {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.55rem 1.1rem;
  border: 2px solid var(--pod-rule);
  border-radius: 999px;
  background: transparent;
  color: var(--pod-text);
  font: inherit;
  font-weight: 800;
  font-size: 1rem;
  line-height: 1.2;
  cursor: pointer;
  transition: border-color 0.2s;
}

.pod-station-share:hover {
  border-color: var(--pod-accent);
}

.pod-station-soon {
  border: 2px dashed var(--pod-rule);
  background: transparent;
  color: var(--pod-text-muted);
}

.pod-station-lang {
  display: inline-flex;
  margin-left: 0.5em;
  padding: 0.1em 0.55em;
  border: 1px solid currentColor;
  border-radius: 999px;
  font-size: 0.7rem;
  letter-spacing: 0.08em;
  text-transform: none;
}

.pod-station-poster .pod-station-lang {
  margin: 10px 0 0;
  font-size: 11px;
}

</style>

<template>
  <div class="pod-episodes">
    <!-- Sticky, so the way back and the station finder are always in reach
      however far down the line someone has ridden. -->
    <header ref="bar" class="pod-episodes-bar">
      <div class="pod-shell pod-episodes-bar-inner">
        <NuxtLink class="pod-episodes-back" :to="content.links.home">
          <i class="fas fa-arrow-left" aria-hidden="true"></i>
          <img class="pod-episodes-bullet" :src="nineCoin" alt="" draggable="false" />
          <span>{{ showTitle }}</span>
        </NuxtLink>

        <div class="pod-episodes-search" @keydown="onSearchKey">
          <i class="fas fa-magnifying-glass" aria-hidden="true"></i>
          <input
            ref="searchInput"
            v-model="query"
            type="search"
            role="combobox"
            :placeholder="page.searchPlaceholder"
            :aria-label="page.searchPlaceholder"
            aria-controls="pod-episodes-results"
            :aria-expanded="showResults"
            :aria-activedescendant="showResults && results[highlight] ? `pod-result-${results[highlight].id}` : undefined"
            autocomplete="off"
            @focus="searchFocused = true"
            @blur="searchFocused = false"
          />
          <ul v-if="showResults" id="pod-episodes-results" class="pod-episodes-results" role="listbox">
            <li
              v-for="(station, index) in results"
              :id="`pod-result-${station.id}`"
              :key="station.id"
              role="option"
              :aria-selected="index === highlight"
              :class="{ 'is-highlighted': index === highlight }"
              @mousedown.prevent="goTo(station.id)"
              @mouseenter="highlight = index"
            >
              <span class="pod-episodes-result-station">{{ station.station }}</span>
              <span class="pod-episodes-result-meta">{{ station.title }}</span>
            </li>
            <li v-if="!results.length" class="pod-episodes-result-empty" role="option" aria-disabled="true">
              {{ page.noResultsLabel }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Phones and tablets have no line map, so a strip of it rides in the
        sticky bar: the station in view centred and filled, the next stop to
        its right, labelled as such, the way a train's own line map reads. -->
      <p v-if="currentStation" class="pod-shell pod-episodes-strip">
        <span class="pod-episodes-strip-track" aria-hidden="true"></span>
        <span class="pod-episodes-strip-stop is-current">
          <span class="pod-episodes-strip-name" :lang="currentStation.language.htmlLang">{{ currentStation.station }}</span>
          <span class="pod-episodes-stop" aria-hidden="true"></span>
        </span>
        <span v-if="next" class="pod-episodes-strip-stop is-next">
          <span class="pod-episodes-strip-name">
            <span class="pod-episodes-strip-label">{{ page.nextStopLabel }}</span>
            <span :lang="next.language.htmlLang">{{ next.station }}</span>
          </span>
          <span class="pod-episodes-stop" aria-hidden="true"></span>
        </span>
      </p>
    </header>

    <!-- For screen readers; the platforms say what the page is. -->
    <h1 class="pod-episodes-title">{{ page.title }}</h1>

    <div class="pod-shell pod-episodes-body">
      <!-- The line map: every station as a stop on one line, the one in view
        lit. Doubles as the table of contents. -->
      <nav class="pod-episodes-line" :aria-label="page.title">
        <!-- The coming-next episode has no platform yet, so it lives only
          here: an unfilled stop at the top of the line, above the newest,
          so the line reads newest to oldest down the page like the platforms. -->
        <div v-if="next" class="pod-episodes-next">
          <div class="pod-episodes-next-stop">
            <span class="pod-episodes-stop" aria-hidden="true"></span>
            <span class="pod-episodes-stop-name">
              {{ next.station }}
              <span v-if="next.language.badge" class="pod-episodes-stop-lang" :lang="next.language.htmlLang">{{ next.language.label }}</span>
            </span>
            <span class="pod-episodes-stop-ep">{{ page.nextStopLabel }}</span>
          </div>
        </div>
        <ol>
          <li
            v-for="station in stations"
            :key="station.id"
            :class="{ 'is-current': station.id === current }"
          >
            <a :href="`#${station.id}`" :aria-current="station.id === current ? 'location' : undefined" @click.prevent="goTo(station.id)">
              <span class="pod-episodes-stop" aria-hidden="true"></span>
              <span class="pod-episodes-stop-name">
                {{ station.station }}
                <span v-if="station.language.badge" class="pod-episodes-stop-lang" :lang="station.language.htmlLang">{{ station.language.label }}</span>
              </span>
              <span class="pod-episodes-stop-ep">{{ station.title }}</span>
            </a>
          </li>
        </ol>
      </nav>

      <main class="pod-episodes-stations">
        <PodcastStation
          v-for="station in stations"
          :key="station.id"
          :ref="(el) => (stationEls[station.id] = el?.$el)"
          :station="station"
          :labels="labels"
          :language="station.language"
          :arrived="arrived.has(station.id)"
        />
      </main>
    </div>

    <PodcastFooter :links="content.footer" />
  </div>
</template>

<script setup>
// Every station lives in assets/podcast-episodes.json: add one there with a
// Spotify link and a character image and it joins the line. Character images
// go in assets/episodes/ (or reuse one from assets/ninth-hero/) and are named
// by filename in the JSON.
import { computed, onBeforeUnmount, onMounted, reactive, ref } from "vue";
import nineCoin from "~/assets/podcast-nine-coin.webp";

// The Mandarin page (/podcast/zh/episodes) lays podcast-episodes.zh.json over
// the English labels and stations (see usePodcastContent).
definePageMeta({
  layout: "podcast",
  alias: ["/podcast/zh/episodes"],
  key: (route) => route.path,
  // An address with a station in it lands on that station (see onMounted);
  // the router's own scroll to the top would come after and undo it.
  scrollToTop: (to) => !to.hash
});

const route = useRoute();
const lang = podcastLangOf(route.path);
const content = podcastContent(lang);
const page = podcastEpisodes(lang);

// Same reason as podcast/index.vue: a path arriving as a string from JSON is
// never seen by the bundler, so glob the folders and look up by filename.
const images = Object.fromEntries(
  Object.entries({
    ...import.meta.glob("../../assets/ninth-hero/*", { eager: true, import: "default" }),
    ...import.meta.glob("../../assets/episodes/*", { eager: true, import: "default" })
  }).map(([path, url]) => [path.split("/").pop(), url])
);

// An episode names its language by code ("zh"); leaving it out means the
// show's default. Only a non-default language earns a badge.
const resolveLanguage = (code = page.defaultLanguage, hideBadge = false) => ({
  code,
  ...page.languages[code],
  badge: !hideBadge && code !== page.defaultLanguage
});

const allStations = page.stations.map((station) => ({
  ...station,
  character: images[station.character] ?? null,
  props: (station.props ?? []).map((prop) => ({ ...prop, image: images[prop.image] ?? null })).filter((prop) => prop.image),
  language: resolveLanguage(station.language, station.hideLanguageBadge),
  // Its share card, made at build time by scripts/share-cards.mjs.
  shareCard: `/podcast/share/${station.id}${lang === "en" ? "" : `.${lang}`}.jpg`
}));

// "next": true marks the episode that's coming but not out. It gets no
// platform, only the unfilled stop at the end of the line map.
const stations = allStations.filter((s) => !s.next);
const next = allStations.find((s) => s.next);

const showTitle = content.hero.title;
const labels = {
  listen: page.listenLabel,
  share: page.shareLabel,
  comingSoon: page.comingSoonLabel,
  withGuest: page.withGuestLabel,
  // Every platform's frame carries the show's name, as the hero's does.
  frameName: content.hero.scene.name,
  frameTag: content.hero.scene.tag,
  dateLocale: PODCAST_LANGS[lang].dateLocale
};

// ---- Where the rider is --------------------------------------------------

const current = ref(stations[0]?.id);
const currentStation = computed(() => stations.find((s) => s.id === current.value));
// Stations whose character has stepped on; never emptied, so scrolling back
// up doesn't replay every arrival.
const arrived = reactive(new Set());
const stationEls = {};
let observer = null;

// The sticky bar's real height, so a phone's station fills exactly the
// screen under it (see Station.vue).
const bar = ref(null);
let barObserver = null;
const setBarHeight = () =>
  document.documentElement.style.setProperty("--pod-bar-h", `${bar.value.offsetHeight}px`);

onMounted(() => {
  setBarHeight();
  barObserver = new ResizeObserver(setBarHeight);
  barObserver.observe(bar.value);

  // A band across the middle of the screen: whichever station crosses it is
  // the one you're at, and the address follows it, so switching language or
  // copying the link keeps your place.
  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;
        current.value = entry.target.id;
        arrived.add(entry.target.id);
        history.replaceState(history.state, "", `#${entry.target.id}`);
      }
    },
    { rootMargin: "-40% 0px -50% 0px" }
  );
  for (const el of Object.values(stationEls)) if (el) observer.observe(el);

  // The first screen's station has already arrived by the time you look.
  if (stations[0]) arrived.add(stations[0].id);

  // A shared link to a station lands on it.
  const hash = decodeURIComponent(window.location.hash.slice(1));
  if (hash && stations.some((s) => s.id === hash)) goTo(hash, "instant");
});

onBeforeUnmount(() => {
  observer?.disconnect();
  barObserver?.disconnect();
  document.documentElement.style.removeProperty("--pod-bar-h");
});

function goTo(id, behavior = "smooth") {
  const el = stationEls[id];
  if (!el) return;
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  el.scrollIntoView({ behavior: reduce ? "instant" : behavior, block: "start" });
  history.replaceState(null, "", `#${id}`);
  current.value = id;
  arrived.add(id);
  query.value = "";
  searchInput.value?.blur();
}

// ---- Station finder ------------------------------------------------------

const searchInput = ref(null);
const query = ref("");
const searchFocused = ref(false);
const highlight = ref(0);

const results = computed(() => {
  const q = query.value.trim().toLowerCase();
  if (!q) return [];
  return stations
    .filter((s) =>
      [s.station, s.title, s.headline, s.guest, s.description, s.language.label, s.language.searchAs]
        .filter(Boolean)
        .some((field) => field.toLowerCase().includes(q))
    )
    .slice(0, 6);
});

const showResults = computed(() => searchFocused.value && query.value.trim() !== "");

function onSearchKey(event) {
  if (!showResults.value) return;
  if (event.key === "ArrowDown") {
    event.preventDefault();
    highlight.value = Math.min(highlight.value + 1, results.value.length - 1);
  } else if (event.key === "ArrowUp") {
    event.preventDefault();
    highlight.value = Math.max(highlight.value - 1, 0);
  } else if (event.key === "Enter" && results.value[highlight.value]) {
    event.preventDefault();
    goTo(results.value[highlight.value].id);
  } else if (event.key === "Escape") {
    query.value = "";
  } else {
    highlight.value = 0;
  }
}

usePodcastHead({ title: page.meta.title, description: page.meta.description, path: route.path });
</script>

<script>
export default {
  name: "PodcastEpisodes"
};
</script>

<style scoped>
/* Mandarin titles fall back past Archivo, which has no CJK glyphs. */
.pod-episodes {
  font-family: Archivo, "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif;
}

/* Night-platform dark, the same token swap the hero makes. */
.pod-episodes {
  --pod-bg: #101014;
  --pod-bg-raised: #1b1b22;
  --pod-text: #f4f1e8;
  --pod-text-muted: #c9c6bc;
  --pod-accent: #ff6319;
  --pod-accent-strong: #e0551a;
  --pod-rule: rgba(244, 241, 232, 0.18);
  display: flex;
  flex-direction: column;
  flex: 1;
  background: var(--pod-bg);
  color: var(--pod-text);
}

.pod-episodes :deep(.pod-eyebrow) {
  color: #ffc694;
}

.pod-episodes :deep(.pod-footer) {
  border-top: 1px solid var(--pod-rule);
}

/* ---- Bar ---------------------------------------------------------------- */

.pod-episodes-bar {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(16, 16, 20, 0.92);
  backdrop-filter: blur(8px);
}

.pod-episodes-bar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  /* The language tile's resting height is tuned against this padding and
     the search box's height (LangTile.vue). */
  padding-block: 0.9rem;
}

.pod-episodes .pod-episodes-back,
.pod-episodes .pod-episodes-back:link,
.pod-episodes .pod-episodes-back:visited {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-weight: 800;
  font-size: 1rem;
  color: var(--pod-text);
  white-space: nowrap;
}

.pod-episodes .pod-episodes-back:hover {
  color: var(--pod-accent);
}

.pod-episodes-bullet {
  height: 2rem;
  width: auto;
  user-select: none;
}

.pod-episodes-search {
  position: relative;
  flex: 0 1 22rem;
  /* Otherwise it won't shrink below the input's default width, which on a
     narrow phone pushes the bar past the screen's right edge. */
  min-width: 0;
  /* Stops short of the column's right edge, where the language tile drops
     down from the top of the screen (LangTile.vue), with the same small gap
     whichever tile is showing. */
  margin-right: calc(var(--pod-tile-w) + 0.5rem);
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.5rem 1rem;
  border: 1px solid var(--pod-rule);
  border-radius: 999px;
  background: var(--pod-bg-raised);
  color: var(--pod-text-muted);
}

.pod-episodes-search:focus-within {
  border-color: var(--pod-accent);
}

.pod-episodes-search input {
  flex: 1;
  min-width: 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: var(--pod-text);
  font: inherit;
  font-size: 0.95rem;
}

.pod-episodes-search input::placeholder {
  color: var(--pod-text-muted);
  opacity: 0.7;
}

/* Over the line strip below the search, which comes later on the page. */
.pod-episodes-results {
  position: absolute;
  z-index: 5;
  top: calc(100% + 0.5rem);
  left: 0;
  right: 0;
  margin: 0;
  padding: 0.4rem;
  list-style: none;
  background: var(--pod-bg-raised);
  border: 1px solid var(--pod-rule);
  border-radius: 14px;
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
}

.pod-episodes-results li {
  display: flex;
  flex-direction: column;
  padding: 0.5rem 0.75rem;
  border-radius: 10px;
  cursor: pointer;
  line-height: 1.35;
}

.pod-episodes-results li.is-highlighted {
  background: rgba(255, 99, 25, 0.18);
}

.pod-episodes-result-station {
  font-weight: 800;
  color: var(--pod-text);
}

.pod-episodes-result-meta {
  font-size: 0.85rem;
  color: var(--pod-text-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.pod-episodes-results li.pod-episodes-result-empty {
  cursor: default;
  font-size: 0.9rem;
  color: var(--pod-text-muted);
}

/* ---- Body --------------------------------------------------------------- */

/* A screen tall, so the footer sits below the fold; centred on desktop. */
.pod-episodes-body {
  min-height: calc(100svh - var(--pod-bar-h, 4.5rem));
  box-sizing: border-box;
  align-content: center;
  display: grid;
  grid-template-columns: 12rem minmax(0, 1fr);
  gap: 3rem;
  padding-block: 2rem;
}

/* Held in the middle of the screen under the bar while the stations scroll. */
.pod-episodes-line {
  position: sticky;
  top: var(--pod-bar-h, 4.5rem);
  align-self: start;
  box-sizing: border-box;
  height: calc(100svh - var(--pod-bar-h, 4.5rem));
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.pod-episodes-title {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.pod-episodes-line ol {
  position: relative;
  margin: 0;
  padding: 0;
  list-style: none;
}

/* The line itself, running through every stop's dot. */
.pod-episodes-line ol::before {
  content: "";
  position: absolute;
  left: 0.55rem;
  top: 0.9rem;
  bottom: 0.9rem;
  width: 4px;
  margin-left: -2px;
  background: #ff6319;
}

.pod-episodes-line a,
.pod-episodes-line a:link,
.pod-episodes-line a:visited {
  position: relative;
  display: grid;
  grid-template-columns: 1.1rem 1fr;
  column-gap: 0.9rem;
  padding-block: 0.45rem;
  color: var(--pod-text-muted);
  line-height: 1.3;
}

.pod-episodes-line a:hover .pod-episodes-stop-name {
  color: var(--pod-text);
}

.pod-episodes-stop {
  grid-row: span 2;
  align-self: start;
  margin-top: 0.15rem;
  width: 1.1rem;
  height: 1.1rem;
  border-radius: 50%;
  background: var(--pod-bg);
  border: 3px solid #ff6319;
  transition: transform 0.2s, background-color 0.2s;
}

.pod-episodes-stop-name {
  font-weight: 700;
  font-size: 0.95rem;
}

.pod-episodes-stop-ep {
  font-size: 0.75rem;
  letter-spacing: 0.12em;
}

/* Aired stops are filled; only the next stop stays hollow. */
.pod-episodes-line li .pod-episodes-stop {
  background: #ff6319;
}

/* The one in view gets a halo, not a bigger dot: every stop on the line is
   the same size. */
.pod-episodes-line li.is-current .pod-episodes-stop {
  box-shadow: 0 0 0 4px rgba(255, 99, 25, 0.35);
}

.is-current .pod-episodes-stop {
  background: #ff6319;
}

.is-current .pod-episodes-stop-name {
  color: var(--pod-text);
}


/* ---- The next stop ---- */
.pod-episodes-next {
  position: relative;
  margin-bottom: 0.5rem;
}

/* The line running on from this stop down into the newest aired one. */
.pod-episodes-next::before {
  content: "";
  position: absolute;
  left: 0.55rem;
  top: 1rem;
  bottom: -1.9rem;
  width: 4px;
  margin-left: -2px;
  background: #ff6319;
}

.pod-episodes-next-stop {
  display: grid;
  grid-template-columns: 1.1rem 1fr;
  column-gap: 0.9rem;
  padding-block: 0.45rem;
  line-height: 1.3;
}

.pod-episodes-next .pod-episodes-stop {
  position: relative;
}

.pod-episodes-next .pod-episodes-stop-ep {
  color: #e8b33a;
}

.pod-episodes-strip {
  display: none;
}

/* A station per screen (see Station.vue), so no gap between them. */
.pod-episodes-stations {
  display: flex;
  flex-direction: column;
}

/* Scrolling settles on one station at a time. */
:global(html:has(.pod-episodes)) {
  scroll-snap-type: y proximity;
}

/* On desktop, always: a wheel or trackpad flick lands on the next station.
   The footer is a stop too, or it could never be scrolled to. */
@media (min-width: 60.01rem) {
  :global(html:has(.pod-episodes)) {
    scroll-snap-type: y mandatory;
  }
  :global(.pod-episodes .pod-footer) {
    scroll-snap-align: end;
  }
}

/* One column: the line map gives way. */
@media (max-width: 60rem) {
  .pod-episodes-body {
    grid-template-columns: minmax(0, 1fr);
    align-content: start;
    padding-top: 1.5rem;
  }
  .pod-episodes-line {
    display: none;
  }

  /* Three columns: the current stop in the middle one, the next stop at
     the right edge, one thin track through both dots. Every stop has the
     same two rows -- name, dot -- so the names line up and the dots share a
     row the track can run along. Kept small and quiet: it's a wayfinding
     aid, and on a phone every rem it takes comes out of the station below. */
  .pod-episodes-strip {
    --strip-name: 1.1rem;
    --strip-gap: 0.15rem;
    --strip-dot: 0.7rem;
    position: relative;
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    column-gap: 0.75rem;
    align-items: start;
    padding-block: 0.25rem 0.6rem;
    line-height: 1.1;
  }

  .pod-episodes-strip-track {
    position: absolute;
    left: 0;
    right: 0;
    top: calc(0.25rem + var(--strip-name) + var(--strip-gap) + var(--strip-dot) / 2);
    height: 2px;
    opacity: 0.7;
    transform: translateY(-50%);
    /* Runs in from the stops behind and on past the next one. */
    background: linear-gradient(90deg, rgba(255, 99, 25, 0), #ff6319 18%, #ff6319 88%, rgba(255, 99, 25, 0));
  }

  .pod-episodes-strip-stop {
    position: relative;
    display: grid;
    grid-template-rows: var(--strip-name) var(--strip-dot);
    justify-items: center;
    row-gap: var(--strip-gap);
    min-width: 0;
    text-align: center;
  }
  .pod-episodes-strip-stop.is-current {
    grid-column: 2;
  }
  .pod-episodes-strip-stop.is-next {
    grid-column: 3;
    justify-self: end;
    max-width: 100%;
  }

  .pod-episodes-strip-name {
    max-width: 100%;
    height: var(--strip-name);
    line-height: var(--strip-name);
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
    font-weight: 700;
    font-size: 0.9rem;
    color: var(--pod-text);
  }
  /* The next stop stays quiet next to the one in view. */
  .is-next .pod-episodes-strip-name {
    font-weight: 600;
    font-size: 0.78rem;
    color: var(--pod-text-muted);
  }

  .pod-episodes-strip .pod-episodes-stop {
    box-sizing: border-box;
    width: var(--strip-dot);
    height: var(--strip-dot);
    margin: 0;
    border-width: 2px;
  }
  .is-current .pod-episodes-stop {
    background: #ff6319;
  }

  /* Read out, not shown: the hollow ring and the quieter name already say
     "next", and a visible label either took a row of its own or, inline,
     crowded the two names and truncated the next one on a phone. */
  .pod-episodes-strip-label {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
}

@media (max-width: 40rem) {
  .pod-episodes-search {
    flex: 1;
  }
}

@media (max-width: 60rem) {
  .pod-episodes-body {
    padding-block: 0 1.5rem;
    /* The screen as it is now, address bar or not (see Station.vue). */
    min-height: calc(100dvh - var(--pod-bar-h, 4.5rem));
  }
  /* Each station (and the hint) is as wide as its height-capped frame, centred.
     The cap leaves room under the frame for the copy: on a phone just the
     date and a headline of up to three lines with the play and share
     buttons beside it (no description), so the frame can take the column's
     full width. */
  .pod-episodes-stations {
    gap: 0;
    align-items: center;
    --pod-station-copy-h: 10.5rem;
    --pod-station-w: min(100%, max(11.8rem, calc((100svh - var(--pod-bar-h, 4.5rem) - var(--pod-station-copy-h, 15.75rem)) * 488 / 620)));
  }
  .pod-episodes-stations > * {
    width: var(--pod-station-w);
  }
}

/* Phones: full width; the frame nearly fills it anyway. */
@media (max-width: 40rem) {
  .pod-episodes-stations {
    --pod-station-w: 100%;
  }
}

@media (max-width: 32rem) {
  .pod-episodes-back span:last-child {
    display: none;
  }
  .pod-episodes-search {
    flex: 1;
  }
}
</style>

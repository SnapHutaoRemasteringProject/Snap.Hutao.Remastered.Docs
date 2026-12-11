<script setup lang="ts">
import { computed } from "vue";
import { useRoute } from "vitepress";

type LocaleKey = "zh" | "tw" | "en" | "jp" | "ru" | "id";

const labels: Record<LocaleKey, string> = {
  zh: "感谢以下赞助商：",
  tw: "感謝以下贊助商：",
  en: "Thanks to our sponsors:",
  jp: "スポンサー各社に感謝します：",
  ru: "Благодарим наших спонсоров:",
  id: "Terima kasih kepada sponsor kami:",
};

const sponsors = [
  { name: "Sentry", icon: "/svg/sentry-icon.svg", url: "https://sentry.io/" },
  {
    name: "Crowdin",
    icon: "/svg/crowdin-icon.svg",
    url: "https://crowdin.com/",
  },
  {
    name: "Netlify",
    icon: "/svg/netlify-icon.svg",
    url: "https://www.netlify.com/",
  },
  {
    name: "SignPath",
    icon: "/svg/signpath-icon.png",
    url: "https://signpath.io/",
  },
  {
    name: "Greptile",
    icon: "/svg/greptile-icon.svg",
    url: "https://www.greptile.com/",
  },
];

const route = useRoute();

const locale = computed<LocaleKey>(() => {
  const segment = route.path.split("/").filter(Boolean)[0];
  return (segment && segment in labels ? segment : "en") as LocaleKey;
});

const label = computed(() => labels[locale.value]);
</script>

<template>
  <div class="hero-sponsors">
    <span class="hero-sponsors-label">{{ label }}</span>
    <div class="hero-sponsors-list">
      <a
        v-for="sponsor in sponsors"
        :key="sponsor.name"
        :href="sponsor.url"
        :title="sponsor.name"
        target="_blank"
        rel="sponsored noopener"
        class="hero-sponsor"
      >
        <img :src="sponsor.icon" :alt="sponsor.name" />
      </a>
    </div>
  </div>
</template>

<style scoped>
.hero-sponsors {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 12px;
  margin-top: 24px;
}

.hero-sponsors-label {
  font-size: 13px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

.hero-sponsors-list {
  display: flex;
  align-items: center;
  gap: 8px;
}

.hero-sponsor {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border: 1px solid rgba(0, 0, 0, 0.08);
  border-radius: 8px;
  background-color: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.hero-sponsor:hover {
  transform: translateY(-2px);
  border-color: var(--vp-c-brand-1);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.hero-sponsor img {
  width: 20px;
  height: 20px;
  object-fit: contain;
  pointer-events: none;
}
</style>

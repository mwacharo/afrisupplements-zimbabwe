<script setup>
import { computed } from "vue";
import {
  ArrowRight,
  Leaf,
  Wallet,
  Truck,
  PackageCheck,
  ShieldCheck,
  BookOpen,
} from "lucide-vue-next";

const product = {
  name: "Strong Man Herbal Syrup",
  price: 35,
  currency: "USD",
  deliveryFee: 6,
  image: "/images/strongmanredirect.png",
  url: "https://afrisupplements.storeep.com/products/strongman-power-syrup-unleash-the-giant-within",
};
const price = computed(() => `US$${product.price}`);
const deliveryTotal = computed(
  () => `US$${product.price + product.deliveryFee}`,
);
const destination = computed(() => {
  const url = new URL(product.url);
  if (typeof window !== "undefined") {
    const params = new URLSearchParams(window.location.search);
    for (const key of [
      "fbclid",
      "ttclid",
      "utm_source",
      "utm_medium",
      "utm_campaign",
      "utm_content",
      "utm_term",
      "utm_id",
    ]) {
      if (params.has(key)) url.searchParams.set(key, params.get(key));
    }
  }
  return url.toString();
});
// Track outbound clicks independently on both advertising platforms.
function trackClick(placement) {
  if (typeof window === "undefined") return;

  const details = {
    cta_placement: placement,
  };

  // Meta Pixel (Facebook and Instagram)
  try {
    if (typeof window.fbq === "function") {
      window.fbq("trackCustom", "ProductDetailsClick", details);
    }
  } catch (error) {
    console.debug("Meta tracking unavailable", error);
  }

  // TikTok Pixel
  try {
    if (typeof window.ttq?.track === "function") {
      window.ttq.track("ClickButton", {
        ...details,
        description: placement,
      });
    }
  } catch (error) {
    console.debug("TikTok tracking unavailable", error);
  }
}
const benefits = [
  {
    icon: Wallet,
    title: "Pickup stations",
    text: "Collect in Harare or Bulawayo.",
  },
  {
    icon: Truck,
    title: "US$6 delivery",
    text: "Other locations require advance payment.",
  },
  {
    icon: PackageCheck,
    title: "Discreet packaging",
    text: "Packed with privacy in mind.",
  },
];
const faqs = [
  {
    q: "What is Strong Man Herbal Syrup?",
    a: "A herbal wellness product for adults. Visit the product page to review its ingredients, intended use and precautions.",
  },
  {
    q: "Do I need to pay upfront?",
    a: "For delivery outside Harare and Bulawayo, advance payment is required, including the US$6 delivery fee. Our team will confirm payment arrangements for pickup orders.",
  },
  {
    q: "Where can I collect my order?",
    a: "Pickup stations are available in Harare and Bulawayo. Our team will confirm the pickup details.",
  },
  {
    q: "Can I order from other parts of Zimbabwe?",
    a: "Yes. Delivery costs US$6, bringing the total to US$41 for one bottle. Advance payment is required before dispatch.",
  },
  {
    q: "What happens after I place an order?",
    a: "Our team will call you to confirm your order and arrange pickup or delivery. Please provide a reachable phone number.",
  },
  {
    q: "Does clicking Learn More place an order?",
    a: "No. It opens the product page where you can review details before deciding whether to order.",
  },
];
</script>

<template>
  <div class="min-h-screen bg-[#f8f7f0] text-[#10291e] pb-28 md:pb-0">
    <div
      class="bg-[#10291e] px-4 py-2 text-center text-xs font-semibold text-white"
    >
      🇿🇼 Zimbabwe · Harare & Bulawayo pickup · US$6 delivery elsewhere
    </div>

    <header
      class="mx-auto flex max-w-6xl items-center justify-between px-5 py-4"
    >
      <div class="flex items-center gap-2">
        <Leaf class="h-7 w-7 text-green-700" /><span class="text-xl font-black"
          >Afri<span class="text-green-700">Supplements</span></span
        >
      </div>
      <a
        :href="destination"
        @click="trackClick('header')"
        class="hidden items-center gap-2 font-bold md:flex"
        >Learn More <ArrowRight class="h-4 w-4"
      /></a>
    </header>
    <main>
      <section class="hero overflow-hidden text-white">
        <div
          class="mx-auto grid max-w-6xl items-center gap-5 px-5 py-8 md:grid-cols-2 md:gap-12 md:py-16"
        >
          <div class="text-center md:text-left">
            <span
              class="sticker inline-block rounded-lg bg-[#fff0ad] px-4 py-2 text-xs font-black tracking-wide text-[#183b29]"
              >✨ DISCOVER WHAT'S INSIDE</span
            >
            <h1
              class="mt-5 text-4xl font-black leading-tight tracking-tight sm:text-5xl lg:text-6xl"
            >
              Discover Strong Man
              <span class="block text-[#f3d17b]">Herbal Syrup</span>
            </h1>
            <p class="mt-4 text-sm leading-relaxed text-green-50/90 sm:text-lg">
              Discover the herbal formula, ingredients and recommended usage.
              Available in Zimbabwe.
            </p>
            <div
              class="mt-4 flex items-center justify-center gap-3 md:justify-start"
            >
              <span class="text-3xl font-black">{{ price }}</span
              ><span class="rounded-full bg-white/10 px-3 py-1 text-xs"
                >Pickup available</span
              >
            </div>
            <div class="hidden md:block">
              <div class="pointer mt-4 text-center text-3xl" aria-hidden="true">
                👇
              </div>
              <a
                :href="destination"
                @click="trackClick('hero_desktop')"
                class="cta mt-2"
                ><span aria-hidden="true">🔥</span> Explore Full Product Details
                <ArrowRight class="h-5 w-5 shrink-0"
              /></a>
              <p class="mt-3 text-center text-xs text-green-100">
                View full details · Our team calls to confirm orders
              </p>
            </div>
          </div>
          <div class="relative mx-auto w-full max-w-md">
            <a
              :href="destination"
              @click="trackClick('product_image')"
              class="block rounded-3xl bg-white/10 p-3 ring-1 ring-white/20"
              aria-label="View Strong Man product details"
            >
              <img
                :src="product.image"
                :alt="product.name"
                fetchpriority="high"
                class="mx-auto h-56 w-full rounded-2xl object-contain sm:h-80 md:h-[420px]"
              />
            </a>
            <span
              class="float-note pointer-events-none absolute -right-1 top-3 rounded-lg bg-[#ffe29a] px-3 py-2 text-xs font-black text-[#10291e] shadow-lg"
              >👀 Take a closer look!</span
            >
            <span
              class="absolute -bottom-2 left-2 -rotate-3 rounded-lg bg-white px-3 py-2 text-xs font-bold text-green-900 shadow-lg"
              >📍 Harare & Bulawayo</span
            >
          </div>
          <div class="md:hidden">
            <div class="pointer text-center text-3xl" aria-hidden="true">
              👇
            </div>
            <a
              :href="destination"
              @click="trackClick('hero_mobile')"
              class="cta mt-2"
              ><span aria-hidden="true">🔥</span> Explore Full Product Details
              <ArrowRight class="h-5 w-5 shrink-0"
            /></a>
            <p class="mt-3 text-center text-xs text-green-100">
              View full details · Our team calls to confirm orders
            </p>
          </div>
        </div>
      </section>
      <section
        class="mx-auto grid max-w-6xl grid-cols-3 gap-2 px-3 py-6 sm:gap-4 sm:px-5"
      >
        <div
          v-for="item in benefits"
          :key="item.title"
          class="rounded-2xl bg-white p-3 text-center shadow-sm sm:p-5"
        >
          <component
            :is="item.icon"
            class="mx-auto mb-2 h-7 w-7 text-green-700"
          />
          <h2 class="text-xs font-bold sm:text-base">{{ item.title }}</h2>
          <p class="mt-1 text-[11px] leading-relaxed text-slate-600 sm:text-sm">
            {{ item.text }}
          </p>
        </div>
      </section>
      <section
        class="mx-auto max-w-6xl px-5 py-5"
        aria-labelledby="delivery-heading"
      >
        <h2 id="delivery-heading" class="mb-4 text-center text-2xl font-black">
          Pickup &amp; delivery in Zimbabwe
        </h2>
        <div class="grid gap-3 sm:grid-cols-2">
          <div
            class="rounded-2xl border border-green-900/10 bg-white p-5 shadow-sm"
          >
            <PackageCheck class="mb-2 h-7 w-7 text-green-700" />
            <h3 class="font-black">Harare &amp; Bulawayo pickup</h3>
            <p class="mt-2 text-2xl font-black">{{ price }}</p>
            <p class="mt-2 text-sm text-slate-600">
              Collect from our pickup stations. Our team will confirm collection
              and payment arrangements.
            </p>
          </div>
          <div
            class="rounded-2xl border border-green-900/10 bg-white p-5 shadow-sm"
          >
            <Truck class="mb-2 h-7 w-7 text-green-700" />
            <h3 class="font-black">Delivery to other locations</h3>
            <p class="mt-2 text-2xl font-black">
              {{ deliveryTotal }}
              <span class="text-xs font-medium">total for one bottle</span>
            </p>
            <p class="mt-2 text-sm text-slate-600">
              {{ price }} product + US${{ product.deliveryFee }} delivery.
            </p>
            <p class="mt-2 text-sm font-bold text-green-900">
              Advance payment required before dispatch.
            </p>
          </div>
        </div>
        <div class="mt-4 rounded-xl bg-[#fff0ad] p-4 text-center text-sm">
          <p class="font-black">📞 Expect our confirmation call</p>
          <p class="mt-1">
            After placing your order on our website, our team will call to
            confirm your order and arrange pickup or delivery. Please keep your
            phone available.
          </p>
        </div>
      </section>
      <section class="mx-auto max-w-3xl px-5 py-8 text-center">
        <span
          class="inline-block rotate-2 rounded-lg bg-[#fff0ad] px-4 py-2 text-xs font-black"
          >💡 KNOW BEFORE YOU BUY</span
        >
        <h2 class="mt-4 text-3xl font-black">Curious about Strong Man?</h2>
        <p class="mt-3 text-slate-600">
          Visit the full product page to learn more before making your decision.
        </p>
        <div class="my-6 grid grid-cols-3 gap-2">
          <div
            v-for="item in [
              { icon: Leaf, label: 'Ingredients' },
              { icon: BookOpen, label: 'Usage guide' },
              { icon: ShieldCheck, label: 'Precautions' },
            ]"
            :key="item.label"
            class="rounded-xl bg-white p-4 shadow-sm"
          >
            <component
              :is="item.icon"
              class="mx-auto mb-2 h-6 w-6 text-green-700"
            /><span class="text-xs font-bold sm:text-sm">{{ item.label }}</span>
          </div>
        </div>
        <a
          :href="destination"
          @click="trackClick('details_section')"
          class="cta"
          ><span aria-hidden="true">👉</span> Learn More About Strong Man
          <ArrowRight class="h-5 w-5 shrink-0"
        /></a>
      </section>
      <section class="mx-auto max-w-3xl px-5 py-8">
        <h2 class="mb-5 text-center text-2xl font-black">
          Frequently asked questions
        </h2>
        <details
          v-for="faq in faqs"
          :key="faq.q"
          class="mb-3 rounded-xl border border-green-900/10 bg-white p-4"
        >
          <summary class="cursor-pointer font-semibold">{{ faq.q }}</summary>
          <p class="mt-3 text-sm leading-relaxed text-slate-600">{{ faq.a }}</p>
        </details>
      </section>
      <section class="hero px-5 py-10 text-center text-white">
        <div class="mx-auto max-w-xl">
          <h2 class="text-3xl font-black">Ready to discover more?</h2>
          <p class="mt-3 text-green-100">
            Explore full product details and place your order. Our team will
            call you to confirm.
          </p>
          <div class="pointer my-3 text-3xl" aria-hidden="true">👇</div>
          <a :href="destination" @click="trackClick('final_cta')" class="cta"
            >Explore Full Product Details <ArrowRight class="h-5 w-5 shrink-0"
          /></a>
        </div>
      </section>
    </main>
    <footer class="bg-[#10291e] px-5 py-6 text-center text-xs text-green-100">
      <p class="text-base font-bold text-white">AfriSupplements</p>
      <p class="mx-auto mt-3 max-w-xl">
        Review the product label, ingredients and precautions before use.
        Consult a healthcare professional if you have questions about
        suitability.
      </p>
      <p class="mt-3">© {{ new Date().getFullYear() }} AfriSupplements</p>
    </footer>
    <div
      class="mobile-bar fixed inset-x-0 bottom-0 z-50 border-t border-green-900/10 bg-white px-3 pt-3 shadow-xl md:hidden"
    >
      <div class="flex items-center gap-3">
        <div class="shrink-0">
          <p class="text-lg font-black">{{ price }}</p>
          <p class="text-[10px] text-green-800">Zimbabwe · US$6 delivery</p>
        </div>
        <a
          :href="destination"
          @click="trackClick('sticky_mobile')"
          class="cta sticky-cta flex-1"
          ><span aria-hidden="true">👉</span> Learn More
          <ArrowRight class="h-4 w-4 shrink-0"
        /></a>
      </div>
    </div>
  </div>
</template>

<style scoped>
.hero {
  background: radial-gradient(ellipse at 75% 15%, #315b40, #10291e 75%);
}
.cta {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  min-height: 54px;
  padding: 14px 12px;
  border-radius: 14px;
  background: linear-gradient(110deg, #ffe59c, #e8b849);
  color: #10291e;
  font-weight: 900;
  text-align: center;
  text-decoration: none;
  box-shadow: 0 7px 20px #a67c2930;
  animation: cta-bounce 3.6s ease-in-out 3;
  transition:
    filter 0.2s,
    box-shadow 0.2s;
}
.cta::after {
  content: "";
  position: absolute;
  inset: 0 auto 0 -70%;
  width: 35%;
  background: linear-gradient(90deg, transparent, #ffffff85, transparent);
  transform: skewX(-22deg);
  animation: shine 4s ease-in-out 3;
  pointer-events: none;
}
.cta:hover {
  filter: brightness(1.07);
  box-shadow: 0 8px 25px #a67c2950;
}
.cta:focus-visible {
  outline: 3px solid #397e52;
  outline-offset: 4px;
}
.cta:active {
  animation: none;
  transform: scale(0.98);
}
.sticker {
  transform: rotate(-4deg);
}
.float-note {
  animation: float-note 2.8s ease-in-out 3;
  transform: rotate(5deg);
}
.pointer {
  animation: point 1.5s ease-in-out 6;
}
.sticky-cta {
  font-size: 14px;
  min-height: 48px;
  animation-delay: 0.5s;
}
.mobile-bar {
  padding-bottom: calc(12px + env(safe-area-inset-bottom, 0px));
}
@keyframes cta-bounce {
  0%,
  60%,
  100% {
    transform: translateY(0);
  }
  15% {
    transform: translateY(-6px);
  }
  30% {
    transform: translateY(0);
  }
  43% {
    transform: translateY(-3px);
  }
}
@keyframes shine {
  0%,
  60% {
    left: -70%;
  }
  100% {
    left: 135%;
  }
}
@keyframes point {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(6px);
  }
}
@keyframes float-note {
  0%,
  100% {
    transform: translateY(0) rotate(5deg);
  }
  50% {
    transform: translateY(-5px) rotate(2deg);
  }
}
@media (prefers-reduced-motion: reduce) {
  .cta,
  .cta::after,
  .pointer,
  .float-note {
    animation: none;
    transition: none;
  }
}
</style>

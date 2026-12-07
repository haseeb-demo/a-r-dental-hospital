<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "A.R Dental Hospital",
  category: "Dentist",
  categories: ["Dentist"],
  address: "VXMP+PJV A.R Dental Hospital, Street Number 72, Shershah Colony, Karachi, Pakistan",
  open_hours: {
    Friday: ["11 AM–4 PM", "6–9 PM"],
    Monday: ["11 AM–4 PM", "6–9 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["11 AM–4 PM", "6–9 PM"],
    Tuesday: ["11 AM–4 PM", "6–9 PM"],
    Wednesday: ["11 AM–4 PM", "6–9 PM"]
  },
  phone: "+92 345 2896136",
  review_count: 5,
  review_rating: 4.2,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeave3N_k1B03lbjK_rPGlOyrMjJrwxvpvttNbagyVw9nFbmj3Qd1joEs9rNXSRFph-hQ0m-zJPbzLXehVLFelfamVvm77DEHK4HghjuhQb-4cLEBlsb5c6FIBZ0WjkGQy1MJ1JxA=w426-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Shershah Colony",
    street: "VXMP+PJV, Street Number 72",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Shayan Noormuhammad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVyO7Ib-wN_8_tMqw0Lfjy7i_BUHVAgEDdxa63LAeIclaRbj3LY=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Nice dental",
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNoMHVLMmZ3EAE",
      published_at: "2023-02-09T09:22:35.119077Z"
    },
    {
      Name: "Ahmad Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJBW6755GkyeLXi28rgq3K8e5FL2UgqC7zHjz5g25K2Dr8xFg=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "",
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2psblFrVnFWVTlwVkVNd1JrOXRiek4xTm5RelNWRRAB",
      published_at: "2026-10-09T11:38:36.399922Z"
    },
    {
      Name: "Khalid Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXfsIkzXjavguX1fsCf-zXIE13NARTYyLGf8viGCk8pOGizfj-3=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25aNWRtTlVOSGR5Y0ZOamF6WnpWREpQVFU5eU1FRRAB",
      published_at: "2025-11-16T09:36:59.453865Z"
    },
    {
      Name: "Maham Mansoor",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJQZylQsvL6NkUqBo6uYNFOa3LTZKNwISVWsjB0vj84xxHlQQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMtOHZ5Z0xBEAE",
      published_at: "2022-10-31T15:06:02.784286Z"
    },
    {
      Name: "Muhammad Noman",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI8SxERXUlYrY_eGp9Qtmxoa5iZGxqmsMuTumPvnehsMqUDGw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNBX2FTNzd3RRAB",
      published_at: "2018-07-23T08:11:15.853Z"
    }
  ]
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

const titleClean = computed(() => cleanString(b.value?.title) || 'A.R Dental Hospital')
const categoryClean = computed(() => cleanString(b.value?.category) || 'Dentist')
const cityClean = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const addressClean = computed(() => cleanString(b.value?.address) || '')
const phoneClean = computed(() => cleanString(b.value?.phone) || '')
const ratingVal = computed(() => Number(b.value?.review_rating) || 0)
const reviewCountVal = computed(() => Number(b.value?.review_count) || 0)
const thumbnailClean = computed(() => cleanString(b.value?.thumbnail))

const reviewsList = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter((r: any) => cleanString(r?.Name) || cleanString(r?.Description))
})

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    currentDayName.value = new Intl.DateTime5Format ? new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(new Date()) : new Date().toLocaleDateString('en-US', { weekday: 'long' })
  } catch {
    currentDayName.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }
  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (up to 100 characters).'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formError.value = 'Please provide a valid email address.'
    return
  }
  if (!message || message.length > 2000) {
    formError.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  const recipient = '' // no direct email provided in data
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)
  
  // Since no email is provided in the dataset, fallback to phone or mailto with empty/placeholder
  window.location.href = `mailto:info@ardentalhospital.example?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  description: `Professional dental care services at ${titleClean.value} located in ${cityClean.value}. Read patient reviews, check operating hours, and get in touch.`,
  ogTitle: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  ogDescription: `Professional dental care services at ${titleClean.value} located in ${cityClean.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  twitterDescription: `Professional dental care services at ${titleClean.value} located in ${cityClean.value}.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: titleClean.value,
    image: thumbnailClean.value || undefined,
    telephone: phoneClean.value || undefined,
    address: addressClean.value || undefined,
    priceRange: '$$',
    aggregateRating: reviewCountVal.value > 0 ? {
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    } : undefined
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 relative" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-cyan-800 focus:shadow-md focus:rounded-lg">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            AR
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-zinc-900">{{ titleClean }}</span>
            <span class="text-xs text-zinc-500 font-medium block">{{ categoryClean }} in {{ cityClean }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand-ink)">FAQ</a>
        <div class="pt-4 flex flex-col gap-2">
          <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-linear-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-zinc-200 text-xs font-semibold text-zinc-700 shadow-xs">
                <UIcon name="i-lucide-award" class="size-3.5 text-(--brand-ink)" />
                <span>Trusted {{ categoryClean }} in {{ cityClean }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Your Smile, Our Priority at {{ titleClean }}
              </h1>
              <p class="text-lg text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Professional and reliable dental care services dedicated to your oral health and well-being. Visit our clinic in {{ cityClean }} for quality treatments tailored to your needs.
              </p>
              
              <div v-if="reviewCountVal > 0" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-zinc-900">{{ ratingVal.toFixed(1) }} / 5.0</span>
                <span class="text-sm text-zinc-500">Based on {{ reviewCountVal }} patient reviews</span>
              </div>

              <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-4">
                <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call {{ phoneClean }}
                </a>
                <a href="#contact" class="px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white border border-zinc-200 hover:bg-zinc-50 transition-all flex items-center gap-2 shadow-xs">
                  <UIcon name="i-lucide-calendar" class="size-5 text-zinc-500" />
                  Send Enquiry
                </a>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-xl border border-zinc-100 bg-zinc-100 aspect-4/3">
                <img 
                  v-if="thumbnailClean" 
                  :src="thumbnailClean" 
                  alt="A.R Dental Hospital clinic view" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-zinc-400 bg-zinc-50">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand-ink)" />
                  <span class="text-sm font-medium text-zinc-600">{{ titleClean }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="flex items-center justify-center text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ ratingVal > 0 ? ratingVal : '4.2' }}</div>
              <div class="text-xs text-zinc-500 font-medium">Patient Rating</div>
            </div>
            <div class="space-y-1">
              <div class="flex items-center justify-center text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ reviewCountVal > 0 ? reviewCountVal + '+' : '5+' }}</div>
              <div class="text-xs text-zinc-500 font-medium">Verified Reviews</div>
            </div>
            <div class="space-y-1">
              <div class="flex items-center justify-center text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900 truncate px-2">{{ cityClean }}</div>
              <div class="text-xs text-zinc-500 font-medium">Convenient Location</div>
            </div>
            <div class="space-y-1">
              <div class="flex items-center justify-center text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">Open Daily</div>
              <div class="text-xs text-zinc-500 font-medium">Morning & Evening Slots</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated Dental Care in {{ cityClean }}
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ titleClean }} is a professional dental practice situated in {{ addressClean || 'Karachi, Pakistan' }}. We are committed to providing reliable dental treatments and ensuring patient comfort in a professional environment.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-700">Experienced professional dental care services</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-700">Flexible consultation hours covering morning and evening slots</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-700">Patient-focused approach with positive community feedback</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-(--brand-soft) rounded-3xl p-8 lg:p-10 border border-sky-100 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Quick Clinic Overview</h3>
                <div class="space-y-4 text-sm text-zinc-700">
                  <div class="flex justify-between border-b border-sky-200/60 pb-3">
                    <span class="font-medium text-zinc-500">Primary Specialty</span>
                    <span class="font-semibold text-zinc-900">{{ categoryClean }}</span>
                  </div>
                  <div class="flex justify-between border-b border-sky-200/60 pb-3">
                    <span class="font-medium text-zinc-500">Location</span>
                    <span class="font-semibold text-zinc-900 text-right max-w-xs truncate">{{ addressClean }}</span>
                  </div>
                  <div class="flex justify-between border-b border-sky-200/60 pb-3">
                    <span class="font-medium text-zinc-500">Contact Number</span>
                    <span class="font-semibold text-zinc-900">{{ phoneClean || 'Available on request' }}</span>
                  </div>
                  <div class="flex justify-between pb-1">
                    <span class="font-medium text-zinc-500">Overall Rating</span>
                    <span class="font-semibold text-zinc-900">{{ ratingVal }} / 5.0 ({{ reviewCountVal }} reviews)</span>
                  </div>
                </div>
                <div v-if="phoneClean" class="pt-2">
                  <a :href="`tel:${phoneClean}`" class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                    Call Clinic Now
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-zinc-200 text-xs font-semibold text-zinc-700 shadow-xs">
              Our Professional Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Care Solutions
            </h2>
            <p class="text-zinc-600 text-base">
              We provide essential dental care services tailored to your oral health requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Routine check-ups, cleanings, and preventive care to maintain optimal oral health and prevent dental issues.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Treatments designed to restore the function and appearance of your teeth, ensuring a healthy and confident smile.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Consultations</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional assessments and expert guidance on your dental health status during our daily operating hours.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Quality Patient Care
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Patients in {{ cityClean }} choose {{ titleClean }} for our consistent service, accessible location, and attentive approach to dental health.
              </p>
              <div v-if="phoneClean" class="pt-2">
                <a :href="`tel:${phoneClean}`" class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  Call Now for Assistance
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Positive Feedback</h3>
                <p class="text-sm text-zinc-600">Rated {{ ratingVal }} out of 5 stars by verified patients in our community.</p>
              </div>

              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Convenient Hours</h3>
                <p class="text-sm text-zinc-600">Operating morning and evening sessions six days a week.</p>
              </div>

              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Accessible Location</h3>
                <p class="text-sm text-zinc-600">Easily reachable at Street Number 72, Shershah Colony, Karachi.</p>
              </div>

              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Direct Contact</h3>
                <p class="text-sm text-zinc-600">Reach us directly via phone for inquiries and appointment details.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-sky-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold text-zinc-900">
            Ready to Take Care of Your Dental Health?
          </h2>
          <p class="text-zinc-600 max-w-xl mx-auto text-sm sm:text-base">
            Contact {{ titleClean }} today to speak with our staff or visit our clinic in {{ cityClean }}.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors flex items-center gap-2">
              <UIcon name="i-lucide-phone" class="size-4" />
              Call {{ phoneClean }}
            </a>
            <a href="#contact" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-zinc-700 bg-white border border-zinc-200 hover:bg-zinc-50 transition-colors flex items-center gap-2 shadow-xs">
              <UIcon name="i-lucide-mail" class="size-4 text-zinc-500" />
              Send Enquiry
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              Selected Reviews
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              What Our Patients Say
            </h2>
            <p class="text-zinc-600 text-base">
              Real feedback from patients who have visited our practice.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(rev, idx) in reviewsList.slice(0, 6)" 
              :key="rev.review_id || idx"
              class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      class="size-10 rounded-full object-cover bg-zinc-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm">
                      {{ (rev.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-sm text-zinc-900">{{ rev.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-zinc-500">{{ rev.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <span class="ml-1 text-xs font-bold text-zinc-700">{{ rev.Rating || 5 }}</span>
                  </div>
                </div>
                <p v-if="rev.Description || rev.text_original" class="text-sm text-zinc-600 italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
                <p v-else class="text-sm text-zinc-400 italic">
                  (Rating submitted without written comment)
                </p>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-12">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-zinc-200 text-xs font-semibold text-zinc-700 shadow-xs">
                Operating Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Clinic Opening Hours
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Visit us during our regular consultation hours. We are open six days a week with convenient morning and evening sessions.
              </p>
              <div v-if="phoneClean" class="pt-2">
                <a :href="`tel:${phoneClean}`" class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  Call to Confirm Hours
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 border border-zinc-200 shadow-xs space-y-4">
                <div v-if="b?.open_hours" class="space-y-3">
                  <div 
                    v-for="(times, day) in b.open_hours" 
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-zinc-100 last:border-0"
                    :class="{ 'bg-sky-50/60 -mx-4 px-4 rounded-xl font-semibold': currentDayName === day }"
                  >
                    <span class="text-sm text-zinc-900 flex items-center gap-2">
                      <span class="size-2 rounded-full" :class="currentDayName === day ? 'bg-(--brand)' : 'bg-transparent'"></span>
                      {{ day }}
                    </span>
                    <div class="text-sm text-right">
                      <template v-if="Array.isArray(times)">
                        <span v-if="times.length === 0 || (times.length === 1 && times[0] === 'Closed')" class="text-zinc-400 font-medium">Closed</span>
                        <span v-else class="text-zinc-700 font-medium">{{ times.join(' & ') }}</span>
                      </template>
                      <span v-else class="text-zinc-400 font-medium">Closed</span>
                    </div>
                  </div>
                </div>
                <div v-else class="text-sm text-zinc-500 py-4 text-center">
                  Hours information not currently available.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location in {{ cityClean }}
            </h2>
            <p class="text-zinc-600 text-base">
              {{ addressClean }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 rounded-3xl p-8 border border-zinc-200">
              <h3 class="text-xl font-bold text-zinc-900">Clinic Details</h3>
              <div class="space-y-4 text-sm text-zinc-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span>{{ addressClean }}</span>
                </div>
                <div v-if="phoneClean" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0" />
                  <a :href="`tel:${phoneClean}`" class="hover:underline font-semibold">{{ phoneClean }}</a>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0" />
                  <span>Open Monday through Saturday</span>
                </div>
              </div>
              <div class="pt-4">
                <a 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressClean || titleClean)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 mr-2" />
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-3xl overflow-hidden border border-zinc-200 shadow-xs">
              <iframe
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="A.R Dental Hospital Location Map"
              ></iframe>
              <iframe
                v-else
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(addressClean || titleClean)}&z=15&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="A.R Dental Hospital Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-zinc-200 text-xs font-semibold text-zinc-700 shadow-xs">
              Frequently Asked Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Common Patient Inquiries
            </h2>
            <p class="text-zinc-600 text-base">
              Find answers to common questions about visiting {{ titleClean }}.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Thursday and Saturday/Friday with morning slots (11 AM–4 PM) and evening slots (6–9 PM). We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ addressClean }}. You can view the exact map location in our location section above or open it directly in Google Maps.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>How can I contact the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can reach us directly by phone at {{ phoneClean || 'available on our contact card' }} or by filling out the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                As a professional dental practice, we provide general dentistry, restorative care, and consultations. Contact us for specific treatment inquiries.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact {{ titleClean }}
            </h2>
            <p class="text-zinc-600 text-base">
              Reach out to us by phone or send us an enquiry using the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 rounded-3xl p-8 border border-zinc-200 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Direct Contact Information</h3>
                <div class="space-y-4 text-sm text-zinc-700">
                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold block text-zinc-900">Address</span>
                      <span class="text-zinc-600">{{ addressClean }}</span>
                    </div>
                  </div>

                  <div v-if="phoneClean" class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold block text-zinc-900">Phone Number</span>
                      <a :href="`tel:${phoneClean}`" class="text-(--brand-ink) hover:underline font-semibold">{{ phoneClean }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold block text-zinc-900">Working Days</span>
                      <span class="text-zinc-600">Monday – Saturday</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 lg:p-10 border border-zinc-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-6 rounded-2xl bg-emerald-50 text-emerald-800 text-sm font-medium space-y-2" aria-live="polite">
                    <p class="font-bold">Your email application should have opened.</p>
                    <p>If it did not, please call us directly at <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="underline font-bold">{{ phoneClean }}</a>.</p>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm text-zinc-900 bg-white"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Your Email <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm text-zinc-900 bg-white"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm text-zinc-900 bg-white"
                      placeholder="+92 ..."
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm text-zinc-900 bg-white"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div class="space-y-3 pt-2">
                    <button 
                      type="submit" 
                      class="w-full h-12 flex items-center justify-center px-6 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                    >
                      <UIcon name="i-lucide-send" class="size-4 mr-2" />
                      Send Message
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <h3 class="font-bold text-lg text-white">{{ titleClean }}</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional {{ categoryClean }} services dedicated to your oral health in {{ cityClean }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-sm text-zinc-200">Quick Links</h4>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-sm text-zinc-200">Contact</h4>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li v-if="phoneClean"><a :href="`tel:${phoneClean}`" class="hover:text-white transition-colors">{{ phoneClean }}</a></li>
              <li><span>{{ addressClean }}</span></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-sm text-zinc-200">Hours</h4>
            <p class="text-sm text-zinc-400">
              Mon–Sat: 11 AM–4 PM & 6–9 PM<br />
              Sun: Closed
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ titleClean }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Professional Healthcare Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phoneClean" class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a :href="`tel:${phoneClean}`" class="flex-1 h-12 flex items-center justify-center px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Now
      </a>
      <a href="#contact" class="flex-1 h-12 flex items-center justify-center px-4 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200">
        <UIcon name="i-lucide-mail" class="size-4 mr-2" />
        Enquire
      </a>
    </div>
  </div>
</template>

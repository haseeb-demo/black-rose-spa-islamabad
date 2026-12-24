<script setup lang="ts">
/**
 * Black Rose Spa Islamabad - Production Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Mapping & Normalization ---
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data?.title) || 'Black Rose Spa Islamabad',
    category: cleanString(data?.category) || 'Massage Spa',
    categories: safeArray(data?.categories),
    description: cleanString(data?.description),
    phone: cleanString(data?.phone),
    website: cleanString(data?.web_site),
    email: safeArray(data?.emails)?.[0] || '',
    address: cleanString(data?.address),
    city: cleanString(data?.complete_address?.city) || 'Islamabad',
    borough: cleanString(data?.complete_address?.borough) || 'F-8 Markaz',
    fullAddress: cleanString(data?.address),
    rating: safeNumber(data?.review_rating) || 4.8,
    reviewCount: safeNumber(data?.review_count) || 9,
    timezone: cleanString(data?.timezone) || 'Asia/Karachi',
    hours: data?.open_hours || {},
    latitude: safeNumber(data?.latitude),
    longitude: safeNumber(data?.longitude || data?.longtitude),
    images: safeArray(data?.images),
    thumbnail: cleanString(data?.thumbnail),
    reviews: deduplicateReviews(safeArray(data?.user_reviews)),
    about: safeArray(data?.about),
    priceRange: cleanString(data?.price_range)
  }
})

// --- Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function deduplicateReviews(reviews: any[]) {
  const seen = new Set()
  return reviews.filter(r => {
    const id = r.review_id || r.Name + r.published_at
    if (seen.has(id)) return false
    seen.add(id)
    return !!(r.Description || r.text_original)
  }).slice(0, 6)
}

// --- SEO & Metadata ---
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDescription = `Experience premium relaxation at ${b.value.title}. Highly rated ${b.value.category} in ${b.value.borough}, ${b.value.city} offering professional massage therapy and a peaceful atmosphere.`

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      addressLocality: b.value.city,
      addressRegion: b.value.borough,
      streetAddress: b.value.address,
      addressCountry: 'PK'
    },
    geo: b.value.latitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    rating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    },
    openingHoursSpecification: Object.entries(b.value.hours).map(([day, times]: [string, any]) => ({
      dayOfWeek: day,
      opens: safeArray(times)?.[0]?.split('–')?.[0] || '00:00',
      closes: safeArray(times)?.[0]?.split('–')?.[1] || '23:59'
    }))
  })
])

// --- Client-side State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Actions ---
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const handleNavClick = () => {
  isMenuOpen.value = false
}

const handleContactSubmit = () => {
  formError.value = ''
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const recipient = b.value.email || 'info@blackrosespa.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Dynamic Styling ---
const brandStyles = {
  '--brand': '#c08497',
  '--brand-dark': '#a06a7b',
  '--brand-soft': '#fdf4f5',
  '--brand-ink': '#5e3b44',
}

// --- Images ---
const heroImage = "https://images.unsplash.com/photo-1544161515-436cefb1c135?q=80&w=2070&auto=format&fit=crop"
const galleryImages = computed(() => {
  const imgs = b.value.images.length > 0 ? b.value.images : [
    "https://images.unsplash.com/photo-1600334129128-685c5582fd35?q=80&w=2070&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1519823551278-64ac92734fb1?q=80&w=1974&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1515377905703-c4788e51af15?q=80&w=2070&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1596178065887-113861d8d9f5?q=80&w=2070&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1540555700478-4be289fbecee?q=80&w=2070&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1531233076846-07736112217c?q=80&w=1974&auto=format&fit=crop"
  ]
  return imgs.slice(0, 6)
})

const services = [
  {
    title: 'Therapeutic Massage',
    description: 'Expertly delivered sessions focused on relieving deep muscle tension and improving circulation using professional techniques.',
    icon: 'i-lucide-hand'
  },
  {
    title: 'Relaxation Therapy',
    description: 'A peaceful environment designed for mental and physical decompression, perfect for unwinding after a long day in the city.',
    icon: 'i-lucide-leaf'
  },
  {
    title: 'Aromatherapy Sessions',
    description: 'Enhance your experience with curated essential oils that promote healing, calmness, and overall well-being.',
    icon: 'i-lucide-wind'
  },
  {
    title: 'Premium Wellness Care',
    description: 'Our professional staff ensures a clean, welcoming, and high-quality service tailored to your specific needs.',
    icon: 'i-lucide-sparkles'
  }
]
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo/Brand -->
          <div class="flex items-center">
            <a href="#" class="text-xl md:text-2xl font-serif font-bold text-(--brand-ink) tracking-tight">
              Black Rose <span class="text-gray-400 font-light">Spa</span>
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#gallery" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Gallery</a>
            <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
              Book Now
            </a>
          </nav>

          <!-- Mobile Menu Toggle -->
          <div class="md:hidden">
            <button 
              @click="toggleMenu"
              class="p-2 text-gray-600 hover:text-(--brand-ink) focus:outline-hidden"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a href="#about" @click="handleNavClick" class="block px-3 py-3 text-base font-medium text-gray-700 hover:bg-(--brand-soft) rounded-lg">About</a>
            <a href="#services" @click="handleNavClick" class="block px-3 py-3 text-base font-medium text-gray-700 hover:bg-(--brand-soft) rounded-lg">Services</a>
            <a href="#gallery" @click="handleNavClick" class="block px-3 py-3 text-base font-medium text-gray-700 hover:bg-(--brand-soft) rounded-lg">Gallery</a>
            <a href="#reviews" @click="handleNavClick" class="block px-3 py-3 text-base font-medium text-gray-700 hover:bg-(--brand-soft) rounded-lg">Reviews</a>
            <a href="#contact" @click="handleNavClick" class="block px-3 py-3 text-base font-semibold text-(--brand-ink) bg-(--brand-soft) rounded-lg">Contact & Booking</a>
          </div>
        </div>
      </transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Relaxing spa environment" 
            class="w-full h-full object-cover"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-black/70 via-black/40 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
          <div class="max-w-2xl text-white">
            <UBadge variant="subtle" class="mb-6 bg-white/20 text-white backdrop-blur-md border-none px-4 py-1.5 rounded-full text-xs font-bold uppercase tracking-widest">
              {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold mb-6 text-balance leading-[1.1]">
              {{ b.title }}
            </h1>
            <p class="text-xl md:text-2xl text-gray-200 mb-10 text-pretty leading-relaxed">
              Discover a sanctuary of peace in {{ b.city }}. Professional massage therapy and premium wellness services designed for your ultimate relaxation.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full font-bold text-center transition-all transform hover:scale-105 shadow-lg flex items-center justify-center gap-2">
                <UIcon name="i-lucide-calendar-check" class="size-5" />
                Book Appointment
              </a>
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="bg-white/10 hover:bg-white/20 backdrop-blur-md text-white border border-white/30 px-8 py-4 rounded-full font-bold text-center transition-all flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                Call {{ b.phone }}
              </a>
            </div>

            <!-- Social Proof -->
            <div v-if="b.rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(b.rating) ? 'opacity-30' : ''" />
              </div>
              <span class="text-sm font-medium">
                <strong class="text-lg">{{ b.rating }}</strong>/5 based on {{ b.reviewCount }} guest reviews
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-(--brand-soft) py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-xs uppercase tracking-widest text-gray-500 mb-1">Location</p>
              <p class="font-bold text-(--brand-ink)">{{ b.borough }}, {{ b.city }}</p>
            </div>
            <div class="text-center">
              <p class="text-xs uppercase tracking-widest text-gray-500 mb-1">Atmosphere</p>
              <p class="font-bold text-(--brand-ink)">Peaceful & Clean</p>
            </div>
            <div class="text-center">
              <p class="text-xs uppercase tracking-widest text-gray-500 mb-1">Staff</p>
              <p class="font-bold text-(--brand-ink)">Highly Professional</p>
            </div>
            <div class="text-center">
              <p class="text-xs uppercase tracking-widest text-gray-500 mb-1">Status</p>
              <p v-if="todayDay && b.hours[todayDay]" class="font-bold text-green-600">
                Open Today: {{ b.hours[todayDay][0] }}
              </p>
              <p v-else class="font-bold text-gray-600">Check Hours Below</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative group">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl transform -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <img 
                src="https://images.unsplash.com/photo-1540555700478-4be289fbecee?q=80&w=2070&auto=format&fit=crop" 
                alt="Spa Interior" 
                class="relative rounded-xl shadow-2xl object-cover aspect-4/3 w-full"
                loading="lazy"
              />
            </div>
            <div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Our Sanctuary</h2>
              <h3 class="text-3xl md:text-5xl font-serif font-bold text-(--brand-ink) mb-6 leading-tight">
                A Premium Wellness Experience in the Heart of Islamabad
              </h3>
              <div class="space-y-6 text-gray-600 text-lg leading-relaxed">
                <p v-if="b.description">
                  {{ b.description }}
                </p>
                <p v-else>
                  At {{ b.title }}, we provide an absolutely wonderful experience where the service is exceptional and the atmosphere is consistently peaceful, relaxing, and welcoming. Our staff is highly professional, friendly, and attentive, ensuring every detail of your visit is perfect.
                </p>
                <p>
                  Specializing in refreshing massage therapy, we pride ourselves on maintaining a well-organized, clean, and professionally managed facility. We are dedicated to providing premium services that exceed expectations, making us a top choice for wellness in {{ b.city }}.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-gray-800">Clean & Comfortable Rooms</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-gray-800">Professional Therapists</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-gray-800">Premium Massage Oils</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-gray-800">Relaxing Ambience</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">What We Offer</h2>
            <h3 class="text-4xl md:text-5xl font-serif font-bold text-(--brand-ink) mb-6">Tailored Wellness Services</h3>
            <p class="text-lg text-gray-600">
              Each session at {{ b.title }} is crafted to address your unique needs, whether you're seeking relief from physical strain or a moment of mental clarity.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-gray-100 group"
            >
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h4>
              <p class="text-gray-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Our Space</h2>
              <h3 class="text-3xl md:text-5xl font-serif font-bold text-(--brand-ink)">Step Into Tranquility</h3>
            </div>
            <p class="text-gray-500 font-medium">Visuals of our professional spa facility in Islamabad</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="relative aspect-square md:aspect-auto md:h-80 overflow-hidden rounded-xl shadow-xs group"
            >
              <img 
                :src="img" 
                alt="Spa Facility Interior" 
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-zoom-in" class="text-white size-8" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-(--brand-soft)/30 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Testimonials</h2>
            <h3 class="text-4xl md:text-5xl font-serif font-bold text-(--brand-ink) mb-4">Loved by Our Guests</h3>
            <div class="flex items-center justify-center gap-2 mb-2">
              <span class="text-2xl font-bold text-(--brand-ink)">{{ b.rating }}</span>
              <div class="flex text-yellow-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(b.rating) ? 'opacity-30' : ''" />
              </div>
            </div>
            <p class="text-gray-500">Based on {{ b.reviewCount }} Google Reviews</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-gray-100 border border-gray-100"
                />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name || 'Verified Guest' }}</p>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > review.Rating ? 'opacity-30' : ''" />
                  </div>
                </div>
              </div>
              <blockquote class="text-gray-600 italic leading-relaxed mb-6 flex-grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <time class="text-xs text-gray-400 font-medium uppercase tracking-tighter">
                {{ review.When || 'Recently' }}
              </time>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20 bg-(--brand-ink) text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-96 bg-white/5 rounded-full blur-3xl"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-4xl">
            <h2 class="text-4xl md:text-6xl font-serif font-bold mb-8 text-balance">
              Ready to Escape the City's Noise and Recharge?
            </h2>
            <div class="flex flex-col sm:flex-row gap-6">
              <a href="#contact" class="bg-white text-(--brand-ink) px-10 py-4 rounded-full font-bold text-lg hover:bg-(--brand-soft) transition-all text-center">
                Contact Us Now
              </a>
              <div class="flex items-center gap-4">
                <div class="size-12 rounded-full border border-white/30 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-white" />
                </div>
                <span class="text-white/80 font-medium">Professional & Confidential Service</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Information Grid: Hours & Location -->
      <section class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div>
              <h3 class="text-2xl font-serif font-bold text-(--brand-ink) mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6" />
                Opening Hours
              </h3>
              <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100">
                <ul class="space-y-4">
                  <li 
                    v-for="(times, day) in b.hours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-gray-200 last:border-0"
                    :class="{'text-(--brand-ink) font-bold bg-(--brand-soft)/50 -mx-4 px-4 rounded-lg': todayDay === day}"
                  >
                    <span class="text-gray-700">{{ day }}</span>
                    <span class="font-mono text-sm">{{ times?.[0] || 'Closed' }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Location Details -->
            <div id="location" class="scroll-mt-20">
              <h3 class="text-2xl font-serif font-bold text-(--brand-ink) mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-6" />
                Find Us
              </h3>
              <div class="space-y-6">
                <p class="text-lg text-gray-600">
                  We are conveniently located in <strong class="text-gray-900">{{ b.borough }}</strong>, providing easy access for residents and visitors across {{ b.city }}.
                </p>
                <div class="flex items-start gap-4 p-4 bg-(--brand-soft)/20 rounded-xl border border-(--brand-soft)">
                  <UIcon name="i-lucide-navigation" class="size-6 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <p class="font-bold text-(--brand-ink)">Address</p>
                    <address class="not-italic text-gray-700">{{ b.address }}</address>
                  </div>
                </div>
                
                <!-- Simple Map Fallback/Embed -->
                <div v-if="b.latitude && b.longitude" class="w-full h-64 rounded-2xl overflow-hidden shadow-sm border border-gray-200 relative">
                  <iframe
                    width="100%"
                    height="100%"
                    frameborder="0"
                    style="border:0"
                    loading="lazy"
                    :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude}&zoom=15`"
                    allowfullscreen
                  ></iframe>
                  <div class="absolute bottom-4 left-4">
                    <a 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="bg-white text-gray-900 px-4 py-2 rounded-lg font-bold shadow-md flex items-center gap-2 hover:bg-gray-50 text-sm"
                    >
                      <UIcon name="i-lucide-external-link" class="size-4" />
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-gray-100">
              <h3 class="text-3xl font-serif font-bold text-(--brand-ink) mb-4">Book Your Session</h3>
              <p class="text-gray-600 mb-8">
                Send us an enquiry and we'll get back to you to confirm your appointment details.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div v-if="formStatus === 'success'" class="p-6 bg-green-50 text-green-800 rounded-xl border border-green-200 flex items-start gap-4" aria-live="polite">
                  <UIcon name="i-lucide-party-popper" class="size-6 shrink-0" />
                  <div>
                    <p class="font-bold mb-1">Your enquiry is ready!</p>
                    <p class="text-sm">Your email application should have opened. Please click 'Send' in your mail app to complete the request. If it didn't open, contact us directly at {{ b.email || b.phone }}.</p>
                  </div>
                </div>

                <div v-if="formError" class="p-4 bg-red-50 text-red-700 rounded-lg border border-red-200 text-sm font-medium">
                  {{ formError }}
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-gray-700">Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="Your full name"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all outline-hidden"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-gray-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all outline-hidden"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-gray-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all outline-hidden"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-gray-700">Desired Service & Time *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us which service you're interested in and your preferred day/time..."
                    class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all outline-hidden resize-none"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all transform active:scale-[0.98] disabled:opacity-50 flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}
                  </button>
                  <p class="text-center text-xs text-gray-400 mt-4">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

            <!-- Contact Sidebar -->
            <div class="lg:py-8">
              <div class="space-y-12">
                <div>
                  <h4 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-6">Contact Methods</h4>
                  <div class="space-y-6">
                    <a v-if="b.phone" :href="`tel:${b.phone}`" class="flex items-center gap-4 group">
                      <div class="size-12 rounded-full bg-white shadow-sm border border-gray-100 flex items-center justify-center text-(--brand) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                        <UIcon name="i-lucide-phone-call" class="size-6" />
                      </div>
                      <div>
                        <p class="text-xs text-gray-500 uppercase font-bold tracking-tighter">Call or WhatsApp</p>
                        <p class="text-lg font-bold text-gray-900">{{ b.phone }}</p>
                      </div>
                    </a>
                    <a v-if="b.email" :href="`mailto:${b.email}`" class="flex items-center gap-4 group">
                      <div class="size-12 rounded-full bg-white shadow-sm border border-gray-100 flex items-center justify-center text-(--brand) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                        <UIcon name="i-lucide-mail" class="size-6" />
                      </div>
                      <div>
                        <p class="text-xs text-gray-500 uppercase font-bold tracking-tighter">Email Us</p>
                        <p class="text-lg font-bold text-gray-900">{{ b.email }}</p>
                      </div>
                    </a>
                  </div>
                </div>

                <div>
                  <h4 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-6">FAQ</h4>
                  <div class="space-y-4">
                    <details class="group bg-white rounded-xl border border-gray-100 overflow-hidden shadow-xs">
                      <summary class="p-5 font-bold cursor-pointer list-none flex justify-between items-center text-gray-800">
                        Is an appointment required?
                        <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform" />
                      </summary>
                      <div class="p-5 pt-0 text-gray-600 border-t border-gray-50">
                        While we welcome walk-ins when available, we highly recommend booking in advance to ensure your preferred time slot and therapist.
                      </div>
                    </details>
                    <details class="group bg-white rounded-xl border border-gray-100 overflow-hidden shadow-xs">
                      <summary class="p-5 font-bold cursor-pointer list-none flex justify-between items-center text-gray-800">
                        What forms of payment do you accept?
                        <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform" />
                      </summary>
                      <div class="p-5 pt-0 text-gray-600 border-t border-gray-50">
                        We accept cash and most local payment methods. Please enquire at the desk for specific electronic payment options.
                      </div>
                    </details>
                    <details class="group bg-white rounded-xl border border-gray-100 overflow-hidden shadow-xs">
                      <summary class="p-5 font-bold cursor-pointer list-none flex justify-between items-center text-gray-800">
                        Where is the spa located?
                        <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform" />
                      </summary>
                      <div class="p-5 pt-0 text-gray-600 border-t border-gray-50">
                        We are located at {{ b.address }}, in the Markaz of F-8, Islamabad.
                      </div>
                    </details>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-20 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <a href="#" class="text-2xl font-serif font-bold text-(--brand-ink) mb-6 block">
              Black Rose Spa
            </a>
            <p class="text-gray-500 text-lg max-w-md leading-relaxed mb-8">
              Islamabad's premium destination for therapeutic massage and holistic relaxation. Our professional team is dedicated to providing an exceptional wellness experience in a clean and tranquil setting.
            </p>
            <div class="flex gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-600 hover:bg-(--brand) hover:text-white transition-all">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a href="#contact" class="size-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-600 hover:bg-(--brand) hover:text-white transition-all">
                <UIcon name="i-lucide-message-square" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-4 text-gray-500">
              <li><a href="#about" class="hover:text-(--brand) transition-colors">Our Sanctuary</a></li>
              <li><a href="#services" class="hover:text-(--brand) transition-colors">Wellness Services</a></li>
              <li><a href="#gallery" class="hover:text-(--brand) transition-colors">Photo Gallery</a></li>
              <li><a href="#reviews" class="hover:text-(--brand) transition-colors">Guest Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand) transition-colors">Book Session</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Contact Info</h4>
            <ul class="space-y-4 text-gray-500 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                <span>{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0" />
                <span>Daily: 12:30 AM – 11:45 PM</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-100 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-gray-400">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="hover:text-gray-600 cursor-pointer">Privacy Policy</span>
            <span class="hover:text-gray-600 cursor-pointer">Terms of Service</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 p-4 bg-white/90 backdrop-blur-lg border-t border-gray-100 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3">
        <a 
          v-if="b.phone"
          :href="`tel:${b.phone}`" 
          class="flex-1 bg-white border-2 border-(--brand) text-(--brand-ink) py-3 rounded-xl font-bold flex items-center justify-center gap-2 shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a 
          href="#contact" 
          class="flex-2 bg-(--brand) text-white py-3 rounded-xl font-bold flex items-center justify-center gap-2 shadow-lg"
        >
          <UIcon name="i-lucide-calendar" class="size-5" />
          Book Appointment
        </a>
      </div>
    </div>

    <!-- Skip Link -->
    <a href="#about" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-lg z-100">
      Skip to content
    </a>
  </div>
</template>

<style>
/* Custom animations and polish */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

/* Scroll padding for anchors */
:target {
  scroll-margin-top: 5rem;
}

/* Hide scrollbar but keep functionality for specific items if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>

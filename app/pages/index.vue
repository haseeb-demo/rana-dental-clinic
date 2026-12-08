
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: "RANA DENTAL CLINIC",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Adil market, Dawood Chorangi, Moinabad 1&2 Landhi Town, Karachi, Pakistan",
  open_hours: {
    "Monday": ["10:30 AM–8:30 PM"],
    "Tuesday": ["10:30 AM–8:30 PM"],
    "Wednesday": ["10:30 AM–8:30 PM"],
    "Thursday": ["10:30 AM–8:30 PM"],
    "Friday": ["10:30 AM–1 PM", "4–8:30 PM"],
    "Saturday": ["10:30 AM–8:30 PM"],
    "Sunday": ["10:30 AM–8:30 PM"]
  },
  phone: "+92 315 2904102",
  review_count: 1,
  review_rating: 5,
  latitude: 24.849801799999998,
  longitude: 67.2065336,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdvMKs7Sih8eWHFCaMNufmOTq3nk8G9SAWOyUZ-qB6Um8U6VOUQ4JUc73i2Vuu0dLv0jrrqQu8ND0swl5ssQCJswMCWg1UyIgaXxkTrMh9hotjeImV6d1ReFn8u8UXQOzO_gH9Zrg=w408-h408-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Moinabad 1&2 Landhi Town",
    street: "Adil market, Dawood Chorangi",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Rana Naveed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI49JSbzUzH1L7TDrRa2JVlmG2Y2Jf10eDXc2ZfNJTPZIzpzJM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good experience",
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR4aU1lSjRBRRAB",
      published_at: "2023-05-31T13:32:52.359235Z"
    }
  ]
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Rana Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Adil market, Dawood Chorangi, Landhi Town, Karachi')
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Landhi Town')

const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const seoDescription = computed(() => `Professional dental care services at ${businessTitle.value} located in ${borough.value}, ${city.value}. Get in touch for appointments and consultations.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

const latitude = computed(() => Number(b.value?.latitude) || 24.8498018)
const longitude = computed(() => Number(b.value?.longtitude ?? b.value?.longitude) || 67.2065336)
const mapEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
})
const mapDirectionsUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh as Record<string, string[]>
})

const reviews = computed(() => {
  const arr = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return arr.filter(r => cleanString(r?.Description || r?.text_original))
})

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

const mobileMenuOpen = ref(false)
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  
  if (formWebsite.value) {
    // Honeypot triggered, fake success silently
    formStatus.value = 'success'
    return
  }

  const nameClean = cleanString(formName.value)
  const emailClean = cleanString(formEmail.value)
  const msgClean = cleanString(formMessage.value)

  if (!nameClean || nameClean.length > 100) {
    formErrorMsg.value = 'Please enter a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean || !emailRegex.test(emailClean) || emailClean.length > 254) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (!msgClean || msgClean.length > 2000) {
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  const recipientEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${nameClean} via website`)
  const body = encodeURIComponent(
    `Name: ${nameClean}\nEmail: ${emailClean}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${msgClean}`
  )

  formStatus.value = 'success'
  window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
}

useSchemaOrg([
  defineWebPage({
    name: seoTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: businessThumbnail.value,
    telephone: businessPhone.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || businessAddress.value,
      addressLocality: city.value,
      addressRegion: cleanString(b.value?.complete_address?.state) || '',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: cleanString(b.value?.price_range) || undefined
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div v-if="businessThumbnail" class="size-10 rounded-xl overflow-hidden bg-neutral-100 border border-neutral-200 shrink-0">
            <img :src="businessThumbnail" :alt="businessTitle" class="size-full object-cover" referrerpolicy="no-referrer" decoding="async" />
          </div>
          <div v-else class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
            {{ businessTitle.charAt(0) }}
          </div>
          <span class="font-semibold text-lg text-neutral-900 tracking-tight group-hover:text-(--brand) transition-colors">
            {{ businessTitle }}
          </span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-neutral-700 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-xl transition-all shadow-xs">
            Book Appointment
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)" @click="closeMobileMenu">FAQ</a>
        <div class="pt-2 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center gap-2 text-base font-medium text-neutral-800 py-1">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <UButton to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-2.5 rounded-xl text-center" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-(--brand-soft)/40 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ businessCategory }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ businessTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Professional and reliable dental care services dedicated to your oral health and bright smile in {{ borough }}, {{ city }}.
              </p>

              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-2 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-semibold text-neutral-900">{{ b.review_rating }} / 5</span>
                <span v-if="b?.review_count" class="text-neutral-500 text-sm">({{ b.review_count }} verified review)</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton to="#contact" size="xl" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-4 rounded-xl shadow-md transition-all">
                  Book an Appointment
                </UButton>
                <UButton v-if="businessPhone" :to="`tel:${businessPhone}`" size="xl" variant="outline" color="neutral" class="w-full sm:w-auto border-neutral-300 text-neutral-700 hover:bg-neutral-50 font-medium px-6 py-4 rounded-xl">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand)" />
                  Call Now
                </UButton>
              </div>

              <div class="flex items-center justify-center lg:justify-start gap-6 pt-6 text-sm text-neutral-500 border-t border-neutral-200/60">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ borough }}, {{ city }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand)" />
                  <span>Open Daily</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md aspect-square rounded-3xl overflow-hidden shadow-2xl bg-neutral-100 border border-neutral-200">
                <img 
                  v-if="businessThumbnail" 
                  :src="businessThumbnail" 
                  :alt="businessTitle" 
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="size-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 opacity-80" />
                  <span class="text-xl font-semibold">{{ businessTitle }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-neutral-200">
            
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Service Category</p>
              <p class="text-base font-semibold text-neutral-900">{{ businessCategory }}</p>
            </div>

            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Location</p>
              <p class="text-base font-semibold text-neutral-900">{{ borough || city }}</p>
            </div>

            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Rating</p>
              <p class="text-base font-semibold text-neutral-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                <span>{{ b?.review_rating || '5.0' }} / 5.0</span>
              </p>
            </div>

            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Status</p>
              <p class="text-base font-semibold text-emerald-600 flex items-center justify-center gap-1.5">
                <span class="size-2 rounded-full bg-emerald-500 animate-pulse"></span>
                <span>Welcoming Patients</span>
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">About Our Practice</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Dedicated to Your Dental Health
            </h3>
            <p class="text-lg text-neutral-600 leading-relaxed pt-2">
              {{ businessTitle }} is a professional {{ businessCategory.toLowerCase() }} located in {{ businessAddress }}. We provide patient-focused care in a comfortable environment, ensuring every visit meets the highest clinical standards.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8 mt-16">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">Patient-Centric Care</h4>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Focused entirely on your comfort, clear communication, and tailored dental treatments for optimal oral health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">Professional Standards</h4>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Equipped with standard clinical practices to ensure safe, hygienic, and effective dental procedures.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">Convenient Location</h4>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Easily accessible in {{ borough }}, {{ city }}, with convenient operating hours throughout the week.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Our Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Comprehensive Dental Services
            </h3>
            <p class="text-lg text-neutral-600">
              Professional dental examinations, treatments, and oral care consultations tailored to your individual needs.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl border border-neutral-200 bg-neutral-50/50 hover:bg-neutral-50 transition-all space-y-4">
              <div class="size-12 rounded-xl bg-white border border-neutral-200 text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">General Dental Checkups</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Routine dental examinations, cleanings, and preventative care consultations to maintain long-term oral health.
              </p>
            </div>

            <div class="p-8 rounded-2xl border border-neutral-200 bg-neutral-50/50 hover:bg-neutral-50 transition-all space-y-4">
              <div class="size-12 rounded-xl bg-white border border-neutral-200 text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">Restorative Treatments</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional treatments for dental fillings, cavities, and restoring natural tooth function and appearance.
              </p>
            </div>

            <div class="p-8 rounded-2xl border border-neutral-200 bg-neutral-50/50 hover:bg-neutral-50 transition-all space-y-4">
              <div class="size-12 rounded-xl bg-white border border-neutral-200 text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-clipboard-check" class="size-6" />
              </div>
              <h4 class="text-xl font-semibold text-neutral-900">Consultation & Advice</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert guidance on dental hygiene, oral care routines, and personalized treatment planning.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to Take Care of Your Smile?
          </h2>
          <p class="text-lg text-cyan-50 max-w-2xl mx-auto text-pretty">
            Book an appointment today with {{ businessTitle }} in {{ borough }}. We look forward to assisting you.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <UButton to="#contact" size="xl" class="bg-white text-(--brand) hover:bg-neutral-100 font-medium px-8 py-4 rounded-xl shadow-md transition-all">
              Book Appointment Now
            </UButton>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-white font-medium hover:underline px-6 py-4">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>{{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Patient Feedback</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h3>
            <p class="text-lg text-neutral-600">
              Read what our patients have to say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-1 max-w-2xl mx-auto gap-6">
            <div 
              v-for="(rev, idx) in reviews" 
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div v-if="rev.ProfilePicture" class="size-12 rounded-full overflow-hidden bg-neutral-100 border border-neutral-200">
                    <img :src="rev.ProfilePicture" :alt="rev.Name || 'Patient'" class="size-full object-cover" referrerpolicy="no-referrer" decoding="async" />
                  </div>
                  <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center">
                    {{ (rev.Name || 'P').charAt(0) }}
                  </div>
                  <div>
                    <h4 class="font-semibold text-neutral-900">{{ rev.Name || 'Verified Patient' }}</h4>
                    <p class="text-xs text-neutral-500">{{ rev.When || 'Recent review' }}</p>
                  </div>
                </div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>

              <p class="text-neutral-700 leading-relaxed italic">
                "{{ rev.Description || rev.text_original }}"
              </p>
            </div>
          </div>

          <div v-else class="text-center text-neutral-500 py-8">
            <p>No customer reviews available at this time.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Schedule</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h3>
            <p class="text-lg text-neutral-600">
              Visit us during our standard operating hours.
            </p>
          </div>

          <div v-if="openHours" class="max-w-xl mx-auto bg-neutral-50 rounded-2xl border border-neutral-200 p-6 sm:p-8 shadow-xs">
            <ul class="divide-y divide-neutral-200">
              <li 
                v-for="(times, day) in openHours" 
                :key="day"
                class="py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-semibold text-(--brand)': currentDayName === day }"
              >
                <span class="text-neutral-800 flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs bg-(--brand-soft) text-(--brand-ink) px-2 py-0.5 rounded-full">Today</span>
                </span>
                <span class="text-neutral-600 text-right">
                  <template v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </span>
              </li>
            </ul>
          </div>

          <div v-else class="text-center text-neutral-500 py-8">
            <p>Operating hours information is currently unavailable.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Find Us</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Location & Contact
            </h3>
            <p class="text-lg text-neutral-600">
              {{ businessAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-stretch">
            
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h4 class="text-xl font-semibold text-neutral-900">Contact Details</h4>
                
                <div class="space-y-4 text-neutral-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <p class="font-medium text-neutral-900">Address</p>
                      <p class="text-sm">{{ businessAddress }}</p>
                    </div>
                  </div>

                  <div v-if="businessPhone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <p class="font-medium text-neutral-900">Phone</p>
                      <a :href="`tel:${businessPhone}`" class="text-sm hover:text-(--brand)">{{ businessPhone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-neutral-200">
                <UButton :to="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
                  <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-neutral-200 shadow-xs min-h-[350px] bg-neutral-200">
              <iframe 
                :src="mapEmbedUrl" 
                class="size-full border-0 min-h-[350px]" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Location Map"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Questions</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h3>
            <p class="text-lg text-neutral-600">
              Find answers to common inquiries about our dental clinic.
            </p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-950 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-3 leading-relaxed">
                We are open from Monday through Sunday with standard clinic timings. Please refer to our opening hours schedule above for specific daily timings.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-950 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-3 leading-relaxed">
                {{ businessTitle }} is located at {{ businessAddress }}. You can view the location map and get directions in the location section above.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-950 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-3 leading-relaxed">
                You can book an appointment by filling out our contact form below or calling us directly at <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="text-(--brand) underline">{{ businessPhone }}</a>.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-950 cursor-pointer list-none">
                <span>What services do you offer?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-3 leading-relaxed">
                We offer a range of professional dental services including general examinations, cleanings, restorative treatments, and patient consultations.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Get in Touch</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact Us
            </h3>
            <p class="text-lg text-neutral-600">
              Have questions or want to schedule an appointment? Reach out to us today.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start max-w-5xl mx-auto">
            
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-6">
                <h4 class="text-xl font-semibold text-neutral-900">Clinic Information</h4>
                
                <div class="space-y-4 text-neutral-600 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ businessAddress }}</span>
                  </div>

                  <div v-if="businessPhone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <a :href="`tel:${businessPhone}`" class="hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>Open daily with convenient evening hours</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-neutral-200 shadow-xs">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-medium text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="formName" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="John Doe"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="email" class="block text-sm font-medium text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="formEmail" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    placeholder="john@example.com"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm space-y-1" aria-live="polite">
                  <p class="font-semibold">Your email app should have opened.</p>
                  <p class="text-xs">If it did not, contact us directly at <span class="font-medium">contact@example.com</span>.</p>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit" 
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-xl transition-all shadow-xs cursor-pointer min-h-[44px]"
                  >
                    Send Message
                  </button>
                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-neutral-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div v-if="businessThumbnail" class="size-8 rounded-lg overflow-hidden bg-neutral-800">
                <img :src="businessThumbnail" :alt="businessTitle" class="size-full object-cover" referrerpolicy="no-referrer" decoding="async" />
              </div>
              <span class="font-semibold text-lg text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional {{ businessCategory.toLowerCase() }} committed to quality care and patient wellbeing in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Navigation</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Contact & Location</h4>
            <div class="space-y-2.5 text-sm text-neutral-400">
              <p>{{ businessAddress }}</p>
              <p v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-neutral-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#contact" class="hover:text-neutral-400 transition-colors">Contact</a>
            <a href="#location" class="hover:text-neutral-400 transition-colors">Directions</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 bg-neutral-100 text-neutral-900 font-medium py-3 rounded-xl text-sm border border-neutral-200"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact" 
        block 
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl text-sm justify-center shadow-xs"
      >
        Book Appointment
      </UButton>
    </div>

  </div>
</template>

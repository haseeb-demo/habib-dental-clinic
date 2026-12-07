<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

const title = computed(() => cleanString(b.value?.title) || 'Habib Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Care & Clinic')
const phone = computed(() => cleanString(b.value?.phone) || '')
const thumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

const imagesList = computed(() => {
  const imgs = safeArray<{ image?: string; title?: string }>(b.value?.images)
  const result: string[] = []
  if (thumbnail.value) result.push(thumbnail.value)
  for (const img of imgs) {
    const url = cleanString(img?.image)
    if (url && !result.includes(url)) {
      result.push(url)
    }
  }
  return result
})

const addressObj = computed(() => {
  const addr = (b.value?.complete_address && typeof b.value?.complete_address === 'object') ? b.value.complete_address : {}
  return {
    street: cleanString((addr as any)?.street),
    city: cleanString((addr as any)?.city),
    borough: cleanString((addr as any)?.borough),
    country: cleanString((addr as any)?.country)
  }
})

const fullAddressStr = computed(() => {
  const parts = [
    addressObj.value.street,
    addressObj.value.borough,
    addressObj.value.city,
    addressObj.value.country
  ].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const lat = computed(() => {
  const l = Number(b.value?.latitude)
  return Number.isFinite(l) ? l : null
})

const lon = computed(() => {
  const l = Number(b.value?.longitude ?? (b.value as any)?.longtitude)
  return Number.isFinite(l) ? l : null
})

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lon.value}&z=15&output=embed`
  }
  if (fullAddressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddressStr.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lon.value}`
  }
  if (fullAddressStr.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddressStr.value)}`
  }
  return ''
})

const metaDescription = computed(() => {
  return `Welcome to ${title.value}, providing reliable ${category.value.toLowerCase()} services in ${addressObj.value.city || 'Karachi'}. Contact us at ${phone.value || 'our clinic'} for professional dental care.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${addressObj.value.city || 'Karachi'}`,
  description: metaDescription.value,
  ogTitle: `${title.value} | Professional Dental Care`,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: metaDescription.value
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

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been noted.'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  const recipientEmail = 'info@habibdentalclinic.example' // fallback safe email
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${formPhone.value.trim() || 'N/A'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly.`
  } catch (err) {
    formStatus.value = 'error'
    formFeedback.value = 'Could not open email application automatically. Please reach out via phone.'
  }
}

onMounted(() => {
  // Client mount safety
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-cyan-800 focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs">
            {{ title.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-neutral-900 group-hover:text-(--brand-ink) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs text-neutral-500 font-medium block">
              {{ category }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-sm font-semibold hover:bg-sky-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-colors shadow-xs">
            <span>Book Visit</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          aria-label="Toggle Navigation Menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-2 font-medium text-neutral-700">
          <a @click="closeMobileMenu" href="#about" class="px-3 py-2 rounded-md hover:bg-neutral-50">About</a>
          <a @click="closeMobileMenu" href="#services" class="px-3 py-2 rounded-md hover:bg-neutral-50">Services</a>
          <a @click="closeMobileMenu" href="#location" class="px-3 py-2 rounded-md hover:bg-neutral-50">Location</a>
          <a @click="closeMobileMenu" href="#contact" class="px-3 py-2 rounded-md hover:bg-neutral-50">Contact</a>
        </nav>
        <div class="pt-2 border-t border-neutral-100 flex flex-col gap-2">
          <a v-if="phone" :href="`tel:${phone}`" class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phone }}</span>
          </a>
          <a @click="closeMobileMenu" href="#contact" class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) text-white font-semibold text-sm">
            <span>Book Visit</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden bg-gradient-to-b from-sky-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>Professional {{ category }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance">
                {{ title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated healthcare and professional dental care services located in {{ addressObj.city || 'Karachi' }}. Your oral health and comfort are our primary focus.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-sm hover:bg-(--brand-dark) transition-colors text-base">
                  <span>Schedule Appointment</span>
                  <UIcon name="i-lucide-calendar" class="size-5" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-neutral-300 bg-white text-neutral-700 font-semibold hover:bg-neutral-50 transition-colors text-base">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand-ink)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-200/60 grid grid-cols-2 sm:grid-cols-3 gap-6 text-neutral-600">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-sky-100 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="text-left text-xs">
                    <span class="font-semibold block text-neutral-900">Location</span>
                    <span class="text-neutral-500 truncate block max-w-[140px]">{{ addressObj.city || 'Karachi' }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-sky-100 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="text-left text-xs">
                    <span class="font-semibold block text-neutral-900">Care Hours</span>
                    <span class="text-neutral-500">Open Daily</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-sky-200 to-indigo-100 rounded-3xl filter blur-xl opacity-70 -z-10"></div>
                <div class="bg-white p-3 rounded-2xl shadow-xl border border-neutral-100">
                  <div v-if="thumbnail" class="aspect-[4/3] rounded-xl overflow-hidden bg-neutral-100 relative">
                    <img 
                      :src="thumbnail" 
                      :alt="title" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                    />
                  </div>
                  <div v-else class="aspect-[4/3] rounded-xl bg-gradient-to-br from-sky-500 to-indigo-600 flex flex-col items-center justify-center text-white p-6 text-center">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 mb-3 opacity-90" />
                    <span class="text-xl font-bold">{{ title }}</span>
                    <span class="text-xs opacity-80 mt-1">{{ category }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About Our Practice</h2>
            <h3 class="text-3xl font-bold tracking-tight text-neutral-900">Committed to your dental health and confident smile</h3>
            <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
              {{ title }} is a professional {{ category.toLowerCase() }} facility located in {{ addressObj.city || 'Karachi' }}. We provide dedicated medical attention with a focus on patient comfort, careful diagnosis, and quality treatment.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-neutral-900">Professional Care</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Experienced practitioners ready to address your dental concerns with attention to detail and patient safety.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-neutral-900">Convenient Location</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Easily accessible clinic location at {{ addressObj.street || addressObj.borough || 'Karachi' }}. Visit us for routine consultations.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-neutral-900">Direct Support</h4>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Reach out by phone or drop us a message to schedule your visit or inquire about our availability.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
            <div class="space-y-3">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Our Services</span>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Comprehensive Dental Services</h2>
            </div>
            <p class="text-neutral-600 max-w-md mt-4 md:mt-0 text-sm">
              We offer professional dental care tailored to your needs, ensuring healthy teeth and bright smiles.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-2xl shadow-xs border border-neutral-100 flex flex-col justify-between">
              <div>
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-activity" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900 mb-2">General Consultation</h3>
                <p class="text-neutral-600 text-sm">
                  Thorough dental examinations, diagnostics, and preventive care advice to maintain optimal oral hygiene.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-neutral-500">Professional exam</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-neutral-100 flex flex-col justify-between">
              <div>
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-smile" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900 mb-2">Restorative Care</h3>
                <p class="text-neutral-600 text-sm">
                  Treatments designed to restore dental function, repair damaged teeth, and improve smile aesthetics.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-neutral-500">Quality care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-neutral-100 flex flex-col justify-between">
              <div>
                <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield-plus" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900 mb-2">Oral Hygiene & Maintenance</h3>
                <p class="text-neutral-600 text-sm">
                  Routine cleaning, plaque removal, and personalized dental health guidance for long-term wellness.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-neutral-500">Preventive focus</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="imagesList.length > 0" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Clinic Visuals</span>
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Glimpse of Habib Dental Clinic</h2>
            <p class="text-neutral-600 text-sm">Explore our clinic environment and facilities.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgUrl, idx) in imagesList.slice(0, 6)" :key="idx" class="aspect-[4/3] rounded-2xl overflow-hidden bg-neutral-100 shadow-xs border border-neutral-100">
              <img 
                :src="imgUrl" 
                :alt="`${title} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-3">
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Visit Us</span>
                <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Clinic Location</h2>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  We are conveniently situated to serve patients in {{ addressObj.city || 'Karachi' }}. Drop by our clinic or reach out for directions.
                </p>
              </div>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900 text-sm">Address</span>
                    <span class="text-neutral-600 text-sm">{{ fullAddressStr }}</span>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900 text-sm">Phone Number</span>
                    <a :href="`tel:${phone}`" class="text-(--brand-ink) text-sm font-medium hover:underline">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4" v-if="directionsUrl">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <span>Get Directions</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-[400px] rounded-2xl overflow-hidden shadow-md border border-neutral-200 bg-neutral-100">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  class="w-full h-full border-0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Map Location"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                  <span class="text-sm">Map location unavailable</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact & Booking Section -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Get in Touch</span>
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Contact & Appointment Enquiry</h2>
            <p class="text-neutral-600 text-sm sm:text-base">
              Have a question or want to schedule a visit? Fill out the form below or contact us directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-5xl mx-auto">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-neutral-50 p-8 rounded-2xl border border-neutral-100 flex flex-col justify-between">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Information</h3>
                
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-building-2" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold block text-neutral-900">Habib Dental Clinic</span>
                      <span>{{ fullAddressStr }}</span>
                    </div>
                  </div>

                  <div v-if="phone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold block text-neutral-900">Direct Telephone</span>
                      <a :href="`tel:${phone}`" class="text-(--brand-ink) hover:underline font-medium">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold block text-neutral-900">Availability</span>
                      <span>Open Daily for consultations</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-neutral-200 text-xs text-neutral-500 leading-relaxed">
                Your health records and inquiries are handled with care and strict confidentiality.
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-neutral-100 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-1.5">
                  <label for="name" class="block text-sm font-semibold text-neutral-900">Full Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="formName" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name" 
                    class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com" 
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone-input" class="block text-sm font-semibold text-neutral-900">Phone Number <span class="text-neutral-400 font-normal">(Optional)</span></label>
                    <input 
                      type="tel" 
                      id="phone-input" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 3XX XXXXXXX" 
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-sm font-semibold text-neutral-900">Message / Appointment Note <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Describe your enquiry or preferred appointment time..." 
                    class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm resize-y"
                  ></textarea>
                </div>

                <div v-if="formFeedback" class="p-3 rounded-lg text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-sky-50 text-sky-800 border border-sky-200'" aria-live="polite">
                  {{ formFeedback }}
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs cursor-pointer min-h-[44px]"
                  >
                    <span>Send Enquiry Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-neutral-500 mt-2">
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
    <footer class="bg-neutral-900 text-white py-14">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-12 border-b border-neutral-800">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                {{ title.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight">{{ title }}</span>
            </div>
            <p class="text-neutral-400 text-sm leading-relaxed">
              Professional dental care and clinic services in {{ addressObj.city || 'Karachi' }}. Dedicated to your oral health and well-being.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm uppercase tracking-wider text-neutral-300">Quick Links</h4>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Clinic Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact & Booking</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm uppercase tracking-wider text-neutral-300">Contact Details</h4>
            <div class="space-y-2 text-sm text-neutral-400">
              <p>{{ fullAddressStr }}</p>
              <p v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-sky-400 hover:underline">{{ phone }}</a></p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a href="#" class="hover:text-neutral-400 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-neutral-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-sky-100 transition-colors min-h-[44px]">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors min-h-[44px] shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>

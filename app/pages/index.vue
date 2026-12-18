<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * Heck of a Plumber, LLC. - Landing Page
 * Created with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization & Defensive Helpers
const b = computed(() => liveData.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Heck of a Plumber, LLC.')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// 3. SEO & Metadata
const seoTitle = computed(() => `${businessName.value} | Expert Plumber in New Orleans, LA`)
const seoDesc = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 155)
  return `Heck of a Plumber provides professional repair services and plumbing solutions in the New Orleans area. Highly rated with ${reviewCount.value} reviews.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

// 4. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    telephone: phoneNumber.value,
    image: 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1200', // Professional Stock Fallback
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'New Orleans',
      addressRegion: b.value?.complete_address?.state || 'LA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
    } : undefined,
  })
])

// 5. Reactive State
const isMenuOpen = ref(false)
const mounted = ref(false)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  mounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// 6. Form Handling
const handleContactSubmit = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  // Normalization
  const name = cleanString(contactForm.name)
  const email = cleanString(contactForm.email)
  const phone = cleanString(contactForm.phone)
  const message = cleanString(contactForm.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    return
  }

  const businessEmail = b.value?.emails?.[0] || 'ryan@heckofaplumber.com' // Fallback to Ryan as mentioned in reviews
  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
  }
}

// 7. Navigation
const navLinks = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' },
]

// 8. Design Constants
const brandStyles = {
  '--brand': '#0062FF',
  '--brand-dark': '#004ECC',
  '--brand-soft': '#E6F0FF',
  '--brand-ink': '#003399',
} as const

// 9. Content Logic
const reviews = computed(() => {
  const all = safeArray(b.value?.user_reviews)
  return all.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const services = [
  {
    title: 'Emergency Repairs',
    desc: 'Rapid response for leaks, bursts, and urgent plumbing failures. Chris and our team specialize in solving high-stress plumbing issues efficiently.',
    icon: 'i-lucide-wrench'
  },
  {
    title: 'Water Heater Installation',
    desc: 'Expert installation of both standard and tankless water heaters. We help you choose the most energy-efficient option for your New Orleans home.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Sewer & Drain Solutions',
    desc: 'Advanced smoke testing for odor detection and thorough drain cleaning. We leave no stone unturned in ensuring your sewer lines are safe and clear.',
    icon: 'i-lucide-pipette'
  },
  {
    title: 'General Maintenance',
    desc: 'From garbage disposal unclogging to bathroom hardware replacement, we handle the small tasks that keep your home running smoothly.',
    icon: 'i-lucide-check-circle'
  }
]

const faqs = [
  {
    label: 'Do you offer emergency plumbing repairs?',
    content: 'Yes, Heck of a Plumber specializes in responsive repair services. Whether it’s an urgent leak or a clogged disposal, Chris and the team are equipped to handle it.'
  },
  {
    label: 'What areas do you serve?',
    content: 'We primarily serve the Greater New Orleans area. Our reviews highlight our local expertise and commitment to our neighbors in the region.'
  },
  {
    label: 'Do you install tankless water heaters?',
    content: 'Absolutely. We have extensive experience installing and supporting high-efficiency tankless water heater systems for both residential and commercial clients.'
  },
  {
    label: 'How can I get an estimate?',
    content: 'The best way to get an accurate quote is to call us directly at (504) 655-0027. We’ll discuss your needs and schedule a visit to provide a professional assessment.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand) selection:text-white" :style="brandStyles">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">Heck of a Plumber</span>
          <span class="font-bold text-xl tracking-tight text-slate-900 sm:hidden">Heck</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call (504) 655-0027
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 outline-hidden" 
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl md:hidden">
          <nav class="flex flex-col p-6 gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="isMenuOpen = false"
              class="text-lg font-semibold text-slate-800 p-2 hover:bg-slate-50 rounded-md"
            >
              {{ link.label }}
            </a>
            <hr class="border-slate-100" />
            <UButton :to="`tel:${phoneNumber}`" block size="xl" class="bg-(--brand) text-white">
              Call Now
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-bold">
              <UIcon name="i-lucide-star" class="size-4 fill-current" />
              4.8 Rating from 40+ Clients
            </div>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] text-balance">
              Don't Just Settle—Get a <span class="text-(--brand)">Heck of a Plumber.</span>
            </h1>
            <p class="text-xl text-slate-600 max-w-xl leading-relaxed text-pretty">
              Reliable, professional, and local. We provide the Greater New Orleans area with top-tier plumbing repairs, water heater installs, and expert drain solutions.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phoneNumber}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 h-14 font-bold rounded-xl shadow-lg shadow-blue-200">
                Call (504) 655-0027
              </UButton>
              <UButton to="#services" variant="soft" size="xl" color="gray" class="px-10 h-14 font-bold rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700">
                Our Services
              </UButton>
            </div>
          </div>
          <div class="relative group">
            <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-sky-400 rounded-3xl blur-2xl opacity-10 group-hover:opacity-20 transition-opacity"></div>
            <img 
              src="https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=1000" 
              alt="Professional plumbing services in New Orleans"
              width="1000"
              height="800"
              fetchpriority="high"
              loading="eager"
              referrerpolicy="no-referrer"
              class="relative rounded-3xl shadow-2xl object-cover aspect-4/3"
            />
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden md:block">
              <div class="flex items-center gap-4">
                <div class="size-12 bg-green-500 rounded-full flex items-center justify-center text-white">
                  <UIcon name="i-lucide-shield-check" class="size-7" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Licensed & Insured</p>
                  <p class="text-sm text-slate-500">Quality Guaranteed</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-200 py-10">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900">4.8</p>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest mt-1">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900">42</p>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest mt-1">Verified Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900">New Orleans</p>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest mt-1">Primary Area</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900">LLC</p>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest mt-1">Professional Body</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-bold text-slate-900">Complete Plumbing Solutions</h2>
            <p class="text-lg text-slate-600">From the smallest leak to major installations, Ryan Heck and the team provide first-class service that New Orleans homeowners trust.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="s in services" :key="s.title" class="p-8 bg-white border border-slate-200 rounded-2xl hover:border-(--brand) hover:shadow-xl transition-all group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center text-(--brand) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="s.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ s.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ s.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us -->
      <section id="about" class="py-24 bg-slate-900 text-white overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="relative">
            <img 
              src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1000" 
              alt="Plumbing maintenance work"
              width="800"
              height="600"
              loading="lazy"
              class="rounded-3xl shadow-2xl grayscale-50 group-hover:grayscale-0 transition-all"
            />
          </div>
          <div class="space-y-8">
            <h2 class="text-4xl font-bold">Why New Orleans Chooses Us</h2>
            <p class="text-xl text-slate-400 leading-relaxed">
              Heck of a Plumber, LLC was built on the foundation of honest, quality work. We aren't just a service establishment; we're your local "guy" you can count on for every plumbing need.
            </p>
            <ul class="space-y-6">
              <li class="flex gap-4">
                <div class="size-10 shrink-0 bg-(--brand) rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-thumbs-up" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-lg">Highly Recommended</h4>
                  <p class="text-slate-400">Our business grows through word-of-mouth from satisfied neighbors who trust our skill and integrity.</p>
                </div>
              </li>
              <li class="flex gap-4">
                <div class="size-10 shrink-0 bg-(--brand) rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-lg">Respectful & On-Time</h4>
                  <p class="text-slate-400">Reviewers frequently highlight our punctuality and the respect we show for your space and property.</p>
                </div>
              </li>
              <li class="flex gap-4">
                <div class="size-10 shrink-0 bg-(--brand) rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-credit-card" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-lg">Easy Payment Options</h4>
                  <p class="text-slate-400">We use convenient payment systems to make unexpected home expenses manageable and stress-free.</p>
                </div>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-4xl font-bold text-slate-900 mb-4">What Our Clients Say</h2>
              <p class="text-lg text-slate-600">Don't just take our word for it. Here is the feedback from our valued customers in the Greater New Orleans area.</p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-xl border border-slate-200">
              <div class="text-center pr-4 border-r border-slate-100">
                <p class="text-3xl font-black text-slate-900">4.8</p>
                <div class="flex justify-center text-yellow-400 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div>
                <p class="font-bold text-slate-900">{{ reviewCount }} Reviews</p>
                <p class="text-sm text-slate-500">on Google Business</p>
              </div>
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-200 flex flex-col justify-between shadow-sm hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="flex gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= (review.Rating || 5) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                </div>
                <p class="text-slate-700 italic leading-relaxed line-clamp-6">"{{ review.Description || review.text_original }}"</p>
              </div>
              <div class="flex items-center gap-4 mt-8 pt-6 border-t border-slate-50">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="ring-2 ring-slate-100" />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ review.Name }}</p>
                  <p class="text-sm text-slate-500 mt-1">{{ review.When }}</p>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-4xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqs" variant="ghost" size="xl" class="space-y-4">
            <template #default="{ item, open }">
              <UButton color="gray" variant="ghost" class="w-full justify-between text-left p-6 border border-slate-200 rounded-xl hover:bg-slate-50 transition-colors">
                <span class="text-lg font-bold text-slate-800">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 shrink-0" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="p-6 text-slate-600 leading-relaxed bg-slate-50 rounded-b-xl border-x border-b border-slate-100 -mt-4">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Contact Info -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-4xl font-bold text-slate-900">Get a Heck of a Solution Today</h2>
                <p class="text-lg text-slate-600">Whether it's a minor repair or a major project, we're ready to help. Reach out through any of the channels below.</p>
              </div>

              <div class="space-y-6">
                <div v-if="phoneNumber" class="flex items-start gap-6 group">
                  <div class="size-14 shrink-0 bg-white border border-slate-200 rounded-2xl flex items-center justify-center text-(--brand) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Call Us</p>
                    <a :href="`tel:${phoneNumber}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ phoneNumber }}</a>
                    <p class="text-slate-500 mt-1">Available for responsive repair requests.</p>
                  </div>
                </div>

                <div class="flex items-start gap-6 group">
                  <div class="size-14 shrink-0 bg-white border border-slate-200 rounded-2xl flex items-center justify-center text-(--brand) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Service Area</p>
                    <p class="text-2xl font-bold text-slate-900">Greater New Orleans</p>
                    <p class="text-slate-500 mt-1">Serving all surrounding parishes and neighborhoods.</p>
                  </div>
                </div>
              </div>

              <!-- Map Embed (No API Key) -->
              <div class="rounded-3xl overflow-hidden shadow-xl border border-slate-200 bg-slate-200 aspect-video relative group">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_STATIC&q=Heck+of+a+Plumber+LLC+New+Orleans`"
                  allowfullscreen
                  loading="lazy"
                  class="grayscale group-hover:grayscale-0 transition-all opacity-80"
                ></iframe>
                <!-- Realistically without an API Key we use the generic search link or coordinates fallback -->
                <div class="absolute inset-0 bg-slate-900/10 flex items-center justify-center pointer-events-none">
                  <UButton :to="b?.link || 'https://maps.google.com'" target="_blank" color="white" size="lg" class="pointer-events-auto shadow-2xl">
                    View on Google Maps
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-2xl shadow-slate-200/50 border border-slate-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100" 
                      placeholder="e.g. Robert Peyton"
                      class="w-full px-4 h-12 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254" 
                      placeholder="robert@example.com"
                      class="w-full px-4 h-12 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30" 
                    placeholder="(504) 000-0000"
                    class="w-full px-4 h-12 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000" 
                    placeholder="Describe your plumbing issue..."
                    class="w-full p-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <input type="text" v-model="contactForm.website" class="hidden" tabindex="-1" autocomplete="off" />

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-200 text-green-800 rounded-xl flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                  <p class="text-sm">Your email app should have opened. Please send the drafted message!</p>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 bg-red-50 border border-red-200 text-red-800 rounded-xl flex items-center gap-3">
                  <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                  <p class="text-sm">Something went wrong. Please call us directly at {{ phoneNumber }} instead.</p>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl shadow-lg shadow-blue-100"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-center text-xs text-slate-400 mt-4 px-4">
                    This form opens your default email client with the message pre-filled. You will need to click "Send" in your email app.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight">Heck of a Plumber</span>
            </div>
            <p class="text-slate-400 leading-relaxed">
              Professional plumbing services for the Greater New Orleans area. Family-owned and committed to excellence in every repair and installation.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <nav class="flex flex-col gap-4 text-slate-400">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold mb-6">Service Area</h4>
            <p class="text-slate-400 leading-relaxed">
              Serving New Orleans, Metairie, Kenner, and the surrounding parishes.
            </p>
            <div class="mt-4 flex items-center gap-2 text-(--brand)">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span class="font-bold">{{ phoneNumber }}</span>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6">Business Hours</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              Please contact us directly for current availability and emergency repair scheduling.
            </p>
            <UBadge color="blue" variant="soft" class="bg-blue-900/30 text-blue-300 border-blue-800">Available via Phone</UBadge>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <p>Built with Precision in New Orleans</p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="phoneNumber" class="md:hidden fixed bottom-6 left-4 right-4 z-50 pointer-events-none">
      <div class="flex gap-3 pointer-events-auto">
        <UButton :to="`tel:${phoneNumber}`" size="xl" block class="bg-(--brand) text-white shadow-2xl h-16 rounded-2xl flex-1 font-bold">
          <UIcon name="i-lucide-phone" class="size-6 mr-2" />
          Call Now
        </UButton>
        <UButton :to="b?.link || '#'" target="_blank" size="xl" variant="soft" color="white" class="bg-white text-slate-900 shadow-2xl h-16 rounded-2xl px-6 border border-slate-200">
          <UIcon name="i-lucide-map" class="size-6" />
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0062FF;
  --brand-dark: #004ECC;
  --brand-soft: #E6F0FF;
  --brand-ink: #003399;
}

.scroll-smooth {
  scroll-behavior: smooth;
}

/* Custom Scrollbar for better UX */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f1f1;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
</style>
</template>

<style>
/* Nuxt 4 Tailwind v4 uses @theme internally, standard utility classes work out of the box */
</style>

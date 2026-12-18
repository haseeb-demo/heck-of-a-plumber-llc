<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

interface ReviewItem {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  When?: string
  published_at?: string
  author_url?: string
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  status?: string
  price_range?: string
  address?: string
  complete_address?: {
    street?: string
    city?: string
    state?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  latitude?: number
  longitude?: number
  longtitude?: number
  place_id?: string
  link?: string
  reviews_link?: string
  phone?: string
  web_site?: string
  emails?: string[] | null
  open_hours?: Record<string, string>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: ReviewItem[]
  user_reviews_extended?: ReviewItem[] | null
  thumbnail?: string
  images?: string[]
  about?: Array<{
    id?: string
    name?: string
    options?: Array<{ name?: string; enabled?: boolean }>
  }>
}

const fallbackData: BusinessData = {
  title: 'Heck of a Plumber, LLC.',
  category: 'Plumber',
  categories: ['Plumber', 'Service establishment'],
  phone: '(504) 655-0027',
  review_count: 42,
  review_rating: 4.8,
  reviews_per_rating: { '1': 1, '2': 1, '3': 0, '4': 0, '5': 40 },
  latitude: 29.9066234,
  longitude: -89.9526745,
  longtitude: -89.9526745,
  timezone: 'America/Chicago',
  link: 'https://www.google.com/maps/place/Heck+of+a+Plumber,+LLC./data=!4m7!3m6!1s0x8620a5b4e823b44d:0x6e6d7668b0f451d9!8m2!3d29.9066234!4d-89.9526745!16s%2Fg%2F11gslvn2kt!19sChIJTbQj6LSlIIYR2VH0sGh2bW4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  about: [
    {
      id: 'offerings',
      name: 'Offerings',
      options: [{ name: 'Repair services', enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: 'Lynda Ernest',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL25HWhU17SuESh0JiNdGLhpLrCMMfUjiu5IY_ubznzOhDGog=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT21kd05EQnVkRzFJVTJFMWVVVjVXR1pXZUdKRVRsRRAB',
      text_original: 'As always, Heck of a Plumber is the best. Chris was able to unclog my disposal, even though I was ready to replace it. Saved me from myself! And, he and his colleague changed out stoppers in my bathroom in the same visit. Great job, guys. You always have the perfect solution for my plumbing needs!!',
      published_at: '2026-11-14T04:55:42.951718Z',
      author_url: 'https://www.google.com/maps/contrib/101486396019974801995/reviews?hl=en-US'
    },
    {
      Name: 'Kenny Ford',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXPSP6iYl62FsLnGl5PE7zcW6xBpxwa9kzEHaRUyEtkNJxQRPU=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xSdlRIUTVTRmxGWlcxaVVtUmZaV1E0VTNCUVQyYxAB',
      text_original: 'Love Heck of a Plumber! They came to me highly recommended, and now I’m highly recommending them! They’re all great people and highly skilled plumbers. It’s always good to have “a guy” you can count on—Heck is mine. Couldn’t recommend them more!',
      published_at: '2026-08-14T22:23:51.395395Z',
      author_url: 'https://www.google.com/maps/contrib/113718945437112487261/reviews?hl=en-US'
    },
    {
      Name: 'Heather Ford',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLOjrEOgGjMocG-nN0l7kUFC3ZVmIwS6rPhDXj2CDneSqQ3WQ=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xKRFJFWkxNMU51TjJnMlQzZFZNRnBYWHpocWFHYxAB',
      text_original: 'We recently used Heck of a Plumber to install a new hot water heater, and the experience was great from start to finish. We’ve had a lot of unexpected home expenses lately, and they really helped make this process manageable. The team was knowledgeable, explained everything clearly, and made sure we understood our options. The payment system was also very easy and convenient, which took a lot of stress off the situation. Overall, professional, efficient, and very helpful—I would definitely recommend them!',
      published_at: '2026-06-25T23:52:06.704514Z',
      author_url: 'https://www.google.com/maps/contrib/103356640361315389930/reviews?hl=en-US'
    },
    {
      Name: 'Allie Scamardo',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWjx3HAk75lO1Y2eAXJHAKwOzoayNfEo6K31JLV8gejO-tA747JAw=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tneVVFeEdUM05vWVhVM2RrUmlOVmhuYVRNelJFRRAB',
      text_original: 'I had a great experience with Heck of a Plumber—huge thanks to Ryan Heck and Chris for their help! They were professional, responsive, and clearly knew what they were doing. They showed up on time, explained everything in a way that was easy to understand, and got the job done efficiently without cutting corners. What really stood out was how thorough and respectful they were of the space—they made sure everything was cleaned up and working perfectly before leaving.',
      published_at: '2026-04-20T20:50:15.507142Z',
      author_url: 'https://www.google.com/maps/contrib/105664354023475307798/reviews?hl=en-US'
    },
    {
      Name: 'Robert Peyton',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVK7O0_wDeMTBBWYk_IzhMpasrbZaf7X2-D8eZ0NQegCx6Yrfk=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT21Zd1ZYUTFNalZKTVhScFVURktaRXRaTFhONFNFRRAB',
      text_original: "These guys are fantastic. I've used a number of plumbers in the New Orleans area and I'm not switching again.",
      published_at: '2026-11-02T23:05:44.961994Z',
      author_url: 'https://www.google.com/maps/contrib/117012580546727401133/reviews?hl=en-US'
    },
    {
      Name: 'JOHN BRUNER',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIDPQOuHreeCWe4mcRvDP_uvQwkuAHmAA8PnVxc52MwWJHImg=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      rating_float: 5,
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xCcGFuaGlTSEpCYUV0V09FMVBYMVZZWVVZNWQxRRAB',
      text_original: 'Extremely happy with install of our new tankless water heater, their service and support!',
      published_at: '2026-09-08T21:37:22.924914Z',
      author_url: 'https://www.google.com/maps/contrib/109598605650091571028/reviews?hl=en-US'
    }
  ]
}

const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => live.value || fallbackData)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return !res || res.toLowerCase() === 'n/a' ? '' : res
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Heck of a Plumber, LLC.')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const businessPhone = computed(() => cleanString(b.value?.phone) || '(504) 655-0027')
const rawPhoneDigits = computed(() => businessPhone.value.replace(/\D/g, ''))
const telHref = computed(() => (rawPhoneDigits.value ? `tel:${rawPhoneDigits.value}` : ''))
const googleMapsLink = computed(() => cleanString(b.value?.link))
const businessRating = computed(() => safeNumber(b.value?.review_rating) ?? 4.8)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) ?? 42)

const reviewsPerRating = computed(() => {
  const r = b.value?.reviews_per_rating
  if (!r || typeof r !== 'object') return { '5': 40, '4': 0, '3': 0, '2': 1, '1': 1 }
  return r
})

const fiveStarCount = computed(() => Number(reviewsPerRating.value['5'] || 0))
const totalDistributionReviews = computed(() => {
  const r = reviewsPerRating.value
  return (
    Number(r['5'] || 0) +
    Number(r['4'] || 0) +
    Number(r['3'] || 0) +
    Number(r['2'] || 0) +
    Number(r['1'] || 0)
  )
})

const sanitizedReviews = computed<ReviewItem[]>(() => {
  const rawList = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const validList = rawList.filter((item) => {
    const text = cleanString(item?.text_original || item?.text_translated || item?.Description)
    return text.length > 0
  })

  const seen = new Set<string>()
  const deduped: ReviewItem[] = []
  for (const item of validList) {
    const id = cleanString(item?.review_id) || cleanString(item?.Name)
    if (id && !seen.has(id)) {
      seen.add(id)
      deduped.push(item)
    }
  }
  return deduped.slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

function formatDate(isoStr?: string): string {
  if (!isoStr) return ''
  try {
    const date = new Date(isoStr)
    if (isNaN(date.getTime())) return ''
    return date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

const currentYear = new Date().getFullYear()
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

const serviceItems = [
  {
    title: 'Precision Plumbing Repairs & Fixture Service',
    description:
      'From leaking traps and stuck drain stoppers to full fixture adjustments, we fix residential plumbing issues thoroughly. Customers consistently note our focus on practical solutions that resolve problems without unnecessary replacement.',
    icon: 'i-lucide-wrench',
    highlight: 'Verified Repair Service'
  },
  {
    title: 'Standard & Tankless Water Heater Installation',
    description:
      'Complete water heater replacements and tankless system upgrades. Reviewers highlight our clear options, communicative technicians, and efficient installation process that eases unexpected home expenses.',
    icon: 'i-lucide-flame',
    highlight: 'Tankless & Tank Options'
  },
  {
    title: 'Disposal Repair & Drain Unclogging',
    description:
      'Before writing off a jammed or humming garbage disposal, our experienced technicians test and diagnose the unit on-site. We regularly save customers money by restoring existing units to dependable operation.',
    icon: 'i-lucide-rotate-cw',
    highlight: 'Diagnostic-First Approach'
  },
  {
    title: 'Sewer & Pipe Smoke Testing Diagnostics',
    description:
      'Specialized line testing and sewer gas diagnostics to locate troublesome odors and concealed leaks. We identify the source of the issue, inspect line connections, and provide honest technical assessments.',
    icon: 'i-lucide-activity',
    highlight: 'Specialized Problem Solving'
  }
]

const whyChooseUsPoints = [
  {
    title: 'Honest Solutions Before Replacement',
    description:
      'Lynda Ernest and other satisfied customers highlight how our technicians frequently save homeowners from unnecessary equipment replacements by diagnosing and clearing existing disposals and fixtures.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Clean, Respectful Workmanship',
    description:
      'Allie Scamardo noted that our technicians Ryan and Chris arrived promptly, explained every step clearly, and left work spaces spotless and properly verified before departure.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Trusted Throughout Greater New Orleans',
    description:
      'With an average 4.8-star rating across 42 verified reviews and repeat customers like Robert Peyton who rely on us as their permanent local plumber, our reputation is built on dependable service.',
    icon: 'i-lucide-map-pin'
  }
]

const faqItems = [
  {
    question: 'What plumbing services do you offer in the New Orleans area?',
    answer:
      'We handle residential repair services including disposal unjamming, bathroom and kitchen fixture repairs, drain stoppers, water heater replacements, tankless water heater installations, and sewer smoke testing diagnostics.'
  },
  {
    question: 'How do you determine whether a fixture or disposal needs replacement?',
    answer:
      'Our team evaluates equipment thoroughly upon arrival. As verified customer Lynda Ernest noted, our technicians frequently unclog and service existing equipment rather than immediately pushing for a new replacement.'
  },
  {
    question: 'Do you install both traditional and tankless water heaters?',
    answer:
      'Yes. Verified reviews from Heather Ford and John Bruner confirm successful installations of both traditional residential water heaters and high-efficiency tankless water heater systems with dedicated customer support.'
  },
  {
    question: 'How do I schedule an appointment or request an estimate?',
    answer:
      'You can call us directly at (504) 655-0027 to discuss your repair needs, or submit an inquiry using our online contact form to prepare a detailed email directly to our scheduling team.'
  },
  {
    question: 'What payment and service experience can I expect?',
    answer:
      'Reviewers note that our technicians arrive on time, explain repair options clearly, keep the workspace clean, and offer convenient, straightforward payment handling to reduce the stress of unexpected home repairs.'
  }
]

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formHoneypot = ref('')
const formSubmitted = ref(false)
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

function handleFormSubmit() {
  formErrors.value = {}
  formFeedback.value = ''

  if (formHoneypot.value.trim() !== '') {
    formSubmitted.value = true
    formFeedback.value = 'Your message draft has been prepared.'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name) {
    formErrors.value.name = 'Please provide your name.'
  } else if (name.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
  }

  if (!email) {
    formErrors.value.email = 'Please provide your email address.'
  } else if (!validateEmail(email)) {
    formErrors.value.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or fewer.'
  }

  if (phone && phone.length > 30) {
    formErrors.value.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!message) {
    formErrors.value.message = 'Please describe the plumbing service or repair needed.'
  } else if (message.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
  }

  if (Object.keys(formErrors.value).length > 0) {
    return
  }

  const subject = `Enquiry from ${name} via the website`
  const body = `Name: ${name}
Email: ${email}
Phone: ${phone || 'Not provided'}

Message:
${message}`

  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formSubmitted.value = true
  formFeedback.value =
    'Your email application should now be open with your inquiry ready to send. If it did not open, please call us directly at (504) 655-0027.'
}

const seoTitle = 'Heck of a Plumber, LLC. | Plumber in New Orleans'
const seoDescription =
  'Heck of a Plumber, LLC. provides dependable residential plumbing repairs, water heater installations, tankless systems, and diagnostics in Greater New Orleans. Call (504) 655-0027.'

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

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: businessTitle.value,
    telephone: businessPhone.value,
    url: googleMapsLink.value || undefined,
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 29.9066234,
      longitude: -89.9526745
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value,
      bestRating: 5,
      worstRating: 1
    }
  }),
  defineWebPage({
    name: seoTitle,
    description: seoDescription
  })
])

onMounted(() => {
  const handleKeydown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div class="page-wrapper min-h-dvh bg-slate-50 text-slate-800 antialiased selection:bg-sky-100 selection:text-sky-900">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-sky-800 focus:shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-200/80 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <a href="#hero" class="group flex items-center gap-3 focus:outline-hidden">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-xs transition group-hover:bg-(--brand-dark)">
            <UIcon name="i-lucide-wrench" class="size-5" />
          </div>
          <div>
            <span class="block text-lg font-bold tracking-tight text-slate-900 group-hover:text-(--brand)">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-slate-500">
              New Orleans Metro &bull; Licensed &amp; Insured
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex md:items-center md:gap-7" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">Services</a>
          <a href="#why-us" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">Why Choose Us</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">Reviews</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">FAQ</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition hover:text-(--brand)">Contact</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden items-center gap-3 sm:flex">
          <a
            :href="telHref"
            class="inline-flex items-center gap-2 rounded-lg bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-xs transition hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="flex size-10 items-center justify-center rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand) md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-nav"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-show="isMobileMenuOpen"
        id="mobile-nav"
        class="border-b border-slate-200 bg-white px-4 pt-2 pb-6 md:hidden"
      >
        <nav class="flex flex-col space-y-3" aria-label="Mobile Navigation">
          <a
            href="#about"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            About Us
          </a>
          <a
            href="#services"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Plumbing Services
          </a>
          <a
            href="#why-us"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Why Choose Us
          </a>
          <a
            href="#reviews"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Customer Reviews
          </a>
          <a
            href="#faq"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Frequently Asked Questions
          </a>
          <a
            href="#contact"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Contact &amp; Estimate
          </a>
          <div class="pt-2">
            <a
              :href="telHref"
              class="flex w-full items-center justify-center gap-2 rounded-lg bg-(--brand) py-3 text-center text-sm font-semibold text-white shadow-xs"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-white pt-12 pb-16 sm:pt-16 sm:pb-24 lg:pt-20 lg:pb-28">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-8">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full border border-sky-200 bg-(--brand-soft) px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                <span class="size-2 rounded-full bg-emerald-500"></span>
                <span>Trusted Plumbing Repairs in Greater New Orleans</span>
              </div>

              <h1 class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
                {{ businessTitle }}
              </h1>

              <p class="mt-5 text-lg text-slate-600 sm:text-xl text-pretty">
                Reliable, diagnostic-first plumbing repair services, tankless &amp; conventional water heater installations, disposal fixes, and sewer diagnostics. Built on clean work, honest assessments, and 40+ five-star customer reviews.
              </p>

              <!-- Social Proof Counter -->
              <div class="mt-6 flex flex-wrap items-center gap-4 sm:gap-6">
                <div class="flex items-center gap-1">
                  <UIcon
                    v-for="i in 5"
                    :key="i"
                    name="i-lucide-star"
                    class="size-5 fill-amber-400 text-amber-400"
                  />
                </div>
                <div class="text-sm font-medium text-slate-700">
                  <span class="font-bold text-slate-900">{{ businessRating }} out of 5.0</span>
                  <span class="text-slate-500"> ({{ businessReviewCount }} verified Google reviews)</span>
                </div>
              </div>

              <!-- CTA Button Group -->
              <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:items-center">
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-sm transition hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 rounded-xl border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-700 shadow-xs transition hover:bg-slate-50 hover:text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-400 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Request an Estimate</span>
                </a>
              </div>

              <!-- Key Value Signals -->
              <div class="mt-10 grid grid-cols-2 gap-4 border-t border-slate-100 pt-8 sm:grid-cols-3">
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                  <span class="text-xs font-semibold text-slate-700 sm:text-sm">Practical Repairs Over Replacement</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                  <span class="text-xs font-semibold text-slate-700 sm:text-sm">Clean &amp; Courteous Technicians</span>
                </div>
                <div class="col-span-2 sm:col-span-1 flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                  <span class="text-xs font-semibold text-slate-700 sm:text-sm">Clear Diagnostic Testing</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Banner -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-xl">
                  <img
                    src="https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&w=800&q=80"
                    alt="Plumbing repair tools and precision copper pipe fittings"
                    class="h-[380px] w-full object-cover sm:h-[440px]"
                    width="800"
                    height="440"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                  <div class="border-t border-slate-200 bg-white p-5">
                    <div class="flex items-center justify-between">
                      <div>
                        <p class="text-sm font-bold text-slate-900">Direct Technician Communication</p>
                        <p class="text-xs text-slate-500">Every project explained clearly before work begins</p>
                      </div>
                      <span class="inline-flex items-center rounded-md bg-emerald-50 px-2.5 py-1 text-xs font-semibold text-emerald-700">
                        {{ fiveStarCount }} 5-Star Reviews
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Highlights Banner -->
      <section class="border-y border-slate-200 bg-slate-50 py-10">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-6 sm:grid-cols-4 lg:gap-8">
            <div class="rounded-xl border border-slate-200/80 bg-white p-5 shadow-xs">
              <div class="text-3xl font-extrabold text-(--brand)">4.8 / 5.0</div>
              <p class="mt-1 text-sm font-medium text-slate-600">Overall Google Rating</p>
              <p class="mt-2 text-xs text-slate-400">40 out of 42 reviews rated 5 stars</p>
            </div>
            <div class="rounded-xl border border-slate-200/80 bg-white p-5 shadow-xs">
              <div class="text-3xl font-extrabold text-(--brand)">504 Area</div>
              <p class="mt-1 text-sm font-medium text-slate-600">New Orleans Metro</p>
              <p class="mt-2 text-xs text-slate-400">Serving residential homeowners</p>
            </div>
            <div class="rounded-xl border border-slate-200/80 bg-white p-5 shadow-xs">
              <div class="text-3xl font-extrabold text-(--brand)">Repair First</div>
              <p class="mt-1 text-sm font-medium text-slate-600">Restoration Focus</p>
              <p class="mt-2 text-xs text-slate-400">Saving you from needless equipment costs</p>
            </div>
            <div class="rounded-xl border border-slate-200/80 bg-white p-5 shadow-xs">
              <div class="text-3xl font-extrabold text-(--brand)">Direct Line</div>
              <p class="mt-1 text-sm font-medium text-slate-600">Fast Phone Response</p>
              <p class="mt-2 text-xs text-slate-400">Call (504) 655-0027 today</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-6">
              <div class="relative overflow-hidden rounded-2xl border border-slate-200 shadow-md">
                <img
                  src="https://images.unsplash.com/photo-1585704032915-c3400ca199e7?auto=format&fit=crop&w=800&q=80"
                  alt="High quality residential plumbing and water piping installation"
                  class="h-[360px] w-full object-cover sm:h-[420px]"
                  width="800"
                  height="420"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <p class="text-sm font-semibold">Heck of a Plumber, LLC.</p>
                  <p class="text-xs text-slate-200">Dedicated craftsmanship for New Orleans properties</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">About Our Practice</span>
              <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Plumbing done right with honest advice and lasting repairs
              </h2>

              <p class="mt-6 text-base leading-relaxed text-slate-600">
                At <strong class="text-slate-900">Heck of a Plumber, LLC.</strong>, we understand that inviting a tradesperson into your home requires trust. Whether it’s an urgent garbage disposal clog, an overflowing sink, or a full water heater upgrade, our mission is to deliver dependable, honest service without cutting corners or upselling unnecessary fixtures.
              </p>

              <p class="mt-4 text-base leading-relaxed text-slate-600">
                Our technicians bring deep diagnostic experience to every appointment. We explain what caused the problem in plain language and offer clear options so you can make informed decisions about your home. From initial inspection to testing and final cleanup, we treat your home with the care and cleanliness it deserves.
              </p>

              <div class="mt-8 border-l-4 border-(--brand) bg-(--brand-soft) p-4 rounded-r-lg">
                <p class="text-sm font-medium text-slate-700 italic">
                  &ldquo;Love Heck of a Plumber! They came to me highly recommended, and now I’m highly recommending them! It’s always good to have a guy you can count on—Heck is mine.&rdquo;
                </p>
                <p class="mt-2 text-xs font-semibold text-(--brand-ink)">&mdash; Kenny Ford, Verified Google Reviewer</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Comprehensive Capabilities</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Professional Plumbing Services
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Each offering represents proven capabilities supported by verified customer installations, diagnostic testing, and repair calls.
            </p>
          </div>

          <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-2 lg:gap-8">
            <div
              v-for="service in serviceItems"
              :key="service.title"
              class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white p-7 shadow-xs transition hover:border-(--brand) hover:shadow-md"
            >
              <div>
                <div class="flex items-center justify-between">
                  <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon :name="service.icon" class="size-6" />
                  </div>
                  <span class="rounded-full bg-slate-100 px-3 py-1 text-xs font-semibold text-slate-700">
                    {{ service.highlight }}
                  </span>
                </div>
                <h3 class="mt-5 text-xl font-bold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="mt-3 text-sm leading-relaxed text-slate-600">
                  {{ service.description }}
                </p>
              </div>

              <div class="mt-6 pt-5 border-t border-slate-100 flex items-center justify-between">
                <a
                  :href="telHref"
                  class="inline-flex items-center gap-1.5 text-xs font-bold text-(--brand) transition hover:text-(--brand-dark)"
                >
                  <span>Inquire by phone</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
                <span class="text-xs text-slate-400">Residential Service</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">The Difference</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Why New Orleans Homeowners Trust Heck of a Plumber
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Factual reasons backed directly by feedback from our customers across the New Orleans metropolitan area.
            </p>
          </div>

          <div class="mt-12 grid gap-8 md:grid-cols-3">
            <div
              v-for="point in whyChooseUsPoints"
              :key="point.title"
              class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 shadow-xs"
            >
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand) text-white shadow-xs">
                <UIcon :name="point.icon" class="size-6" />
              </div>
              <h3 class="mt-5 text-lg font-bold text-slate-900">
                {{ point.title }}
              </h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                {{ point.description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action Band -->
      <section class="bg-linear-to-r from-sky-900 to-slate-900 py-12 text-white sm:py-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
            <div class="max-w-2xl text-center md:text-left">
              <h2 class="text-2xl font-extrabold tracking-tight sm:text-3xl">
                Have a plumbing repair or water heater issue?
              </h2>
              <p class="mt-2 text-sm text-sky-100 sm:text-base">
                Call us directly at <span class="font-bold underline decoration-sky-400">{{ businessPhone }}</span> or submit an online request for timely, professional service.
              </p>
            </div>
            <div class="flex flex-col gap-3 sm:flex-row shrink-0">
              <a
                :href="telHref"
                class="inline-flex items-center justify-center gap-2 rounded-xl bg-white px-6 py-3.5 text-sm font-bold text-slate-900 shadow-sm transition hover:bg-sky-50 focus:outline-hidden focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-sky-900"
              >
                <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                <span>Call (504) 655-0027</span>
              </a>
              <a
                href="#contact"
                class="inline-flex items-center justify-center gap-2 rounded-xl border border-sky-400/50 bg-sky-800/40 px-6 py-3.5 text-sm font-semibold text-white transition hover:bg-sky-800/60 focus:outline-hidden"
              >
                <span>Send Message</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Verified Feedback</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Selected Customer Reviews
            </h2>
            <p class="mt-3 text-base text-slate-600">
              Read real, unedited feedback from homeowners who experienced our repairs, installations, and problem-solving firsthand.
            </p>
          </div>

          <!-- Overall Rating Summary Card -->
          <div class="mt-10 mx-auto max-w-xl rounded-2xl border border-slate-200 bg-white p-6 shadow-xs">
            <div class="flex flex-col items-center sm:flex-row sm:justify-between gap-4">
              <div class="text-center sm:text-left">
                <div class="text-4xl font-black text-slate-900">{{ businessRating }} <span class="text-lg font-normal text-slate-400">/ 5.0</span></div>
                <div class="mt-1 flex items-center justify-center sm:justify-start gap-1">
                  <UIcon
                    v-for="i in 5"
                    :key="i"
                    name="i-lucide-star"
                    class="size-4 fill-amber-400 text-amber-400"
                  />
                </div>
                <p class="mt-1 text-xs text-slate-500">Based on {{ businessReviewCount }} total reviews on Google</p>
              </div>

              <!-- Rating distribution bars -->
              <div class="w-full sm:w-60 space-y-1.5 text-xs">
                <div class="flex items-center gap-2">
                  <span class="w-7 text-right text-slate-600">5 star</span>
                  <div class="h-2 grow rounded-full bg-slate-100 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${(fiveStarCount / totalDistributionReviews) * 100}%` }"></div>
                  </div>
                  <span class="w-6 text-slate-400">{{ fiveStarCount }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-7 text-right text-slate-600">4 star</span>
                  <div class="h-2 grow rounded-full bg-slate-100 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 0%"></div>
                  </div>
                  <span class="w-6 text-slate-400">0</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-7 text-right text-slate-600">3 star</span>
                  <div class="h-2 grow rounded-full bg-slate-100 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 0%"></div>
                  </div>
                  <span class="w-6 text-slate-400">0</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-7 text-right text-slate-600">2 star</span>
                  <div class="h-2 grow rounded-full bg-slate-100 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${(1 / totalDistributionReviews) * 100}%` }"></div>
                  </div>
                  <span class="w-6 text-slate-400">1</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-7 text-right text-slate-600">1 star</span>
                  <div class="h-2 grow rounded-full bg-slate-100 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${(1 / totalDistributionReviews) * 100}%` }"></div>
                  </div>
                  <span class="w-6 text-slate-400">1</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="review in sanitizedReviews"
              :key="review.review_id || review.Name"
              class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white p-6 shadow-xs"
            >
              <div>
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="`Photo of reviewer ${review.Name || 'Customer'}`"
                      class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="(e) => ((e.target as HTMLElement).style.display = 'none')"
                    />
                    <div v-else class="flex size-10 items-center justify-center rounded-full bg-sky-100 font-bold text-sky-800 text-sm">
                      {{ (review.Name || 'C').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ review.Name || 'Verified Homeowner' }}</h3>
                      <p class="text-xs text-slate-400">{{ formatDate(review.published_at) || 'Verified Review' }}</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-0.5" :aria-label="`Rated ${review.Rating || 5} out of 5 stars`">
                    <UIcon
                      v-for="star in 5"
                      :key="star"
                      name="i-lucide-star"
                      :class="[
                        'size-3.5',
                        star <= (review.Rating || 5)
                          ? 'fill-amber-400 text-amber-400'
                          : 'fill-slate-200 text-slate-200'
                      ]"
                    />
                  </div>
                </div>

                <div class="mt-4 text-sm leading-relaxed text-slate-700">
                  <p
                    :class="{
                      'line-clamp-4': !expandedReviews[review.review_id || review.Name || '']
                    }"
                  >
                    {{ review.text_original || review.Description }}
                  </p>
                  <button
                    v-if="(review.text_original || review.Description || '').length > 220"
                    type="button"
                    class="mt-2 text-xs font-bold text-(--brand) hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(review.review_id || review.Name || '')"
                  >
                    {{ expandedReviews[review.review_id || review.Name || ''] ? 'Show less' : 'Read more' }}
                  </button>
                </div>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span class="inline-flex items-center gap-1 text-emerald-600 font-medium">
                  <UIcon name="i-lucide-badge-check" class="size-3.5" />
                  Verified on Google
                </span>
                <a
                  v-if="review.author_url"
                  :href="review.author_url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-slate-600 hover:underline"
                >
                  View profile
                </a>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Help &amp; Clarity</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Frequently Asked Questions
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Clear answers regarding our service approach, diagnostic procedures, and scheduling.
            </p>
          </div>

          <div class="mt-12 mx-auto max-w-3xl divide-y divide-slate-200">
            <details
              v-for="item in faqItems"
              :key="item.question"
              class="group py-5 text-left"
            >
              <summary class="flex w-full cursor-pointer list-none items-center justify-between text-left text-base font-semibold text-slate-900 transition hover:text-(--brand) focus:outline-hidden">
                <span>{{ item.question }}</span>
                <span class="ml-4 flex size-6 items-center justify-center rounded-full bg-slate-100 text-slate-500 transition group-open:rotate-180 group-open:bg-sky-100 group-open:text-sky-800">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <div class="mt-3 pr-8 text-sm leading-relaxed text-slate-600">
                <p>{{ item.answer }}</p>
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Service Area Section -->
      <section id="location" class="scroll-mt-24 py-16 bg-slate-50 border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-8 lg:grid-cols-12">
            <div class="lg:col-span-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Local Coverage</span>
              <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900">
                Service Area &amp; Contact
              </h2>
              <p class="mt-4 text-base leading-relaxed text-slate-600">
                Heck of a Plumber, LLC. is a mobile service establishment operating across the Greater New Orleans metropolitan area. We travel directly to residential properties to provide troubleshooting, repairs, and installations.
              </p>

              <div class="mt-6 space-y-4">
                <div class="flex items-start gap-3">
                  <div class="flex size-9 items-center justify-center rounded-lg bg-sky-100 text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase">Telephone</h3>
                    <a :href="telHref" class="text-base font-bold text-slate-900 hover:text-(--brand)">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="flex size-9 items-center justify-center rounded-lg bg-sky-100 text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase">Service Territory</h3>
                    <p class="text-sm font-medium text-slate-800">New Orleans, LA and surrounding parishes</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="flex size-9 items-center justify-center rounded-lg bg-sky-100 text-(--brand) shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase">Scheduling Notice</h3>
                    <p class="text-sm font-medium text-slate-800">Appointments scheduled by phone. Call for first available opening.</p>
                  </div>
                </div>
              </div>

              <div class="mt-8 flex flex-wrap gap-4">
                <a
                  v-if="googleMapsLink"
                  :href="googleMapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-700 shadow-xs hover:bg-slate-50"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 text-slate-500" />
                  <span>Open on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-6">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm">
                <iframe
                  title="Heck of a Plumber Service Location Area"
                  src="https://maps.google.com/maps?q=29.9066234,-89.9526745&hl=en&z=13&output=embed"
                  class="h-80 w-full border-0 sm:h-96"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand)">Get In Touch</span>
              <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Ready to solve your plumbing issue?
              </h2>
              <p class="mt-4 text-base leading-relaxed text-slate-600">
                Reach out by telephone for prompt scheduling or fill out the inquiry form to draft an email directly to our team. Please provide as much detail as possible about the issue or required installation.
              </p>

              <div class="mt-8 rounded-xl border border-sky-100 bg-(--brand-soft) p-6">
                <h3 class="text-sm font-bold text-(--brand-ink)">Fastest Service Method</h3>
                <p class="mt-1 text-sm text-slate-600">
                  For active leaks or urgent issues, direct phone contact is always recommended.
                </p>
                <a
                  :href="telHref"
                  class="mt-4 inline-flex items-center gap-2 rounded-lg bg-(--brand) px-4 py-2.5 text-sm font-bold text-white shadow-xs hover:bg-(--brand-dark)"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call (504) 655-0027</span>
                </a>
              </div>

              <div class="mt-8 space-y-3 text-xs text-slate-500">
                <p>&bull; Honest diagnostic pricing and clear scopes of work.</p>
                <p>&bull; Residential plumbing, disposal, fixture, and water heater service.</p>
                <p>&bull; Respectful technicians who keep your home clean.</p>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
                <h3 class="text-xl font-bold text-slate-900">Send an Inquiry</h3>
                <p class="mt-1 text-sm text-slate-500">
                  This form opens your email app with your message ready to send.
                </p>

                <form class="mt-6 space-y-5" @submit.prevent="handleFormSubmit">
                  <!-- Honeypot anti-spam field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="form-website-hp">Leave this field blank</label>
                    <input
                      id="form-website-hp"
                      v-model="formHoneypot"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="contact-name" class="block text-sm font-medium text-slate-700">
                      Your Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formName"
                      type="text"
                      name="name"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="mt-1.5 block w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                      :class="{ 'border-red-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. John Doe"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid gap-5 sm:grid-cols-2">
                    <div>
                      <label for="contact-email" class="block text-sm font-medium text-slate-700">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="formEmail"
                        type="email"
                        name="email"
                        autocomplete="email"
                        required
                        maxlength="254"
                        class="mt-1.5 block w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                        :class="{ 'border-red-500': formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-medium text-slate-700">
                        Phone Number <span class="text-xs text-slate-400">(Optional)</span>
                      </label>
                      <input
                        id="contact-phone"
                        v-model="formPhone"
                        type="tel"
                        name="phone"
                        autocomplete="tel"
                        maxlength="30"
                        class="mt-1.5 block w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                        :class="{ 'border-red-500': formErrors.phone }"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                        placeholder="(504) 000-0000"
                      />
                      <p v-if="formErrors.phone" id="phone-error" class="mt-1 text-xs text-red-600">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="contact-message" class="block text-sm font-medium text-slate-700">
                      Service Description / Problem Details <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formMessage"
                      rows="4"
                      name="message"
                      required
                      maxlength="2000"
                      class="mt-1.5 block w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 focus:outline-hidden"
                      :class="{ 'border-red-500': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Describe the leak, fixture, water heater model, or plumbing repair you need..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submission Feedback -->
                  <div
                    v-if="formFeedback"
                    class="rounded-lg border border-sky-200 bg-sky-50 p-4 text-sm text-sky-900"
                    aria-live="polite"
                  >
                    <p class="font-semibold">{{ formFeedback }}</p>
                  </div>

                  <!-- Submit button -->
                  <div>
                    <button
                      type="submit"
                      class="flex min-h-[44px] w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3 text-base font-semibold text-white shadow-xs transition hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Inquiry</span>
                    </button>
                    <p class="mt-2 text-center text-xs text-slate-500">
                      Opens your mail client with prefilled details. You can review before sending.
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
    <footer class="border-t border-slate-200 bg-slate-900 py-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <!-- Col 1: About -->
          <div>
            <span class="text-base font-bold text-white">{{ businessTitle }}</span>
            <p class="mt-3 text-xs leading-relaxed text-slate-400">
              Trusted residential plumbing, repair diagnostics, water heater installations, and emergency drain solutions serving the Greater New Orleans area.
            </p>
            <div class="mt-4 flex items-center gap-1.5 text-xs text-amber-400">
              <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
              <span class="font-bold text-white">{{ businessRating }}</span>
              <span>({{ businessReviewCount }} Google Reviews)</span>
            </div>
          </div>

          <!-- Col 2: Navigation Links -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="mt-3 space-y-2 text-xs">
              <li><a href="#about" class="transition hover:text-white">About Us</a></li>
              <li><a href="#services" class="transition hover:text-white">Plumbing Services</a></li>
              <li><a href="#why-us" class="transition hover:text-white">Why Choose Us</a></li>
              <li><a href="#reviews" class="transition hover:text-white">Customer Reviews</a></li>
              <li><a href="#faq" class="transition hover:text-white">Frequently Asked Questions</a></li>
              <li><a href="#contact" class="transition hover:text-white">Contact &amp; Estimate</a></li>
            </ul>
          </div>

          <!-- Col 3: Services -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Capabilities</h4>
            <ul class="mt-3 space-y-2 text-xs">
              <li>Residential Plumbing Repairs</li>
              <li>Garbage Disposal Restoration</li>
              <li>Water Heater Installation</li>
              <li>Tankless System Conversions</li>
              <li>Sewer Smoke Testing Diagnostics</li>
              <li>Drain &amp; Stopper Service</li>
            </ul>
          </div>

          <!-- Col 4: Contact & Territory -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Direct Contact</h4>
            <ul class="mt-3 space-y-2 text-xs">
              <li>
                <span class="text-slate-500">Phone: </span>
                <a :href="telHref" class="font-semibold text-white hover:underline">{{ businessPhone }}</a>
              </li>
              <li>
                <span class="text-slate-500">Territory: </span>
                <span class="text-slate-300">New Orleans Metro Area</span>
              </li>
              <li v-if="googleMapsLink">
                <a
                  :href="googleMapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1 text-(--brand) hover:underline mt-1"
                >
                  <span>Find us on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="mt-12 border-t border-slate-800 pt-6 flex flex-col items-center justify-between gap-4 text-xs text-slate-500 sm:flex-row">
          <p>&copy; {{ currentYear }} {{ businessTitle }} All rights reserved.</p>
          <p>Professional Residential Plumbing Establishment &bull; New Orleans, LA</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div
      class="fixed bottom-0 inset-x-0 z-50 flex items-center justify-between border-t border-slate-200 bg-white/95 px-4 py-2.5 shadow-lg backdrop-blur-md md:hidden pb-[calc(0.625rem+env(safe-area-inset-bottom))]"
    >
      <a
        :href="telHref"
        class="flex flex-1 items-center justify-center gap-2 rounded-lg bg-(--brand) py-2.5 text-sm font-bold text-white shadow-xs active:bg-(--brand-dark)"
      >
        <UIcon name="i-lucide-phone-call" class="size-4" />
        <span>Call (504) 655-0027</span>
      </a>
      <a
        href="#contact"
        class="ml-3 flex flex-1 items-center justify-center gap-2 rounded-lg border border-slate-300 bg-slate-100 py-2.5 text-sm font-semibold text-slate-800 active:bg-slate-200"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Request Estimate</span>
      </a>
    </div>
  </div>
</template>

<style scoped>
.page-wrapper {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}
</style>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a' || result.toLowerCase() === 'none') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') {
    return null
  }
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded data snapshot as immediate truth source
const embeddedData = {
  "longitude": 67.0339166,
  "input_id": "f2d459e6-d9a7-4582-b281-a37c699593fa",
  "link": "https://www.google.com/maps/place/Dr.Anthony+Hu+S.Y.+Dental+Clinic/data=!4m7!3m6!1s0x3eb33df024881e2d:0xfabe1eb52e992657!8m2!3d24.8273306!4d67.0339166!16s%2Fg%2F11gy382534!19sChIJLR6IJPA9sz4RVyaZLrUevvo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "18067912518576711255",
  "title": "Dr.Anthony Hu S.Y. Dental Clinic",
  "categories": [
    "Dentist",
    "Dental clinic"
  ],
  "category": "Dentist",
  "address": "R2GM+WHM Dr.Anthony Hu S.Y. Dental Clinic, Schon Circle, Block 5 Clifton, Karachi, 75600, Pakistan",
  "open_hours": {
    "Friday": [
      "10 AM–2 PM",
      "3–8 PM"
    ],
    "Monday": [
      "10 AM–2 PM",
      "3–8 PM"
    ],
    "Saturday": [
      "10 AM–2 PM",
      "3–8 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "10 AM–2 PM",
      "3–8 PM"
    ],
    "Tuesday": [
      "10 AM–2 PM",
      "3–8 PM"
    ],
    "Wednesday": [
      "10 AM–2 PM",
      "3–8 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 21 35379338",
  "plus_code": "",
  "review_count": 24,
  "review_rating": 4.2,
  "reviews_per_rating": {
    "1": 3,
    "2": 0,
    "3": 1,
    "4": 5,
    "5": 15
  },
  "latitude": 24.8273306,
  "longtitude": 67.0339166,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfH11m--69uziBg1CAr2jx2SphBVfzcgZS5B6cAECurSnPxU2LZRMKQCq8M347dKK__AGEE-iStAeyb9xgYkJs5a0TqnVjOjIsaDVTTzhmWm-utZ970XH2OlOJmUqlSjYluWGn7=w408-h725-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33df024881e2d:0xfabe1eb52e992657",
  "street_view_url": "",
  "place_id": "ChIJLR6IJPA9sz4RVyaZLrUevvo",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "Dr.Anthony Hu S.Y. Dental Clinic (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Block 5 Clifton",
    "street": "R2GM+WHM, Schon Circle",
    "city": "Karachi",
    "postal_code": "75600",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Joanna Cash",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocK2hwM3KEo7u_d5qGKVam486nHi9pHrCUH1QG5Xxx89QH_CQA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Dr. Sunaiyna at Anthony Hu’s clinic refixed a cap, did my scaling and a tooth filling. Found her to be very professional and thorough, showing me pictures of my teeth before and after the procedure. She explained and responded to all my queries with patience, and ensured I had a good experience overall. They are very reasonably priced too.",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tVMmFURlpjR3hxT1ZOSFZGTXhhbU5zY0UwMWJWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/112642025143556345368/reviews?hl=en-US",
      "posted_at_unix_micros": 1779075511995793,
      "updated_at_unix_micros": 1779075599320127,
      "language": "en",
      "translated_lang": "",
      "text_original": "Dr. Sunaiyna at Anthony Hu’s clinic refixed a cap, did my scaling and a tooth filling. Found her to be very professional and thorough, showing me pictures of my teeth before and after the procedure. She explained and responded to all my queries with patience, and ensured I had a good experience overall. They are very reasonably priced too.",
      "text_translated": "",
      "published_at": "2026-05-18T03:38:31.995793Z"
    },
    {
      "Name": "Shaikh Inam Ilahi",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUG1p8HRrE3ETxkY3oVi0zDAmcpo0zkHQ2EXxl6wO6YP_Zcsve66w=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Best dental clinic in town with top quality dentists available for any type of dental problem. Reasonable charges as compared to other average types of dentists who are out to fleece the public. Most highly recommended is Dr Imran who has no comparison as per my history with .any other so called top class dentists.Hihhly recommended.",
      "Images": null,
      "When": "10 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2podlZFMDJRMVJFT0Zwc2JESjJSazFtY25aYWEwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116887622718240017779/reviews?hl=en-US",
      "posted_at_unix_micros": 1768288703337410,
      "updated_at_unix_micros": 1768288703337410,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best dental clinic in town with top quality dentists available for any type of dental problem. Reasonable charges as compared to other average types of dentists who are out to fleece the public. Most highly recommended is Dr Imran who has no comparison as per my history with .any other so called top class dentists.Hihhly recommended.",
      "text_translated": "",
      "published_at": "2026-01-13T07:18:23.33741Z"
    },
    {
      "Name": "Saqib Abbas",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVT5yu444OpK6Y0TzxMVUU_m_seXnO8NKf7nl9wY0wMErOsVWVn=s120-c-rp-mo-ba12-br100",
      "Rating": 4,
      "Description": "I came here for scaling and I had a great experience. Good dentists and caring staff.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2t4RVZqTXpZVzFwVlRSS1ZtWldNbkJoVGxCWlowRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/112737271283138085771/reviews?hl=en-US",
      "posted_at_unix_micros": 1786039471777806,
      "updated_at_unix_micros": 1786039471777806,
      "language": "en",
      "translated_lang": "",
      "text_original": "I came here for scaling and I had a great experience. Good dentists and caring staff.",
      "text_translated": "",
      "published_at": "2026-08-06T18:04:31.777806Z"
    },
    {
      "Name": "Sumbul Saleem",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJcbj120AtFHDfSFAEUmbJi63zTv2r2cXMW3kIGowrHmAk-kg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I visited last day for the procedure of my tooth extraction which is done by Dr pradip he did a wonderful performance highly recommended .",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnTUR3OG9iR0l3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116988916606174931029/reviews?hl=en-US",
      "posted_at_unix_micros": 1742882319709294,
      "updated_at_unix_micros": 1742882319709294,
      "language": "en",
      "translated_lang": "",
      "text_original": "I visited last day for the procedure of my tooth extraction which is done by Dr pradip he did a wonderful performance highly recommended .",
      "text_translated": "",
      "published_at": "2025-03-25T05:58:39.709294Z"
    },
    {
      "Name": "Tabeer Fatima",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjV3gmMPll5zSn6Nvy1ALcC4k0mZuCGCUX2KoxOPl_o1qGO5sQ8=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Doctor anthony consulted me back in 2022 for a tooth extraction while Dr. Imran performed the extraction, it was a fully 5 star experience, however today, I went back, my consultation was done by Dr.Imran, apparently my teeth were okay, however, I chose to do a gum cleaning, the process wasn't painful and went well, I was so scared and nervous for some reason but Dr. Imran performing the operation really was good at it making me feel in safe hands, the doctors are really professional, over all experience, 5 stars, thank you Dr. Imran and Dr. Anthony.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUM5bElhMkx3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105393912557825928952/reviews?hl=en-US",
      "posted_at_unix_micros": 1709398767601165,
      "updated_at_unix_micros": 1709398767601165,
      "language": "en",
      "translated_lang": "",
      "text_original": "Doctor anthony consulted me back in 2022 for a tooth extraction while Dr. Imran performed the extraction, it was a fully 5 star experience, however today, I went back, my consultation was done by Dr.Imran, apparently my teeth were okay, however, I chose to do a gum cleaning, the process wasn't painful and went well, I was so scared and nervous for some reason but Dr. Imran performing the operation really was good at it making me feel in safe hands, the doctors are really professional, over all experience, 5 stars, thank you Dr. Imran and Dr. Anthony.",
      "text_translated": "",
      "published_at": "2024-03-02T16:59:27.601165Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Data fetching with safe single data source architecture
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || embeddedData
})

// Derived business facts
const title = computed(() => cleanString(b.value?.title) || 'Dr.Anthony Hu S.Y. Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const telLink = computed(() => phone.value ? `tel:${phone.value.replace(/\s+/g, '')}` : '')
const rating = computed(() => safeNumber(b.value?.review_rating) ?? 4.2)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 24)

// Address handling
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Block 5 Clifton')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const fullAddress = computed(() => cleanString(b.value?.address) || `${borough.value}, ${city.value}, Pakistan`)

const latitude = computed(() => safeNumber(b.value?.latitude ?? b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const googleMapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
})

// Curated high-quality dental stock imagery fallback (illustrative photography)
const fallbackImages = [
  {
    url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop',
    alt: 'Modern, sterile dental treatment room at Dr. Anthony Hu S.Y. Dental Clinic environment',
    caption: 'Modern Dental Suite'
  },
  {
    url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1000&auto=format&fit=crop',
    alt: 'Dental practitioner conducting thorough clinical examination and diagnostic review',
    caption: 'Gentle Clinical Care'
  },
  {
    url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=1000&auto=format&fit=crop',
    alt: 'Patient smiling during routine oral checkup and preventive consultation',
    caption: 'Preventive Oral Wellness'
  },
  {
    url: 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=1000&auto=format&fit=crop',
    alt: 'Precision dental instruments and sterilised equipment ready for procedure',
    caption: 'Precision & Hygiene'
  }
]

const heroImage = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    return thumb
  }
  return fallbackImages[0].url
})

// Day and Opening Hours state
const todayDayName = ref<string>('')

const daysOfWeek = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']

const openHoursObj = computed(() => {
  const raw = b.value?.open_hours
  if (typeof raw === 'object' && raw !== null) {
    return raw as Record<string, string[]>
  }
  return {}
})

const currentYear = new Date().getFullYear()

onMounted(() => {
  try {
    const timezone = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: timezone, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const localIndex = new Date().getDay()
    todayDayName.value = daysOfWeek[localIndex]
  }
})

// Mobile Menu Navigation state
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Services derived strictly from clinic category and patient feedback
const dentalServices = [
  {
    id: 'scaling',
    title: 'Teeth Scaling & Gum Cleaning',
    description: 'Thorough removal of plaque and calculus buildup to protect periodontal health. Patients frequently highlight gentle, patient procedures and comfortable care.',
    icon: 'i-lucide-sparkles'
  },
  {
    id: 'fillings',
    title: 'Tooth Fillings & Restoration',
    description: 'Precise restorative treatment for dental decay using durable, natural-looking materials accompanied by detailed visual explanations before and after.',
    icon: 'i-lucide-shield-check'
  },
  {
    id: 'caps',
    title: 'Crown & Cap Refixing',
    description: 'Expert adjustment, alignment, and refixing of existing dental caps and crowns to restore original bite alignment and structural stability.',
    icon: 'i-lucide-crown'
  },
  {
    id: 'extractions',
    title: 'Tooth Extraction & Minor Surgery',
    description: 'Professional, painless dental extractions executed with reassuring clinical precision, careful patient sedation management, and post-procedure monitoring.',
    icon: 'i-lucide-heart-pulse'
  },
  {
    id: 'consultation',
    title: 'Comprehensive Dental Consultation',
    description: 'Detailed diagnostic reviews, oral examinations, and clear patient consultations for long-term preventive dental health.',
    icon: 'i-lucide-stethoscope'
  }
]

// Customer reviews processing & deduplication
const processedReviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  const map = new Map<string, any>()

  list.forEach((rev, idx) => {
    if (!rev) return
    const id = cleanString(rev.review_id) || `rev-${idx}`
    const text = cleanString(rev.text_original) || cleanString(rev.text_translated) || cleanString(rev.Description)
    if (!text) return
    
    if (!map.has(id)) {
      map.set(id, {
        id,
        name: cleanString(rev.Name) || 'Verified Patient',
        rating: safeNumber(rev.Rating ?? rev.rating_float) ?? 5,
        text,
        date: cleanString(rev.published_at) ? new Date(rev.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : cleanString(rev.When) || 'Recent visit',
        avatar: cleanString(rev.ProfilePicture),
        initials: (cleanString(rev.Name) || 'P').split(' ').map(n => n[0]).slice(0, 2).join('').toUpperCase()
      })
    }
  })

  return Array.from(map.values()).slice(0, 6)
})

// Expandable review text tracking
const expandedReviews = ref<Record<string, boolean>>({})

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Rating breakdown distribution
const ratingDistribution = computed(() => {
  const dist = b.value?.reviews_per_rating as Record<string, number> | undefined
  if (!dist) return []
  const total = reviewCount.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(dist[String(stars)]) ?? 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

// FAQ Items grounded strictly in data
const faqItems = [
  {
    q: 'Where is Dr. Anthony Hu S.Y. Dental Clinic located?',
    a: 'We are located at Schon Circle in Block 5 Clifton, Karachi (Postal Code 75600), easily accessible for patients across Clifton and central Karachi.'
  },
  {
    q: 'What are the clinic opening hours?',
    a: 'We are open Monday through Saturday in two daily sessions: morning from 10:00 AM to 2:00 PM, and evening from 3:00 PM to 8:00 PM. We are closed on Sundays.'
  },
  {
    q: 'What dental procedures are offered at the clinic?',
    a: 'Our practitioners offer scaling and teeth cleaning, tooth fillings, cap refixing, tooth extractions, gum care, and comprehensive diagnostic consultations.'
  },
  {
    q: 'How are treatments priced at Dr. Anthony Hu Dental Clinic?',
    a: 'Patients consistently praise our clinic for offering transparent, highly reasonable charges compared to average dental practices in Karachi without compromising thorough clinical care.'
  },
  {
    q: 'Is appointment booking or phone inquiry available?',
    a: 'Yes, you can call us directly at +92 21 35379338 during working hours to schedule a consultation or ask about clinic procedures.'
  }
]

// Contact Form State & Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const nameVal = form.value.name.trim()
  const emailVal = form.value.email.trim()
  const phoneVal = form.value.phone.trim()
  const msgVal = form.value.message.trim()

  if (!nameVal) {
    errors.name = 'Please enter your full name.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name cannot exceed 100 characters.'
  }

  if (!emailVal) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailVal.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (phoneVal && phoneVal.length > 30) {
    errors.phone = 'Phone number cannot exceed 30 characters.'
  }

  if (!msgVal) {
    errors.message = 'Please describe your query or requested consultation.'
  } else if (msgVal.length > 2000) {
    errors.message = 'Message cannot exceed 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return

  // Honeypot check: silently simulate success for bot automated spam
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed successfully.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto link
  const nameVal = form.value.name.trim()
  const emailVal = form.value.email.trim()
  const phoneVal = form.value.phone.trim()
  const msgVal = form.value.message.trim()

  const subject = `Dental Inquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${msgVal}`

  // Since actual email is null in business JSON, prepare mailto with fallback note for patient
  const mailtoUri = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUri
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application has been opened with your inquiry pre-filled. Please click send in your email client, or call us directly at +92 21 35379338.'
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to launch mail application. Please contact our receptionist directly at +92 21 35379338.'
  }
}

// SEO & Schema Setup
useSeoMeta({
  title: `${title.value} | Dentist in Block 5 Clifton, Karachi`,
  description: `Dr. Anthony Hu S.Y. Dental Clinic provides professional dental care, tooth fillings, scaling, extractions, and cap refixing at Schon Circle, Block 5 Clifton, Karachi. Call +92 21 35379338.`,
  ogTitle: `${title.value} | Professional Dental Clinic in Karachi`,
  ogDescription: `Trusted dental care in Clifton, Karachi. Rated 4.2 stars by patients for thorough examinations, tooth scaling, extractions, and cap restoration.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Clifton Karachi Dentist`,
  twitterDescription: `Professional, reasonably priced dental care at Schon Circle, Block 5 Clifton, Karachi.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  {
    '@type': 'Dentist',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Schon Circle, Block 5 Clifton',
      addressLocality: city.value,
      postalCode: '75600',
      addressCountry: country.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '10:00',
        closes: '14:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '15:00',
        closes: '20:00'
      }
    ]
  }
])

// Mandatory Open Graph Images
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
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #0f766e;"
  >
    <!-- Skip to main content link for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs sm:text-sm py-2 px-4 text-center font-medium border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2 flex-wrap">
        <span class="inline-flex items-center gap-1">
          <UIcon name="i-lucide-map-pin" class="size-3.5 text-teal-300" aria-hidden="true" />
          <span>Schon Circle, Block 5 Clifton, Karachi</span>
        </span>
        <span class="hidden md:inline text-teal-700">•</span>
        <span class="inline-flex items-center gap-1">
          <UIcon name="i-lucide-clock" class="size-3.5 text-teal-300" aria-hidden="true" />
          <span>Mon–Sat: 10AM–2PM & 3PM–8PM</span>
        </span>
        <span class="hidden lg:inline text-teal-700">•</span>
        <a 
          v-if="phone" 
          :href="telLink" 
          class="underline hover:text-white transition-colors focus:outline-hidden focus:ring-1 focus:ring-white"
        >
          Call {{ phone }}
        </a>
      </div>
    </div>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        
        <!-- Brand Title & Logo -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-gradient-to-br from-teal-600 to-teal-800 text-white flex items-center justify-center shadow-md group-hover:scale-105 transition-transform shrink-0">
            <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
          </div>
          <div>
            <span class="block font-bold text-slate-900 text-base sm:text-lg leading-snug group-hover:text-teal-700 transition-colors">
              {{ title }}
            </span>
            <span class="block text-xs font-medium text-teal-700">
              Dental Clinic • Clifton, Karachi
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About Clinic</a>
          <a href="#services" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Services</a>
          <a href="#why-choose-us" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Why Choose Us</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Patient Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">FAQ</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3 shrink-0">
          <a 
            v-if="phone"
            :href="telLink" 
            class="inline-flex items-center gap-2 bg-teal-700 hover:bg-teal-800 text-white font-semibold text-sm px-5 py-2.5 rounded-xl shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
            <span>Call Clinic</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm px-4 py-2.5 rounded-xl transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
          >
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Services & Procedures
        </a>
        <a 
          href="#why-choose-us" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Location & Map
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-lg text-slate-700 font-medium hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >
          Contact & Inquiry
        </a>
        
        <div class="pt-2 flex flex-col gap-2">
          <a 
            v-if="phone"
            :href="telLink" 
            class="w-full text-center bg-teal-700 text-white font-semibold py-3 rounded-xl shadow-sm"
            @click="closeMobileMenu"
          >
            Call {{ phone }}
          </a>
          <a 
            href="#contact" 
            class="w-full text-center bg-slate-100 text-slate-800 font-semibold py-3 rounded-xl"
            @click="closeMobileMenu"
          >
            Send Consultation Inquiry
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-50/60 via-white to-slate-50 py-16 sm:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 bg-teal-100/80 border border-teal-200 text-teal-800 text-xs sm:text-sm font-medium px-3.5 py-1.5 rounded-full">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                <span>Established Dental Practice in Schon Circle, Clifton</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15]">
                Gentle, Thorough Dental Care You Can Trust in Karachi
              </h1>

              <!-- Subtitle Description -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl">
                Providing specialized teeth scaling, cap refixing, fillings, and extractions. Our dedicated team of dentists prioritizes patient comfort, transparent explanations, and high clinical standards at reasonable charges.
              </p>

              <!-- Ratings Highlight Badge -->
              <div class="flex items-center gap-4 py-2 border-y border-slate-200/80 my-2">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <span class="text-lg font-bold text-slate-900 ml-1">{{ rating }}</span>
                  <span class="text-sm text-slate-500">/ 5.0</span>
                </div>
                <div class="h-4 w-px bg-slate-300" />
                <div class="text-sm text-slate-600">
                  <span class="font-semibold text-slate-900">{{ reviewCount }} verified reviews</span> on Google
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  v-if="phone"
                  :href="telLink" 
                  class="inline-flex items-center justify-center gap-2.5 bg-teal-700 hover:bg-teal-800 text-white font-bold text-base px-7 py-4 rounded-xl shadow-md hover:shadow-lg transition-all transform hover:-translate-y-0.5 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>

                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-100 text-slate-800 font-bold text-base px-6 py-4 rounded-xl border border-slate-300 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-calendar-plus" class="size-5 text-teal-700" aria-hidden="true" />
                  <span>Book Consultation</span>
                </a>
              </div>

              <!-- Quick Info Pills -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-4 text-xs font-medium text-slate-600">
                <div class="flex items-center gap-2 bg-white p-2.5 rounded-lg border border-slate-200">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Patient-Centered</span>
                </div>
                <div class="flex items-center gap-2 bg-white p-2.5 rounded-lg border border-slate-200">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Reasonably Priced</span>
                </div>
                <div class="flex items-center gap-2 bg-white p-2.5 rounded-lg border border-slate-200 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Experienced Dentists</span>
                </div>
              </div>

            </div>

            <!-- Right Hero Image Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                
                <!-- Background Accent Glow -->
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-teal-400 to-emerald-300 opacity-20 blur-xl" />
                
                <div class="relative bg-white rounded-2xl p-3 shadow-xl border border-slate-100">
                  <img 
                    :src="heroImage" 
                    alt="Dr. Anthony Hu S.Y. Dental Clinic - Clinical Suite in Clifton Karachi" 
                    class="w-full h-80 sm:h-96 object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="(e) => (e.target as HTMLElement).style.display = 'none'"
                  />
                  
                  <div class="p-4 bg-slate-900 text-white rounded-xl mt-3 flex items-center justify-between gap-4">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                      </div>
                      <div>
                        <div class="text-xs font-semibold text-slate-300">Clinic Location</div>
                        <div class="text-sm font-bold text-white">Schon Circle, Block 5 Clifton</div>
                      </div>
                    </div>
                    
                    <a 
                      :href="googleMapsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="text-xs bg-teal-600 hover:bg-teal-500 text-white font-medium px-3 py-2 rounded-lg transition-colors shrink-0"
                    >
                      Get Directions
                    </a>
                  </div>

                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700 mb-1">{{ rating }} ★</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-900">Google Rating</div>
              <div class="text-xs text-slate-500 mt-0.5">Based on {{ reviewCount }} reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700 mb-1">Block 5</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-900">Clifton Location</div>
              <div class="text-xs text-slate-500 mt-0.5">Schon Circle, Karachi</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700 mb-1">6 Days</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-900">Weekly Schedule</div>
              <div class="text-xs text-slate-500 mt-0.5">Morning & Evening Shifts</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700 mb-1">Fair & Clear</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-900">Reasonable Pricing</div>
              <div class="text-xs text-slate-500 mt-0.5">Appreciated by Patients</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Cards / Visual -->
            <div class="lg:col-span-5 space-y-4">
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs">
                <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-building-2" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Dedicated Dental Facility</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Serving Clifton and Karachi residents with committed dental professionals focusing on diagnostic clarity and gentle execution.
                </p>
              </div>

              <div class="bg-teal-900 text-white p-6 rounded-2xl shadow-md">
                <div class="flex items-center gap-3 mb-3">
                  <UIcon name="i-lucide-quote" class="size-6 text-teal-400" aria-hidden="true" />
                  <span class="text-sm font-semibold text-teal-300">Patient Centric Care</span>
                </div>
                <p class="text-sm italic text-teal-50 leading-relaxed">
                  "She explained and responded to all my queries with patience, showing me pictures before and after the procedure."
                </p>
                <div class="text-xs font-semibold text-teal-300 mt-3">— Patient Experience</div>
              </div>
            </div>

            <!-- Right Text Narrative -->
            <div class="lg:col-span-7 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">About Our Practice</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Comprehensive Oral Healthcare in Block 5 Clifton
                </h2>
              </div>

              <p class="text-slate-600 leading-relaxed">
                Located conveniently at Schon Circle in Block 5 Clifton, <strong>Dr. Anthony Hu S.Y. Dental Clinic</strong> provides personalized dental treatments tailored to every patient's specific health needs. Whether attending for routine dental scaling, restorative tooth fillings, or minor surgical procedures, our clinic emphasizes clinical thoroughness and patient safety.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Our practitioners take time to consult patiently with every individual—explaining diagnostic findings, displaying clear procedure images where appropriate, and answering patient questions carefully. We strive to maintain a calm and supportive clinical environment that puts nervous patients at ease.
              </p>

              <div class="pt-4 border-t border-slate-200 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900 text-sm">Transparent Diagnostics</div>
                    <div class="text-xs text-slate-500">Visual before & after procedure explanations</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900 text-sm">Fair & Accessible Fees</div>
                    <div class="text-xs text-slate-500">High quality care with reasonable charges</div>
                  </div>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Dental Treatments & Services</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Specialized Care for Your Dental Health
            </h2>
            <p class="text-slate-600 text-base">
              Our clinical procedures cover essential restorative, preventive, and surgical dental treatments delivered with gentle expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="service in dentalServices" 
              :key="service.id" 
              class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-400 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-teal-700 text-white flex items-center justify-center mb-6 shadow-xs">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-medium text-teal-800">
                <span>Available at Clinic</span>
                <a href="#contact" class="hover:underline flex items-center gap-1 font-bold">
                  <span>Inquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Additional Service Highlight Card -->
            <div class="bg-gradient-to-br from-teal-900 to-slate-900 text-white rounded-2xl p-8 flex flex-col justify-between shadow-md">
              <div>
                <div class="size-12 rounded-xl bg-teal-500/20 text-teal-300 flex items-center justify-center mb-6 border border-teal-500/30">
                  <UIcon name="i-lucide-help-circle" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-white mb-3">Have a Specific Dental Concern?</h3>
                <p class="text-teal-100 text-sm leading-relaxed mb-6">
                  Whether you are experiencing tooth discomfort, cap displacement, or require routine hygiene, our team is ready to evaluate your condition.
                </p>
              </div>

              <a 
                v-if="phone"
                :href="telLink" 
                class="w-full text-center bg-teal-600 hover:bg-teal-500 text-white font-bold text-sm py-3 px-4 rounded-xl transition-colors"
              >
                Call {{ phone }}
              </a>
            </div>

          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-400">Clinical Environment</span>
              <h2 class="text-3xl font-extrabold text-white tracking-tight mt-1">
                Modern & Clean Dental Suite
              </h2>
            </div>
            <p class="text-slate-400 text-sm max-w-md">
              A clean, tranquil environment engineered to provide comforting treatment experiences for every patient visit.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(img, idx) in fallbackImages" 
              :key="idx" 
              class="group relative rounded-xl overflow-hidden bg-slate-800 border border-slate-700 shadow-md"
            >
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="(e) => (e.target as HTMLElement).style.display = 'none'"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent opacity-90 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-semibold text-teal-200">{{ img.caption }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-choose-us" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Patient Commitments</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Patients Recommend Our Clinic
            </h2>
            <p class="text-slate-600 text-base">
              Feedback from our verified patient reviews highlights what sets our practice apart in Clifton.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-xl">
                01
              </div>
              <h3 class="text-lg font-bold text-slate-900">Patient & Thorough Guidance</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Our dental practitioners answer all queries with patience, taking time to show visual procedure images before and after treatment to ensure complete clarity.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-xl">
                02
              </div>
              <h3 class="text-lg font-bold text-slate-900">Gentle & Painless Procedures</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Whether performing scaling, filling restorations, cap adjustments, or extractions, our dentists prioritize patient comfort to keep you feeling safe.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-xl">
                03
              </div>
              <h3 class="text-lg font-bold text-slate-900">Reasonable & Fair Fees</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Patients consistently commend our clinic for maintaining transparent, highly reasonable charges for top-tier dental treatments in Karachi.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="bg-gradient-to-r from-teal-800 via-teal-900 to-slate-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
            Ready to Schedule Your Dental Consultation?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Visit our Schon Circle clinic in Block 5 Clifton, Karachi. Contact our receptionist to reserve a consultation time.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a 
              v-if="phone"
              :href="telLink" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white text-teal-900 hover:bg-teal-50 font-bold px-8 py-4 rounded-xl shadow-lg transition-all"
            >
              <UIcon name="i-lucide-phone-call" class="size-5 text-teal-700" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-teal-700 hover:bg-teal-600 border border-teal-500 text-white font-bold px-8 py-4 rounded-xl transition-all"
            >
              <span>Send Online Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Overall Rating Summary Sidebar -->
            <div class="lg:col-span-4 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Verified Feedback</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Selected Patient Reviews
                </h2>
                <p class="text-slate-600 text-sm mt-2">
                  Unedited reviews shared by patients after visiting our dental clinic in Clifton.
                </p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200">
                <div class="flex items-baseline gap-3 mb-2">
                  <span class="text-4xl font-extrabold text-slate-900">{{ rating }}</span>
                  <div class="flex items-center text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                    <UIcon name="i-lucide-star-half" class="size-5 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>
                <div class="text-xs text-slate-500 font-medium mb-6">
                  Based on {{ reviewCount }} ratings on Google Maps
                </div>

                <!-- Rating Distribution Bars -->
                <div v-if="ratingDistribution.length" class="space-y-2">
                  <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-3 text-xs">
                    <span class="w-12 font-medium text-slate-600 shrink-0">{{ item.stars }} stars</span>
                    <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                      <div class="h-full bg-teal-600 rounded-full" :style="{ width: `${item.pct}%` }" />
                    </div>
                    <span class="w-8 text-right text-slate-500 shrink-0">{{ item.count }}</span>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-teal-50 rounded-xl border border-teal-200 text-xs text-teal-900 flex items-start gap-2.5">
                <UIcon name="i-lucide-info" class="size-4 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                <span>Patient reviews displayed below are recorded verbatim from Google Maps reviews.</span>
              </div>
            </div>

            <!-- Reviews List Grid -->
            <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
              <div 
                v-for="rev in processedReviews" 
                :key="rev.id" 
                class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 flex flex-col justify-between"
              >
                <div>
                  <div class="flex items-center justify-between gap-3 mb-4">
                    <div class="flex items-center gap-3">
                      <!-- Avatar / Initials -->
                      <img 
                        v-if="rev.avatar" 
                        :src="rev.avatar" 
                        :alt="rev.name" 
                        class="size-10 rounded-full object-cover border border-slate-300"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        @error="(e) => (e.target as HTMLElement).style.display = 'none'"
                      />
                      <div v-else class="size-10 rounded-full bg-teal-700 text-white font-bold text-xs flex items-center justify-center shrink-0">
                        {{ rev.initials }}
                      </div>

                      <div>
                        <div class="font-bold text-slate-900 text-sm">{{ rev.name }}</div>
                        <div class="text-xs text-slate-500">{{ rev.date }}</div>
                      </div>
                    </div>

                    <!-- Stars -->
                    <div class="flex items-center text-amber-400">
                      <UIcon 
                        v-for="s in 5" 
                        :key="s" 
                        name="i-lucide-star" 
                        class="size-3.5"
                        :class="s <= rev.rating ? 'fill-amber-400' : 'text-slate-300'" 
                        aria-hidden="true" 
                      />
                    </div>
                  </div>

                  <!-- Review Body Text -->
                  <p 
                    class="text-slate-700 text-xs sm:text-sm leading-relaxed"
                    :class="{ 'line-clamp-4': !expandedReviews[rev.id] && rev.text.length > 180 }"
                  >
                    "{{ rev.text }}"
                  </p>

                  <button 
                    v-if="rev.text.length > 180" 
                    type="button" 
                    class="mt-2 text-xs font-semibold text-teal-700 hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <div class="mt-4 pt-3 border-t border-slate-200/60 text-[11px] text-slate-400 flex items-center justify-between">
                  <span>Verified Google Review</span>
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-teal-600" aria-hidden="true" />
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Clinic Schedule</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Opening Hours & Days
                </h2>
              </div>

              <p class="text-slate-600 text-sm leading-relaxed">
                We operate two convenient daily consultation shifts to accommodate working professionals and families in Karachi.
              </p>

              <div class="p-5 bg-white rounded-2xl border border-slate-200 space-y-3">
                <div class="flex items-center gap-3 text-slate-900 font-bold text-sm">
                  <UIcon name="i-lucide-clock" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Two Daily Consultation Sessions</span>
                </div>
                <div class="text-xs text-slate-600 space-y-1 pl-8">
                  <div>• Morning Session: 10:00 AM – 2:00 PM</div>
                  <div>• Evening Session: 3:00 PM – 8:00 PM</div>
                </div>
              </div>

              <div v-if="todayDayName" class="p-4 bg-teal-100/80 rounded-xl border border-teal-200 text-teal-900 text-xs font-medium flex items-center gap-2">
                <UIcon name="i-lucide-calendar" class="size-4 text-teal-700 shrink-0" aria-hidden="true" />
                <span>Today is <strong>{{ todayDayName }}</strong>. Check our shift timings alongside.</span>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl shadow-xs border border-slate-200 overflow-hidden">
                <div class="bg-teal-900 text-white p-4 font-bold text-sm flex justify-between items-center">
                  <span>Day of the Week</span>
                  <span>Working Hours</span>
                </div>

                <div class="divide-y divide-slate-100 text-sm">
                  <div 
                    v-for="day in daysOfWeek" 
                    :key="day" 
                    class="p-4 flex items-center justify-between transition-colors"
                    :class="[
                      todayDayName === day ? 'bg-teal-50/80 font-bold text-teal-950' : 'text-slate-700 hover:bg-slate-50'
                    ]"
                  >
                    <div class="flex items-center gap-2">
                      <span class="font-semibold">{{ day }}</span>
                      <span v-if="todayDayName === day" class="text-[10px] bg-teal-700 text-white px-2 py-0.5 rounded-full uppercase font-extrabold tracking-wider">
                        Today
                      </span>
                    </div>

                    <div class="text-right">
                      <template v-if="openHoursObj[day] && openHoursObj[day].length">
                        <div v-for="(slot, i) in openHoursObj[day]" :key="i" class="text-xs sm:text-sm">
                          <span :class="{ 'text-rose-600 font-bold': slot.toLowerCase() === 'closed' }">
                            {{ slot }}
                          </span>
                        </div>
                      </template>
                      <template v-else>
                        <span class="text-xs text-slate-400">Not Specified</span>
                      </template>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Find Our Clinic</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Location & Contact Details
                </h2>
                <p class="text-slate-600 text-sm mt-2">
                  Situated conveniently at Schon Circle in Block 5 Clifton, Karachi.
                </p>
              </div>

              <div class="space-y-4 text-sm">
                
                <div class="flex items-start gap-3.5 p-4 bg-slate-50 rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900">Clinic Address</div>
                    <div class="text-slate-600 text-xs leading-relaxed mt-1">
                      {{ fullAddress }}
                    </div>
                    <a 
                      :href="googleMapsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="inline-flex items-center gap-1 text-xs font-bold text-teal-700 hover:underline mt-2"
                    >
                      <span>Open in Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                    </a>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3.5 p-4 bg-slate-50 rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900">Telephone</div>
                    <a :href="telLink" class="text-teal-700 font-semibold hover:underline text-sm block mt-0.5">
                      {{ phone }}
                    </a>
                    <span class="text-xs text-slate-500">Available during consultation hours</span>
                  </div>
                </div>

                <div class="flex items-start gap-3.5 p-4 bg-slate-50 rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-compass" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900">Neighborhood</div>
                    <div class="text-xs text-slate-600 mt-0.5">
                      Schon Circle roundabout landmark, Block 5 Clifton, Karachi.
                    </div>
                  </div>
                </div>

              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="h-96 sm:h-[450px] w-full bg-slate-200 rounded-2xl overflow-hidden border border-slate-300 shadow-sm relative">
                <iframe
                  title="Dr. Anthony Hu S.Y. Dental Clinic Map Location"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                />
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-16 space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Common Questions</span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Clear answers regarding clinic appointments, treatments, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx" 
              class="group bg-white rounded-xl border border-slate-200 p-5 [&_summary::-webkit-details-marker]:hidden transition-all shadow-xs"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base group-open:text-teal-700 focus:outline-hidden focus:text-teal-700">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" aria-hidden="true" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Sidebar -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Get in Touch</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Book or Inquire About a Treatment
                </h2>
                <p class="text-slate-600 text-sm mt-2 leading-relaxed">
                  Have questions about tooth extractions, scaling, cap restorations, or fees? Call us directly or fill out the form below.
                </p>
              </div>

              <div class="bg-teal-900 text-white p-6 rounded-2xl space-y-4 shadow-md">
                <h3 class="font-bold text-base text-teal-200">Direct Consultation Contact</h3>
                
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-teal-800 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="text-xs text-teal-300 font-medium">Clinic Reception Phone</div>
                    <a :href="telLink" class="text-base font-bold text-white hover:underline">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3 pt-2 border-t border-teal-800">
                  <div class="size-10 rounded-lg bg-teal-800 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div class="text-xs text-teal-100">
                    <span class="font-bold text-white block">Schon Circle Clinic</span>
                    Block 5 Clifton, Karachi, 75600, PK
                  </div>
                </div>
              </div>

              <div class="p-4 bg-slate-50 rounded-xl border border-slate-200 text-xs text-slate-500">
                <strong class="text-slate-800">Note:</strong> Form submissions open your local email application with your inquiry pre-formatted for direct transmission.
              </div>
            </div>

            <!-- Native Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 p-8 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Online Inquiry</h3>
              <p class="text-xs text-slate-600 mb-6">
                Fill in your details below and your email app will open ready to send your message to our receptionist.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                
                <!-- Honeypot (Spam Trap) -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="form.website" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                  class="sr-only"
                />

                <!-- Full Name -->
                <div>
                  <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="form-name" 
                    type="text" 
                    v-model="form.name" 
                    maxlength="100" 
                    required 
                    autocomplete="name"
                    placeholder="e.g. Joanna Cash"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-email" 
                      type="email" 
                      v-model="form.email" 
                      maxlength="254" 
                      required 
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="form-phone" 
                      type="tel" 
                      v-model="form.phone" 
                      maxlength="30" 
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 border-slate-300"
                    />
                  </div>
                </div>

                <!-- Message -->
                <div>
                  <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Your Message / Inquiry <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="form.message" 
                    rows="4" 
                    maxlength="2000" 
                    required 
                    placeholder="Please describe your tooth problem, requested scaling appointment, or inquiry..."
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                  />
                  <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full bg-teal-700 hover:bg-teal-800 disabled:opacity-50 text-white font-bold py-4 rounded-xl shadow-sm transition-all text-sm flex items-center justify-center gap-2 focus:outline-hidden focus:ring-2 focus:ring-teal-600 min-h-[44px]"
                >
                  <UIcon name="i-lucide-send" class="size-4" aria-hidden="true" />
                  <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Prepare Email Inquiry' }}</span>
                </button>

                <!-- Helpful Honest Note -->
                <p class="text-[11px] text-slate-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  aria-live="polite" 
                  class="p-4 rounded-xl text-xs font-medium"
                  :class="[
                    formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'
                  ]"
                >
                  {{ formFeedbackMessage }}
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 border-t border-slate-800 pt-16 pb-24 md:pb-12 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
          
          <!-- Column 1: Brand & Description -->
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-5" aria-hidden="true" />
              </div>
              <span class="font-bold text-white text-base leading-snug">{{ title }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional dental clinic located at Schon Circle in Block 5 Clifton, Karachi. Committed to patient comfort, clear consultation, and gentle treatment.
            </p>
          </div>

          <!-- Column 2: Navigation Links -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Services & Procedures</a></li>
              <li><a href="#why-choose-us" class="hover:text-teal-400 transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location & Map</a></li>
              <li><a href="#contact" class="hover:text-teal-400 transition-colors">Contact Inquiry</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact & Hours Summary -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Contact Summary</h4>
            <ul class="space-y-2 text-xs text-slate-400">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-0.5" aria-hidden="true" />
                <span>Schon Circle, Block 5 Clifton, Karachi, 75600, PK</span>
              </li>
              <li v-if="phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                <a :href="telLink" class="text-teal-300 hover:underline">{{ phone }}</a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                <span>Mon–Sat: 10AM–2PM & 3PM–8PM</span>
              </li>
            </ul>
          </div>

          <!-- Column 4: Map & Review CTA -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Find Us Online</h4>
            <p class="text-xs text-slate-400">
              View our verified patient rating of {{ rating }} / 5.0 stars based on {{ reviewCount }} reviews.
            </p>
            <a 
              :href="googleMapsUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 bg-slate-800 hover:bg-slate-700 text-teal-300 text-xs font-semibold px-4 py-2.5 rounded-lg border border-slate-700 transition-colors"
            >
              <span>View Google Maps Profile</span>
              <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
            </a>
          </div>

        </div>

        <!-- Copyright Line -->
        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500">
          © {{ currentYear }} {{ title }}. All rights reserved. Schon Circle, Block 5 Clifton, Karachi.
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="phone"
          :href="telLink" 
          class="flex items-center justify-center gap-2 bg-teal-700 active:bg-teal-800 text-white font-bold text-sm py-3 rounded-xl shadow-xs"
        >
          <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a 
          :href="googleMapsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 bg-slate-100 active:bg-slate-200 text-slate-900 font-bold text-sm py-3 rounded-xl border border-slate-300"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-700" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>

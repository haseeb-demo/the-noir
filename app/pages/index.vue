<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const business = {
  title: "The Noir",
  category: "Wedding venue",
  categories: ["Wedding venue"],
  address: "J4W4+HP7 The Noir, Nawaz, Islamabad, Pakistan",
  complete_address: {
    borough: "Nawaz",
    street: "J4W4+HP7",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 300 5554127",
  review_count: 269,
  review_rating: 4.5,
  reviews_per_rating: {
    "1": 12,
    "2": 4,
    "3": 15,
    "4": 44,
    "5": 194
  },
  latitude: 33.6464086,
  longitude: 73.10680049999999,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcSbNyqRqLcqTsjMDlwpGSY3E8E6Y4vx5oxI3xmKffgXnbNpfH__XhvMqK7Cix7qkUvXK-BrpeiOd9HGmrjAKg2WpLI3lgskLxBTJRbLo6LGADv-C0o0bQ40IbPwYsv3Hm-NMvft9XwSUlt=w408-h306-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJlawRLwDr3zgRm0pCkBVLhZg",
  link: "https://www.google.com/maps/place/The+Noir/data=!4m7!3m6!1s0x38dfeb002f11ac95:0x98854b1590424a9b!8m2!3d33.6464086!4d73.1068005!16s%2Fg%2F11x13gxc0p!19sChIJlawRLwDr3zgRm0pCkBVLhZg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Adeel shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKn_XtrhC8XVAxZbhVn8K1FaoCQgkKI4NWvDFZfMNFMh3Nlzg=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Extremely Disappointing Experience – The Noir, Marki Complex (GT Road / Expressway)\n\nI had a very disappointing experience at The Noir. Unfortunately, the food quality was extremely substandard and nowhere near what you would expect from a venue charging such high prices.\n\nThe food did not seem fresh at all. The chicken tikka, BBQ, naan, and almost everything served were of pathetic quality. To make matters worse, flies were flying around in the hall, raising serious concerns about hygiene and food safety.\nMy guests were equally disappointed, and the overall experience was extremely unsatisfactory. When you pay premium prices for an event, you expect quality food, cleanliness, and proper hospitality. Unfortunately, The Noir failed to deliver on all these fronts.\n\nMy sincere advice: Please don't spoil your special occasion by booking The Noir. They charge premium rates but deliver below-standard food and a disappointing experience. I would not recommend this venue to anyone looking for a quality event experience.",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLfUf_zjlzNUE1h8bxjHquXGw6KFa82oC10cfUq0eL_x5PIXBrlhQ7ZXNR2mtFwMpcNHWoFFnSwS_RxX-Men59OyRhUQWIyZHfBydmLKuma9RztMqdl9KXSR58WdGL4tsvDu9FR08dX0bNY4=k-no"],
      published_at: "2026-11-08T13:58:57.565425Z"
    },
    {
      Name: "Irfan Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKDfw53paWFKKrhi2ucp9FNNBC1reD17kcNzdmee752gqq9jg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I, Irfan Ahmed had the pleasure of hosting my event at The Noir Marquee in April 2026, and the experience exceeded all expectations. The entire event was elegantly designed and flawlessly arranged, with great attention to detail from start to finish.\n\nA special thanks to Mr. Sarosh and Ms. Qurat-ul-Ain for their exceptional professionalism, dedication, and support throughout the planning and execution process. Their efforts ensured that everything was perfectly organized and delivered exactly as envisioned.\n\nThe décor was stunning, creating a truly elegant atmosphere, while the food quality was simply outstanding and highly appreciated by all our guests. The hospitality, coordination, and overall service were remarkable.\n\nI highly recommend The Noir Marquee to anyone looking for a premium venue with outstanding event management, beautiful décor, and excellent catering services. Thank you for making our special occasion truly memorable!",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLct3-S84iEBUO6gVE8RymMvDbjEoEmXSY6b5G8ekpkdtsrVl-uWQAIZjdEFgLqUWR6kC3et1tKpNbYe-6xQPzbrQy24bGpXcbrfQwbzly0Z-Ms-YpUkhezE5F6zVOLVRtmIFhKqTQWTzKg=k-no"],
      published_at: "2026-06-15T10:07:17.892323Z"
    },
    {
      Name: "Bilal Atiq",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXfH9mPvVf4f85o4cxlIg7yIAQNrVm6Hzm4PqRPon5qv5luc-Ix=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have done two events at The Noir, and both experiences were really good. The hall is beautiful, the arrangements are great, and the food was also very good. Everything was well managed, and I was really satisfied with the overall service.\n\nSpecial thanks to Sarosh Hassan, the Sales Manager, who was very cooperative and helpful throughout. He made everything easier for us and guided us whenever needed.\n\nHighly recommended for anyone planning an event. I would definitely choose The Noir again!",
      Images: null,
      published_at: "2026-11-08T13:20:31.612035Z"
    },
    {
      Name: "Moiz Saad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVorWJLuVvZQomVaLnl3QMLAL9TH0-LhSKyJ6VzGdzoR1rAl_h3GQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We had an absolutely amazing experience at The Noir Marquee! From the moment we arrived, everything was exceptionally well managed. The decoration was beautiful, elegant and thoughtfully done, creating a truly wonderful atmosphere. The staff deserves special appreciation for being so cooperative, professional and welcoming throughout the event.\n\nThe food was another highlight. Everything, from the starters to the main course, was outstanding in terms of both taste and quality. All our guests thoroughly enjoyed the experience and had nothing but positive things to say.\n\nA huge appreciation to the entire Noir Marquee team for their excellent hospitality, attention to detail and efforts in making the event so memorable. Truly one of the best experiences. Highly recommended!",
      Images: null,
      published_at: "2026-11-09T09:51:47.947976Z"
    },
    {
      Name: "Khurram",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKTvBdnS2ovLvB5IcGYF6fWI8_eqykRUa72xQO8SSzi62G7lA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Heartfelt Appreciation to Noir Marquee for Making My Daughter’s Barat Function Truly Spectacular and Unforgettable.\n\nI would like to express my sincere gratitude to the entire Noir Marquee team for making my daughter’s Barat function on 7th Nov 2026 a truly memorable occasion.\n\nFrom the stunning décor and delicious food to the impeccable service and flawless arrangements, everything was exceptional and exceeded our expectations.\n\nA special word of appreciation goes to Qurat ul Ain, with whom we initially made our booking. Although she resigned shortly after our booking was confirmed, Sariosh stepped in and took complete charge with remarkable professionalism, dedication, and a truly brotherly spirit.\nHis personal involvement, wholehearted support, and genuine concern for ensuring that everything went perfectly were particularly touching.\n\nHe went above and beyond to make sure we felt comfortable and well looked after throughout the arrangements.\n\nI am sincerely thankful to Sariosh for his contributions.\n\nThe outstanding hospitality and professionalism of Noir Marquee have earned our trust and confidence to such an extent that we have decided to hold our future family functions at Noir Marquee as well.\n\nThis is a testament to the wonderful experience we had and the confidence we have in their team.\n\nThank you, Noir Marquee, for turning our daughter’s special day into a beautiful celebration filled with joy, comfort, and cherished memories.\n\nRegards,\nKhurram Inam & Family",
      Images: null,
      published_at: "2026-11-08T21:31:54.161383Z"
    }
  ]
}

const brandStyles = {
  '--brand': '#18181b',
  '--brand-dark': '#09090b',
  '--brand-soft': '#f4f4f5',
  '--brand-ink': '#27272a'
}

const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.country
  ].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return business.address.replace(/\|/g, '').trim()
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const phoneTel = computed(() => {
  return `tel:${business.phone.replace(/[^\d+]/g, '')}`
})

const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – Wedding venue thumbnail` })
  }
  business.user_reviews.forEach((rev) => {
    if (rev.Images) {
      rev.Images.forEach((imgUrl) => {
        if (imgUrl) {
          list.push({ url: imgUrl, alt: `Photo shared by ${rev.Name} in a Google review` })
        }
      })
    }
  })
  return list
})

const accessibilityFeatures = computed(() => {
  const list: string[] = []
  business.about.forEach((group) => {
    group.options.forEach((opt) => {
      if (opt.enabled) list.push(opt.name)
    })
  })
  return list
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  const dist = business.reviews_per_rating
  return Object.keys(dist).sort().reverse().map(stars => {
    const count = dist[stars as keyof typeof dist]
    const percent = Math.round((count / total) * 100)
    return { stars, count, percent }
  })
})

function formatDate(isoDate: string) {
  try {
    const d = new Date(isoDate)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function handleImageError(e: Event) {
  const target = e.target as HTMLElement
  const container = target.closest('div')
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}

useSeoMeta({
  title: `${business.title} | Wedding venue in Islamabad`,
  description: `Discover ${business.title}, a top-rated wedding venue in Islamabad with a ${business.review_rating} star rating from ${business.review_count} reviews. Elegant decor, event management, and catering.`,
  ogTitle: `${business.title} | Wedding venue in Islamabad`,
  ogDescription: `Discover ${business.title}, a top-rated wedding venue in Islamabad with a ${business.review_rating} star rating from ${business.review_count} reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Wedding venue in Islamabad`,
  twitterDescription: `Discover ${business.title}, a top-rated wedding venue in Islamabad with a ${business.review_rating} star rating from ${business.review_count} reviews.`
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

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-zinc-900 selection:text-white" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-2xl font-medium tracking-tight text-zinc-900">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Offerings</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#visit" class="hover:text-zinc-900 transition-colors">Location</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="phoneTel" class="inline-flex items-center justify-center px-4 py-2.5 rounded-full text-sm font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Venue
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900 focus-visible:ring-2 focus-visible:ring-zinc-900 rounded-lg"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-lg font-medium text-zinc-700">
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-zinc-900">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-zinc-900">Offerings</a>
          <a v-if="galleryImages.length > 0" href="#gallery" @click="mobileMenuOpen = false" class="hover:text-zinc-900">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-zinc-900">Reviews</a>
          <a href="#visit" @click="mobileMenuOpen = false" class="hover:text-zinc-900">Location</a>
        </nav>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a :href="phoneTel" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-(--brand) text-white">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Venue
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-zinc-200 text-xs font-medium text-zinc-800 shadow-2xs">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }} rating · {{ business.review_count }} Google reviews</span>
              </div>
              <h1 class="text-4xl sm:text-6xl font-serif font-normal tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty max-w-2xl">
                An exceptional wedding and event venue located in {{ business.complete_address.borough || 'Islamabad' }}, Pakistan. Renowned for elegant decor, seamless event coordination, and dedicated hospitality.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-sm">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions
                </a>
                <a :href="phoneTel" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-medium bg-white border border-zinc-300 text-zinc-800 hover:bg-zinc-50 transition-all shadow-2xs">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  {{ business.phone }}
                </a>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div v-if="business.thumbnail" class="relative aspect-4/3 rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – Wedding venue`"
                  width="800"
                  height="600"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100 [&:not(:first-child)]:border-l-0">
            <div class="px-2">
              <div class="text-2xl font-serif font-semibold text-zinc-900">{{ business.review_rating }} / 5.0</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider font-medium">Google Rating</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-semibold text-zinc-900">{{ business.review_count }}+</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider font-medium">Client Reviews</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-semibold text-zinc-900">Islamabad</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider font-medium">Location</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-semibold text-zinc-900">Accessible</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider font-medium">Facilities</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">About The Venue</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
                Designed for unforgettable celebrations in Islamabad
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Located in the Nawaz area of Islamabad, {{ business.title }} is a premier wedding and event venue dedicated to bringing your special occasions to life. Reviewers consistently highlight our stunning event spaces, professional management, and commitment to creating memorable moments.
              </p>
              <div v-if="accessibilityFeatures.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold text-zinc-900 mb-3">Accessibility Features</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-zinc-600">
                  <li v-for="feat in accessibilityFeatures" :key="feat" class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-zinc-900 shrink-0" />
                    <span>{{ feat }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200 space-y-6">
                <h3 class="font-serif text-xl font-normal text-zinc-900">Venue Highlights</h3>
                <ul class="space-y-4 text-sm text-zinc-700">
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-zinc-900 text-white flex items-center justify-center shrink-0 mt-0.5 text-xs font-medium">1</div>
                    <div>
                      <strong class="font-medium text-zinc-900">Stunning Event Decor:</strong> Highly praised by guests for elegant layouts and ambient atmospheric design.
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-zinc-900 text-white flex items-center justify-center shrink-0 mt-0.5 text-xs font-medium">2</div>
                    <div>
                      <strong class="font-medium text-zinc-900">Dedicated Management:</strong> Professional coordination and helpful support staff to guide your event from start to finish.
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-zinc-900 text-white flex items-center justify-center shrink-0 mt-0.5 text-xs font-medium">3</div>
                    <div>
                      <strong class="font-medium text-zinc-900">Convenient Access:</strong> Fully equipped with wheelchair accessible parking, entrances, and restrooms.
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Offerings / Services -->
      <section id="services" class="py-20 lg:py-32 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">Our Offerings</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
              Wedding & Special Event Services
            </h2>
            <p class="text-zinc-600">
              Tailored event management and magnificent spaces designed to host your most important milestones.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-zinc-900 text-white flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-normal text-zinc-900">Wedding Receptions & Barat Functions</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Spacious and elegantly decorated halls ideal for large family gatherings, weddings, barats, and walimas with comprehensive event coordination.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-zinc-900 text-white flex items-center justify-center">
                <UIcon name="i-lucide-utensils" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-normal text-zinc-900">Event Catering & Hospitality</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Full-service catering options and attentive hospitality teams ensuring your guests enjoy a memorable dining experience.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-32 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">Visual Showcase</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
              Photos & Atmosphere
            </h2>
            <p class="text-zinc-600">
              Photos shared by guests and the venue on Google reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative aspect-4/3 rounded-xl overflow-hidden bg-zinc-100 border border-zinc-200 shadow-2xs">
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="600"
                height="450"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                @error="handleImageError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-32 bg-(--brand-soft) border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">Client Feedback</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
              What Guests Appreciate Most
            </h2>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 space-y-4 shadow-2xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-zinc-700 text-sm italic leading-relaxed">
                "The entire event was elegantly designed and flawlessly arranged, with great attention to detail from start to finish."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Irfan Ahmed, Verified Guest</div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 space-y-4 shadow-2xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-zinc-700 text-sm italic leading-relaxed">
                "The hall is beautiful, the arrangements are great, and everything was well managed. Special thanks to the management for being very cooperative."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Bilal Atiq, Verified Guest</div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 space-y-4 shadow-2xs">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-zinc-700 text-sm italic leading-relaxed">
                "The decoration was beautiful, elegant and thoughtfully done, creating a truly wonderful atmosphere. The staff deserves special appreciation."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Moiz Saad, Verified Guest</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">Google Ratings</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
                Client Reviews & Testimonials
              </h2>
              <div class="flex items-baseline gap-4">
                <span class="text-5xl font-serif font-normal text-zinc-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                  <div class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</div>
                </div>
              </div>

              <!-- Distribution bars -->
              <div class="space-y-2 pt-4">
                <div v-for="bar in ratingDistribution" :key="bar.stars" class="flex items-center gap-3 text-sm text-zinc-600">
                  <span class="w-12 text-right">{{ bar.stars }} star</span>
                  <div class="flex-1 h-2.5 bg-zinc-100 rounded-full overflow-hidden">
                    <div class="h-full bg-zinc-900 rounded-full" :style="{ width: `${bar.percent}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-xs text-zinc-400">{{ bar.count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-zinc-50 p-6 sm:p-8 rounded-2xl border border-zinc-200 space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-medium text-zinc-900">{{ review.Name }}</div>
                      <div class="text-xs text-zinc-400">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                </div>

                <div class="text-zinc-700 text-sm leading-relaxed whitespace-pre-line" :class="{ 'line-clamp-4': !expandedReviews[idx] }">
                  {{ review.Description }}
                </div>

                <button 
                  v-if="review.Description && review.Description.length > 250" 
                  @click="toggleReview(idx)"
                  class="text-xs font-semibold text-zinc-900 hover:underline pt-1 focus-visible:outline-hidden"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div v-if="business.link" class="pt-4 text-center">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-medium border border-zinc-300 text-zinc-800 hover:bg-zinc-50 transition-all">
                  Read all reviews on Google Maps
                  <UIcon name="i-lucide-globe" class="w-4 h-4 ml-2" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Location -->
      <section id="visit" class="py-20 lg:py-32 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-widest text-zinc-400">Location & Contact</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 tracking-tight">
                Visit The Venue
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Conveniently located in Islamabad, we welcome you to visit our venue for consultations and event bookings.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-white border border-zinc-200 flex items-center justify-center shrink-0 text-zinc-900 shadow-2xs">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="font-medium text-zinc-900">Address</div>
                    <div class="text-sm text-zinc-600 mt-0.5">{{ cleanAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-white border border-zinc-200 flex items-center justify-center shrink-0 text-zinc-900 shadow-2xs">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="font-medium text-zinc-900">Phone</div>
                    <a :href="phoneTel" class="text-sm text-zinc-600 hover:text-zinc-900 mt-0.5 block">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-sm">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Open Directions in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-zinc-200 shadow-xl bg-white">
                <iframe 
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA -->
      <section class="py-20 bg-zinc-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-5xl font-serif font-normal tracking-tight">
            Ready to plan your special occasion?
          </h2>
          <p class="text-zinc-400 max-w-xl mx-auto text-lg">
            Get in touch with our team today to discuss your upcoming event, schedule a tour, or check availability.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a :href="phoneTel" class="inline-flex items-center justify-center px-8 py-4 rounded-xl font-medium bg-white text-zinc-900 hover:bg-zinc-100 transition-all shadow-md">
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
              Call {{ business.phone }}
            </a>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 rounded-xl font-medium bg-zinc-800 text-white hover:bg-zinc-700 transition-all border border-zinc-700">
              <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
              Get Directions
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-zinc-200 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="font-serif text-xl font-medium text-zinc-900">{{ business.title }}</div>
            <p class="text-sm text-zinc-600 max-w-sm">
              Premier wedding and event venue located in Islamabad, Pakistan. Dedicated to exceptional service and unforgettable experiences.
            </p>
          </div>
          <div class="space-y-3">
            <div class="text-sm font-semibold text-zinc-900">Navigation</div>
            <ul class="space-y-2 text-sm text-zinc-600">
              <li><a href="#about" class="hover:text-zinc-900">About</a></li>
              <li><a href="#services" class="hover:text-zinc-900">Offerings</a></li>
              <li><a href="#reviews" class="hover:text-zinc-900">Reviews</a></li>
              <li><a href="#visit" class="hover:text-zinc-900">Location</a></li>
            </ul>
          </div>
          <div class="space-y-3">
            <div class="text-sm font-semibold text-zinc-900">Contact</div>
            <ul class="space-y-2 text-sm text-zinc-600">
              <li><a :href="phoneTel" class="hover:text-zinc-900">{{ business.phone }}</a></li>
              <li><span>{{ cleanAddress }}</span></li>
              <li v-if="business.link"><a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-900 underline">View on Google Maps</a></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-100 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <span>Wedding Venue in Islamabad</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

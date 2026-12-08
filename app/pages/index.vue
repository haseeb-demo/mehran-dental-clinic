<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

definePageMeta({
  colorMode: 'light'
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care services in Korangi Industrial Area, Karachi. Committed to painless and high-quality patient treatment.',
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: 'Professional dental care services in Korangi Industrial Area, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Dental Clinic',
  twitterDescription: 'Professional dental care services in Korangi Industrial Area, Karachi.'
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

const nav = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter((r: any) => r && (r.text_original || r.Description))
})

const submitEmail = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const recipient = b.value?.emails?.[0] || 'info@mehrandental.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl tracking-tight text-(--brand)">{{ b?.title || 'Dental Clinic' }}</span>
        
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main id="skip" class="flex-grow">
      <section class="relative bg-(--brand-soft) py-20 px-4 text-center">
        <div class="max-w-3xl mx-auto">
          <h1 class="text-4xl md:text-6xl font-extrabold tracking-tighter mb-6">{{ b?.title || 'Dental Clinic' }}</h1>
          <p class="text-lg md:text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing painless, high-quality dental care to the Karachi community. Your smile is our priority.</p>
          <div class="flex gap-4 justify-center">
            <UButton to="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
            <UButton to="#location" variant="outline" size="lg">Get Directions</UButton>
          </div>
          <div v-if="b?.review_rating" class="mt-8 flex items-center justify-center gap-2">
            <UIcon name="i-lucide-star" class="text-yellow-400" />
            <span class="font-semibold">{{ b.review_rating }} / 5 ({{ b.review_count }} reviews)</span>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 px-4 max-w-5xl mx-auto grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Expert Dental Care</h2>
          <p class="text-slate-600 mb-4 leading-relaxed">
            Located in Korangi Industrial Area, Karachi, our clinic is dedicated to providing modern dental solutions. 
            We focus on painless procedures, hygiene, and patient comfort.
          </p>
          <UBadge variant="soft" color="cyan" class="px-3 py-1">Serving Karachi Residents</UBadge>
        </div>
        <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Dental Clinic" class="rounded-2xl shadow-lg w-full aspect-video object-cover" referrerpolicy="no-referrer" />
      </section>

      <section id="reviews" class="py-20 px-4 bg-slate-50">
        <div class="max-w-5xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews.slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                <div>
                  <div class="font-semibold text-sm">{{ review.Name }}</div>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 italic text-sm">{{ review.text_original || review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-12 text-center">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="text-xl font-semibold mb-6">Get in touch</h3>
            <ul class="space-y-4">
              <li class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street || b?.address }}</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</li>
            </ul>
          </div>
          <form @submit.prevent="submitEmail" class="space-y-4 bg-white p-6 border border-slate-100 rounded-xl shadow-sm">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border border-slate-300 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-slate-300 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border border-slate-300 rounded-md h-32"></textarea>
            </div>
            <input type="hidden" name="website" tabindex="-1" aria-hidden="true" />
            <button type="submit" class="w-full bg-(--brand) text-white font-bold py-3 rounded-md hover:bg-(--brand-dark)">Send via Email App</button>
            <p class="text-xs text-slate-500 text-center">This form opens your email app with your message ready to send.</p>
            <div v-if="formStatus === 'success'" class="text-sm text-green-600 mt-2">Your email app should have opened. If not, contact us directly at our listed phone.</div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-slate-900 text-slate-400 text-sm text-center">
      <p>&copy; {{ currentYear }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) justify-center">Call Now</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" variant="outline" class="flex-1 justify-center">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>

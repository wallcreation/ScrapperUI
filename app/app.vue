<script setup lang="ts">
/**
 * ScrapperUI - A web interface for scraping quotes from BrainyQuote
 * 
 * This component provides a user interface to:
 * - Input a topic to search for quotes
 * - Start/stop the scraping process
 * - View scraped quotes in real-time
 * - Download quotes in JSON or CSV format
 * 
 * The app communicates with a backend server via WebSocket for real-time updates
 * and REST API for job control.
 */

import { ref, onUnmounted } from 'vue'

// Reactive state variables
const url = ref('') // The generated URL for the quotes topic
const topics = ref('') // User input for the topic to search
const job_id = ref('') // Current job ID for the scraping process
const is_launched = ref(false) // Whether a scraping job is currently running
const is_loading = ref(false) // Loading state for async operations

// Message log for displaying status updates and errors
const messages = ref<{ type: 'info' | 'error' | 'end'; text: string }[]>([])

// Collection of scraped quotes with their metadata
const quotes = ref<{
  quote: string      // The actual quote text
  author: string     // Author of the quote
  image_url: string  // URL to an image related to the quote
  quote_url: string  // URL to the original quote on BrainyQuote
}[]>([])

// Current display state for the main status message
const display = ref({
  type: 'info',      // Can be 'info', 'error', or 'end'
  message: 'Information'  // The status message to display
})

// UI state for the download modal
const showDownloadModal = ref(false)

// WebSocket connection for real-time updates
let socket: WebSocket | null = null

/**
 * Handles incoming messages from the WebSocket connection
 * @param {Object} data - The message data received from the WebSocket
 * @param {string} data.type - The type of message ('quote', 'info', 'error', 'end')
 * @param {Object} [data.data] - Quote data (only for 'quote' type)
 * @param {string} [data.message] - Status/error message (for 'info', 'error', 'end' types)
 */
function comManager(data: { type: string; data?: any; message?: string }) {
  switch (data.type) {
    case 'quote':
      // Add new quote to the collection
      if (data.data) {
        quotes.value.push(data.data)
      }
      break
    case 'info':
    case 'error':
    case 'end':
      // Update status messages and display
      const message = data.message || 'Message received'
      messages.value.push({ type: data.type, text: message })
      display.value = {
        type: data.type,
        message: message
      }
      break
    default:
      // Handle unknown message types
      messages.value.push({ type: 'info', text: `Message reçu: ${data.type}` })
  }
}

/**
 * Generates a BrainyQuote URL based on the provided topic text
 * @param {string} text - The topic to search for quotes
 */
function urlBuilder(text: string) {
  // Format the text to be URL-friendly (lowercase, spaces to hyphens)
  const formatted = text.trim().toLowerCase().replace(/\s+/g, '-')
  url.value = `https://www.brainyquote.com/topics/${formatted}-quotes`
}

/**
 * Toggles the scraping job on/off
 * Handles both starting a new job and stopping an existing one
 */
async function startStopJob() {
  is_loading.value = true

  try {
    if (is_launched.value) {
      // Stop the currently running job
      socket?.close()
      const data = await $fetch("http://localhost:8000/jobs/stop", {
        method: "POST",
        body: { job_id: job_id.value }
      })

      if (data?.job_id) {
        job_id.value = data.job_id
        is_launched.value = false
        messages.value.push({ type: 'info', text: 'Job arrêté' })
        display.value = { type: 'info', message: 'Job arrêté avec succès' }
      } else {
        throw new Error("Erreur lors de l'arrêt du job")
      }
    } else {
      // Start a new job
      if (!topics.value.trim()) {
        throw new Error("Veuillez entrer un thème valide")
      }

      // Start a new scraping job via the API
      const data = await $fetch("http://localhost:8000/jobs/start", {
        method: "POST",
        body: { topics: topics.value }
      })

      if (!data?.job_id) {
        throw new Error("Erreur lors du lancement du job")
      }

      // Reset state for new job
      messages.value = []
      quotes.value = []
      job_id.value = data.job_id
      is_launched.value = true
      messages.value.push({ type: 'info', text: 'Job démarré' })
      display.value = { type: 'info', message: 'Job démarré avec succès' }

      // Set up WebSocket for real-time updates
      socket = new WebSocket(`ws://localhost:8000/jobs/${data.job_id}/monitor`)

      socket.onopen = () => console.log("WebSocket connected")

      socket.onmessage = (event) => {
        try {
          const json = JSON.parse(event.data)
          comManager(json)
        } catch (e) {
          console.error("Error parsing WebSocket JSON:", e)
        }
      }

      socket.onerror = (e) => {
        console.error("WebSocket error:", e)
        messages.value.push({ type: 'error', text: 'Erreur au niveau du WebSocket' })
      }

      socket.onclose = () => {
        console.log("WebSocket closed")
        messages.value.push({ type: 'end', text: 'WebSocket fermé' })
        is_launched.value = false
      }
    }
  } catch (err: any) {
    // Handle any errors that occur during job control
    const errorMessage = err?.message || 'Une erreur est survenue'
    display.value = {
      type: 'error',
      message: errorMessage
    }
    messages.value.push({ type: 'error', text: `Erreur: ${errorMessage}` })
  } finally {
    is_loading.value = false
  }
}

/**
 * Downloads the collected quotes in the specified format
 * @param {'json' | 'csv'} format - The file format to download ('json' or 'csv')
 */
function downloadQuotes(format: 'json' | 'csv') {
  // Don't proceed if there are no quotes to download
  if (!quotes.value.length) return

  const fileName = `quotes.${format}`
  let content = ''

  // Format content based on the selected format
  if (format === 'json') {
    // Pretty-print JSON with 2-space indentation
    content = JSON.stringify(quotes.value, null, 2)
  } else {
    // Format as CSV with proper escaping
    const header = ['quote', 'author', 'image_url', 'quote_url']
    const rows = quotes.value.map(quote =>
      [quote.quote, quote.author, quote.image_url, quote.quote_url].map(field =>
        `"${String(field).replace(/"/g, '""')}"` // Escape quotes in CSV
      ).join(',')
    )
    content = [header.join(','), ...rows].join('\n')
  }

  // Create a download link and trigger the download
  const blob = new Blob([content], { type: 'text/plain;charset=utf-8' })
  const url = URL.createObjectURL(blob)

  const link = document.createElement('a')
  link.href = url
  link.download = fileName
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
  URL.revokeObjectURL(url)

  // Close the download modal after download starts
  showDownloadModal.value = false
}

// Clean up WebSocket connection when component is unmounted
onUnmounted(() => {
  socket?.close()
})
</script>

<template>
  <div class="flex flex-col h-screen">
    <header class="w-full p-5 bg-[#3C3D37] text-center text-[#ECDFCC]">
      <h1 class="text-3xl font-bold">Scrapper UI</h1>
    </header>

    <main class="w-full flex-grow bg-[#181C14] text-[#ECDFCC] overflow-y-auto">
      <div class="p-5 space-y-4 flex flex-col items-center justify-center">
        <h2 class="text-xl text-center">Entrez le thème à scraper</h2>

        <input
          type="text"
          class="p-2 m-2 border-2 border-[#3C3D37] rounded-lg outline-none focus:border-[#ECDFCC]"
          @input="urlBuilder(topics)"
          v-model="topics"
        />

        <p class="text-sm text-[#697565]" v-if="topics">{{ url }}</p>

        <button
          class="bg-[#3C3D37] text-[#ECDFCC] p-2 rounded-lg hover:bg-[#ECDFCC] hover:text-[#181C14]"
          @click="startStopJob"
          :disabled="is_loading"
        >
          {{ is_launched ? 'Arrêter' : 'Commencer' }}
        </button>

        <div v-if="is_loading" class="text-sm text-[#ECDFCC] animate-pulse">
          Chargement en cours...
        </div>
      </div>

      <div class="p-4 space-y-2">
        <h2>État : <strong>{{ is_launched ? 'En cours' : 'Arrêté' }}</strong></h2>

        <p
          class="border p-2 rounded-lg"
          :class="{
            'text-[#D84040]': display.type === 'error',
            'text-[#ECDFCC]': display.type === 'info',
            'text-[#85E37D]': display.type === 'end'
          }"
        >
          {{ display.message }}
        </p>

        <!-- Messages -->
        <div class="mt-4 max-h-48 overflow-y-auto px-2 space-y-1">
          <div
            v-for="(msg, index) in messages"
            :key="index"
            class="message-item border-l-4 pl-2 text-sm"
            :class="{
              'border-[#D84040] text-[#D84040]': msg.type === 'error',
              'border-[#85E37D] text-[#85E37D]': msg.type === 'end',
              'border-[#ECDFCC] text-[#ECDFCC]': msg.type === 'info'
            }"
          >
            {{ msg.text }}
          </div>
        </div>

        <!-- Télécharger les citations -->
        <div v-if="quotes.length" class="flex justify-end px-6">
          <button
            @click="showDownloadModal = true"
            class="mt-2 bg-[#3C3D37] text-[#ECDFCC] px-4 py-2 rounded-lg hover:bg-[#ECDFCC] hover:text-[#181C14]"
          >
            Télécharger
          </button>
        </div>

        <!-- Quotes -->
        <div v-if="quotes.length" class="mt-6 px-4 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <div
            v-for="(q, index) in quotes"
            :key="index"
            class="bg-[#2A2E22] p-4 rounded-lg shadow-lg transition-transform hover:scale-[1.02] duration-200"
          >
            <div class="text-sm italic text-[#ECDFCC] mb-2">"{{ q.quote }}"</div>
            <div class="text-xs text-[#A5A68F] mb-2">— {{ q.author }}</div>

            <div v-if="q.image_url" class="w-full h-40 overflow-hidden rounded mb-2">
              <img :src="q.image_url" alt="Quote image" class="w-full h-full object-cover" />
            </div>

            <a
              :href="q.quote_url"
              target="_blank"
              class="text-xs underline text-[#B5E853] hover:text-[#A1DB3B]"
            >
              Voir la citation originale
            </a>
          </div>
        </div>
      </div>
    </main>

    <!-- Modale de téléchargement -->
    <div
      v-if="showDownloadModal"
      class="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center z-50"
    >
      <div class="bg-[#2A2E22] p-6 rounded-lg shadow-lg w-80 text-center">
        <h3 class="text-lg mb-4">Télécharger les citations</h3>
        <p class="text-sm text-[#A5A68F] mb-4">Choisissez un format :</p>
        <div class="space-x-4">
          <button
            class="bg-[#3C3D37] text-[#ECDFCC] px-4 py-2 rounded hover:bg-[#ECDFCC] hover:text-[#181C14]"
            @click="downloadQuotes('json')"
          >
            JSON
          </button>
          <button
            class="bg-[#3C3D37] text-[#ECDFCC] px-4 py-2 rounded hover:bg-[#ECDFCC] hover:text-[#181C14]"
            @click="downloadQuotes('csv')"
          >
            CSV
          </button>
        </div>
        <button
          class="mt-6 text-sm text-[#697565] hover:underline"
          @click="showDownloadModal = false"
        >
          Annuler
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message-item {
  animation: fadeIn 0.3s ease-in;
}
</style>

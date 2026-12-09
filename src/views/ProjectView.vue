<script setup>
import { computed, inject } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const items = inject('items')

const project = computed(() => items.find(item => item.id === Number(route.params.id)))
</script>

<template>
  <div v-if="project" class="w-full max-w-4xl">
    <h1 class="text-4xl font-bold mb-8">{{ project.title }}</h1>
    <img :src="project.image" :alt="project.title" class="w-full h-auto rounded-lg mb-4" />
    <p class="mb-8">{{ project.description }}</p>
    <RouterLink to="/portfolio" class="inline-block bg-black text-white px-4 py-2 rounded hover:opacity-80">
      Torna al portfolio
    </RouterLink>
  </div>
  <div v-else>
    <h1 class="text-4xl font-bold mb-8">Progetto non trovato</h1>
    <RouterLink to="/portfolio" class="underline hover:no-underline">Torna al portfolio</RouterLink>
  </div>
</template>

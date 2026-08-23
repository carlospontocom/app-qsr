<template>
  <q-item
    clickable
    :tag="isExternal ? 'a' : 'router-link'"
    :to="!isExternal ? props.link : undefined"
    :href="isExternal ? props.link : undefined"
    :target="isExternal ? '_blank' : undefined"
  >
    <q-item-section avatar>
      <q-icon :name="props.icon || 'link'" />
    </q-item-section>
    <q-item-section>
      <q-item-label>{{ props.label }}</q-item-label>
      <q-item-label caption>{{ props.caption }}</q-item-label>
    </q-item-section>
  </q-item>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  label: {
    type: String,
    required: true
  },
  caption: {
    type: String,
    default: ''
  },
  link: {
    type: String,
    default: '#'
  },
  icon: {
    type: String,
    default: ''
  }
})

// Verifica se o link é externo (começa com http)
const isExternal = computed(() => /^https?:\/\//.test(props.link))
</script>

<template>
  <component :is="tag" class="texto-dinamico">
    <slot />
  </component>
</template>

<script setup>
import { computed, resolveDynamicComponent } from 'vue'

const props = defineProps({
  as: {
    type: String,
    default: 'p', // padrão é parágrafo
    validator: (value) => ['h1','h2','h3','h4','h5','h6','p'].includes(value)
  }
})

// resolve qual tag usar dinamicamente
const tag = computed(() => resolveDynamicComponent(props.as))
</script>

<style scoped>
h1{
  font-size:3rem;
  font-weight:800;
}

h1,h2,h3,h4,h5,h6,p{
  line-height:120%;
  margin:0;
  padding:0;
}
</style>

<template>
  <q-input
    :type="type"
    :model-value="modelValue"
    :rules="rules"
    @update:model-value="$emit('update:modelValue', $event)"
    :placeholder="placeholder"
    outlined
  />
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  type: {
    type: String,
    default: 'text'
  },
  modelValue: {
    type: String,
    default: ''
  },
  rules: {
    type: Array,
    default: () => []
  },
  placeholder: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])
</script>

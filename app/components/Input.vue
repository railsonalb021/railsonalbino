<script setup lang="ts">
defineProps({
  id: { type: String, required: true },
  label: { type: String, required: true },
  type: { type: String, default: 'text' },
  placeholder: { type: String, default: '' },
})

const model = defineModel<string>()
</script>

<template>
  <div>
    <label :for="id" class="block text-sm font-medium text-black">{{ label }}</label>

    <input
      :id
      v-model="model"
      :type
      :placeholder
      class="mt-1 inline-flex w-full items-center rounded-lg border bg-black/10 p-3 text-xs leading-none text-black shadow-sm outline-none focus:shadow-[0_0_0_2px] focus:shadow-black"
    >
  </div>
</template>
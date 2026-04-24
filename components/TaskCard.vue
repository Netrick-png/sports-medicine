<template>
  <NuxtLink :to="`/tasks/${task.id}`" class="block">
    <div class="bg-white rounded-xl p-6 shadow-sm hover:shadow-md transition-shadow border border-gray-200">
      <div class="flex justify-between items-start mb-3">
        <h3 class="font-semibold text-lg text-gray-900">{{ task.title }}</h3>
        <span :class="difficultyClass">{{ task.difficulty }}</span>
      </div>
      <div class="text-sm text-gray-600 mb-4">{{ task.category }}</div>
      <div class="flex justify-between text-sm">
        <span class="text-gray-500">👤 {{ task.solved }} решений</span>
        <span class="text-green-600">{{ task.successRate }}% успеха</span>
      </div>
    </div>
  </NuxtLink>
</template>

<script setup>
const props = defineProps({
  task: Object
})

const difficultyClass = computed(() => {
  const base = 'px-2 py-1 rounded text-xs font-medium'
  if (props.task.difficulty === 'Легкая') return `${base} bg-green-100 text-green-800`
  if (props.task.difficulty === 'Средняя') return `${base} bg-yellow-100 text-yellow-800`
  return `${base} bg-red-100 text-red-800`
})
</script>
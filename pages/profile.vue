<template>
  <div class="max-w-4xl mx-auto px-4 py-8">
    <div class="bg-white rounded-xl p-8 shadow-sm">
      <div class="flex items-center space-x-4 mb-6">
        <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center">
          <span class="text-blue-600 text-3xl font-medium">ИИ</span>
        </div>
        <div>
          <h1 class="text-2xl font-bold text-gray-900">Иван Иванов</h1>
          <p class="text-gray-600">Интерн</p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
        <div class="text-center p-4 bg-gray-50 rounded-lg">
          <div class="text-2xl font-bold text-gray-900">47</div>
          <div class="text-gray-600">Решено задач</div>
        </div>
        <div class="text-center p-4 bg-gray-50 rounded-lg">
          <div class="text-2xl font-bold text-gray-900">1,847</div>
          <div class="text-gray-600">Рейтинг</div>
        </div>
        <div class="text-center p-4 bg-gray-50 rounded-lg">
          <div class="text-2xl font-bold text-gray-900">4</div>
          <div class="text-gray-600">Место в рейтинге</div>
        </div>
      </div>

      <h2 class="text-xl font-semibold mb-4">Последняя активность</h2>
      <div class="space-y-3">
        <div v-for="activity in activities" :key="activity.id" class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
          <div>
            <p class="font-medium">{{ activity.task }}</p>
            <p class="text-sm text-gray-600">{{ activity.date }}</p>
          </div>
          <span :class="activity.status === 'Решено' ? 'text-green-600' : 'text-red-600'">
            {{ activity.status }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const activities = ref([
  { id: 1, task: 'Острый аппендицит', date: '23.04.2026', status: 'Решено' },
  { id: 2, task: 'Инфаркт миокарда', date: '22.04.2026', status: 'Не решено' },
  { id: 3, task: 'Пневмония', date: '21.04.2026', status: 'Решено' }
])
</script>
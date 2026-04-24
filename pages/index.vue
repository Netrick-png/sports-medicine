<template>
  <div class="max-w-7xl mx-auto px-4 py-8">
    <div class="bg-gradient-to-r from-blue-600 to-blue-800 rounded-2xl p-8 mb-8 text-white">
      <h1 class="text-3xl font-bold mb-2">Тренируйте врачебные навыки</h1>
      <p class="text-blue-100 mb-4">Решайте клинические задачи, соревнуйтесь с коллегами и повышайте квалификацию</p>
      <NuxtLink to="/tasks" class="inline-block bg-white text-blue-600 px-6 py-2 rounded-lg font-semibold hover:bg-blue-50">
        Начать тренировку
      </NuxtLink>
    </div>

    <!-- Статистика -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
      <div class="bg-white rounded-xl p-6 shadow-sm">
        <div class="text-3xl mb-2">📊</div>
        <div class="text-2xl font-bold text-gray-900">{{ userStats.solved }}</div>
        <div class="text-gray-600">Решено задач</div>
      </div>
      <div class="bg-white rounded-xl p-6 shadow-sm">
        <div class="text-3xl mb-2">⭐</div>
        <div class="text-2xl font-bold text-gray-900">{{ userStats.rating }}</div>
        <div class="text-gray-600">Рейтинг</div>
      </div>
      <div class="bg-white rounded-xl p-6 shadow-sm">
        <div class="text-3xl mb-2">🏆</div>
        <div class="text-2xl font-bold text-gray-900">{{ userStats.place }}</div>
        <div class="text-gray-600">Место в рейтинге</div>
      </div>
    </div>

    <!-- Последние задачи -->
    <div class="mb-8">
      <div class="flex justify-between items-center mb-4">
        <h2 class="text-2xl font-bold text-gray-900">Рекомендуемые задачи</h2>
        <NuxtLink to="/tasks" class="text-blue-600 hover:underline">Все задачи →</NuxtLink>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <TaskCard v-for="task in recentTasks" :key="task.id" :task="task" />
      </div>
    </div>

    <!-- Топ врачей -->
    <div>
      <div class="flex justify-between items-center mb-4">
        <h2 class="text-2xl font-bold text-gray-900">Топ врачей</h2>
        <NuxtLink to="/rating" class="text-blue-600 hover:underline">Полный рейтинг →</NuxtLink>
      </div>
      <div class="bg-white rounded-xl shadow-sm overflow-hidden">
        <table class="w-full">
          <thead class="bg-gray-50 border-b">
            <tr>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Место</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Врач</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Специализация</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Рейтинг</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Задач</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200">
            <tr v-for="doctor in topDoctors" :key="doctor.id" class="hover:bg-gray-50">
              <td class="px-6 py-4">
                <span :class="getRankClass(doctor.rank)">{{ doctor.rank }}</span>
              </td>
              <td class="px-6 py-4 font-medium text-gray-900">{{ doctor.name }}</td>
              <td class="px-6 py-4 text-gray-600">{{ doctor.specialization }}</td>
              <td class="px-6 py-4 font-semibold text-blue-600">{{ doctor.rating }}</td>
              <td class="px-6 py-4 text-gray-600">{{ doctor.solved }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
const userStats = ref({
  solved: 47,
  rating: 1847,
  place: 4
})

const recentTasks = ref([
  {
    id: 1,
    title: 'Острый аппендицит',
    difficulty: 'Средняя',
    category: 'Хирургия',
    solved: 234,
    successRate: 76
  },
  {
    id: 2,
    title: 'Инфаркт миокарда',
    difficulty: 'Сложная',
    category: 'Кардиология',
    solved: 156,
    successRate: 58
  },
  {
    id: 3,
    title: 'Пневмония',
    difficulty: 'Легкая',
    category: 'Пульмонология',
    solved: 892,
    successRate: 89
  }
])

const topDoctors = ref([
  { id: 1, rank: 1, name: 'Матвей Копнин', specialization: 'Кардиология', rating: 2847, solved: 156 },
  { id: 2, rank: 2, name: 'Глеб Лятохов', specialization: 'Хирургия', rating: 2721, solved: 143 },
  { id: 3, rank: 3, name: 'Алексей Карлов', specialization: 'Терапия', rating: 2593, solved: 138 },
  { id: 4, rank: 4, name: 'Вы', specialization: 'Терапия', rating: 1847, solved: 47 },
])

const getRankClass = (rank) => {
  if (rank === 1) return 'text-2xl'
  if (rank === 2) return 'text-xl'
  if (rank === 3) return 'text-lg'
  return 'text-base text-gray-600'
}
</script>
<template>
  <div class="max-w-7xl mx-auto px-4 py-8">
    <h1 class="text-3xl font-bold text-gray-900 mb-6">Рейтинг врачей</h1>
    
    <div class="bg-white rounded-xl shadow-sm overflow-hidden">
      <table class="w-full">
        <thead class="bg-gray-50 border-b">
          <tr>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Место</th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Врач</th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Специализация</th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Рейтинг</th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Решено задач</th>
            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Успешность</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-200">
          <tr v-for="doctor in doctors" :key="doctor.id" 
              :class="{'bg-blue-50': doctor.id === currentUserId}">
            <td class="px-6 py-4">
              <span :class="getRankClass(doctor.rank)">{{ doctor.rank }}</span>
            </td>
            <td class="px-6 py-4">
              <div class="flex items-center">
                <div class="w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center mr-3">
                  <span class="text-blue-600 font-medium">{{ doctor.initials }}</span>
                </div>
                <span class="font-medium text-gray-900">{{ doctor.name }}</span>
              </div>
            </td>
            <td class="px-6 py-4 text-gray-600">{{ doctor.specialization }}</td>
            <td class="px-6 py-4 font-semibold text-blue-600">{{ doctor.rating }}</td>
            <td class="px-6 py-4 text-gray-600">{{ doctor.solved }}</td>
            <td class="px-6 py-4">
              <div class="flex items-center">
                <div class="w-16 bg-gray-200 rounded-full h-2 mr-2">
                  <div class="bg-green-600 h-2 rounded-full" :style="{width: doctor.successRate + '%'}"></div>
                </div>
                <span class="text-sm text-gray-600">{{ doctor.successRate }}%</span>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
const currentUserId = 12

const doctors = ref([
  { id: 1, rank: 1, name: 'Матвей Копнин', initials: 'МК', specialization: 'Кардиология', rating: 2847, solved: 156, successRate: 89 },
  { id: 2, rank: 2, name: 'Глеб Лятохов', initials: 'ГЛ', specialization: 'Хирургия', rating: 2721, solved: 143, successRate: 85 },
  { id: 3, rank: 3, name: 'Алексей Карлов', initials: 'АК', specialization: 'Терапия', rating: 2593, solved: 138, successRate: 87 },
  { id: 4, rank: 4, name: 'Вы', initials: 'ВЫ', specialization: 'Терапия', rating: 1847, solved: 47, successRate: 76 }
])

const getRankClass = (rank) => {
  if (rank === 1) return 'text-2xl font-bold text-yellow-600'
  if (rank === 2) return 'text-xl font-semibold text-gray-400'
  if (rank === 3) return 'text-lg font-semibold text-orange-600'
  return 'text-base text-gray-600'
}
</script>
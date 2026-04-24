<template>
  <div class="max-w-7xl mx-auto px-4 py-8">
    <h1 class="text-3xl font-bold text-gray-900 mb-6">Клинические задачи</h1>
    
    <!-- Фильтры -->
    <div class="bg-white rounded-xl p-4 mb-6 shadow-sm">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <input v-model="searchQuery" type="text" placeholder="Поиск задач..." 
               class="px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500">
        <select v-model="selectedCategory" class="px-4 py-2 border rounded-lg">
          <option value="">Все категории</option>
          <option value="Кардиология">Кардиология</option>
          <option value="Хирургия">Хирургия</option>
          <option value="Терапия">Терапия</option>
          <option value="Неврология">Неврология</option>
          <option value="Педиатрия">Педиатрия</option>
        </select>
        <select v-model="selectedDifficulty" class="px-4 py-2 border rounded-lg">
          <option value="">Все сложности</option>
          <option value="Легкая">Легкая</option>
          <option value="Средняя">Средняя</option>
          <option value="Сложная">Сложная</option>
        </select>
        <button @click="resetFilters" class="px-4 py-2 bg-gray-100 text-gray-700 rounded-lg hover:bg-gray-200">
          Сбросить
        </button>
      </div>
    </div>

    <!-- Список задач -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <TaskCard v-for="task in filteredTasks" :key="task.id" :task="task" />
    </div>
  </div>
</template>

<script setup>
import TaskCard from '~/components/TaskCard.vue'

const searchQuery = ref('')
const selectedCategory = ref('')
const selectedDifficulty = ref('')

const tasks = ref([
  { id: 1, title: 'Острый аппендицит', difficulty: 'Средняя', category: 'Хирургия', solved: 234, successRate: 76 },
  { id: 2, title: 'Инфаркт миокарда', difficulty: 'Сложная', category: 'Кардиология', solved: 156, successRate: 58 },
  { id: 3, title: 'Пневмония', difficulty: 'Легкая', category: 'Пульмонология', solved: 892, successRate: 89 },
  { id: 4, title: 'Сотрясение мозга', difficulty: 'Средняя', category: 'Неврология', solved: 445, successRate: 71 },
  { id: 5, title: 'Перелом лучевой кости', difficulty: 'Легкая', category: 'Травматология', solved: 678, successRate: 92 },
  { id: 6, title: 'Сахарный диабет 2 типа', difficulty: 'Средняя', category: 'Эндокринология', solved: 523, successRate: 68 },
  { id: 7, title: 'Бронхиальная астма', difficulty: 'Средняя', category: 'Пульмонология', solved: 389, successRate: 73 },
  { id: 8, title: 'Язвенная болезнь желудка', difficulty: 'Легкая', category: 'Гастроэнтерология', solved: 567, successRate: 85 },
  { id: 9, title: 'Менингит', difficulty: 'Сложная', category: 'Инфекционные болезни', solved: 98, successRate: 45 }
])

const filteredTasks = computed(() => {
  return tasks.value.filter(task => {
    const matchesSearch = task.title.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesCategory = !selectedCategory.value || task.category === selectedCategory.value
    const matchesDifficulty = !selectedDifficulty.value || task.difficulty === selectedDifficulty.value
    return matchesSearch && matchesCategory && matchesDifficulty
  })
})

const resetFilters = () => {
  searchQuery.value = ''
  selectedCategory.value = ''
  selectedDifficulty.value = ''
}
</script>
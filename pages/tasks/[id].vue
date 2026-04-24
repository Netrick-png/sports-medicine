<template>
  <div class="max-w-4xl mx-auto px-4 py-8">
    <NuxtLink to="/tasks" class="text-blue-600 hover:underline mb-4 inline-block">← К списку задач</NuxtLink>
    
    <div class="bg-white rounded-xl p-8 shadow-sm mb-6">
      <div class="flex justify-between items-start mb-4">
        <h1 class="text-2xl font-bold text-gray-900">{{ task.title }}</h1>
        <span :class="difficultyClass">{{ task.difficulty }}</span>
      </div>
      
      <div class="prose max-w-none mb-6">
        <h3 class="text-lg font-semibold mb-2">Описание случая:</h3>
        <p class="text-gray-700 mb-4">{{ task.description }}</p>
        
        <h3 class="text-lg font-semibold mb-2">Данные пациента:</h3>
        <ul class="list-disc pl-5 mb-4 text-gray-700">
          <li>Возраст: {{ task.patientAge }} лет</li>
          <li>Пол: {{ task.patientGender }}</li>
          <li>Симптомы: {{ task.symptoms }}</li>
        </ul>
        
        <h3 class="text-lg font-semibold mb-2">Вопрос:</h3>
        <p class="text-gray-700 mb-6">{{ task.question }}</p>
      </div>

      <!-- Варианты ответов -->
      <div class="space-y-3">
        <div v-for="(option, index) in task.options" :key="index">
          <label class="flex items-start p-4 border rounded-lg cursor-pointer hover:bg-gray-50"
                 :class="{'border-blue-500 bg-blue-50': selectedAnswer === index}">
            <input type="radio" :value="index" v-model="selectedAnswer" class="mt-1 mr-3">
            <span class="text-gray-700">{{ option }}</span>
          </label>
        </div>
      </div>

      <button @click="checkAnswer" 
              :disabled="selectedAnswer === null || answerChecked"
              class="mt-6 w-full py-3 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed">
        {{ answerChecked ? 'Ответ проверен' : 'Проверить ответ' }}
      </button>

      <!-- Результат -->
      <div v-if="answerChecked" class="mt-6 p-4 rounded-lg" :class="isCorrect ? 'bg-green-50 border border-green-200' : 'bg-red-50 border border-red-200'">
        <p class="font-semibold mb-2" :class="isCorrect ? 'text-green-800' : 'text-red-800'">
          {{ isCorrect ? '✅ Правильно!' : '❌ Неправильно' }}
        </p>
        <p class="text-gray-700">{{ task.explanation }}</p>
        
        <div v-if="isCorrect" class="mt-4">
          <p class="text-lg font-semibold text-gray-900">🎉 +{{ task.points }} очков!</p>
          <NuxtLink to="/tasks" class="inline-block mt-4 px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
            Следующая задача
          </NuxtLink>
        </div>
        <div v-else class="mt-4">
          <button @click="resetAnswer" class="px-6 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700">
            Попробовать снова
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const taskId = route.params.id

const selectedAnswer = ref(null)
const answerChecked = ref(false)
const isCorrect = ref(false)

const task = ref({
  id: taskId,
  title: 'Острый аппендицит',
  difficulty: 'Средняя',
  description: 'Пациент поступил с жалобами на острую боль в правой подвздошной области, тошноту и повышение температуры до 37.8°C.',
  patientAge: 28,
  patientGender: 'Мужской',
  symptoms: 'Боль в правой подвздошной области, тошнота, субфебрильная температура, лейкоцитоз',
  question: 'Какой наиболее вероятный диагноз?',
  options: [
    'Острый аппендицит',
    'Почечная колика',
    'Острый холецистит',
    'Кишечная непроходимость'
  ],
  correctAnswer: 0,
  explanation: 'Клиническая картина (боль в правой подвздошной области, тошнота, субфебрилитет, лейкоцитоз) наиболее характерна для острого аппендицита. Для почечной колики характерна иррадиация боли в паховую область, для холецистита - боль в правом подреберье.',
  points: 100
})

const difficultyClass = computed(() => {
  const base = 'px-3 py-1 rounded-full text-sm font-medium'
  if (task.value.difficulty === 'Легкая') return `${base} bg-green-100 text-green-800`
  if (task.value.difficulty === 'Средняя') return `${base} bg-yellow-100 text-yellow-800`
  return `${base} bg-red-100 text-red-800`
})

const checkAnswer = () => {
  answerChecked.value = true
  isCorrect.value = selectedAnswer.value === task.value.correctAnswer
}

const resetAnswer = () => {
  answerChecked.value = false
  selectedAnswer.value = null
}
</script>
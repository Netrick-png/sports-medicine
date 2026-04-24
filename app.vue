<template>
  <div class="min-h-screen bg-gray-50">
    <nav class="bg-white shadow-sm border-b">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
          <div class="flex items-center">
            <NuxtLink to="/" class="flex items-center space-x-2">
              <span class="text-2xl">🏥</span>
              <span class="font-bold text-xl text-gray-900">УчиМед</span>
            </NuxtLink>
          </div>
          <div class="flex items-center space-x-4">
            <NuxtLink to="/tasks" class="text-gray-700 hover:text-blue-600">Задачи</NuxtLink>
            <NuxtLink to="/rating" class="text-gray-700 hover:text-blue-600">Рейтинг</NuxtLink>
            <NuxtLink to="/profile" class="text-gray-700 hover:text-blue-600">Профиль</NuxtLink>
          </div>
        </div>
      </div>
    </nav>
    <NuxtPage />
  </div>
</template>
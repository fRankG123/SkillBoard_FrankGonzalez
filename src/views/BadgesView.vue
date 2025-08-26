<template>
  <div class="min-h-screen bg-gray-900 flex flex-col items-center py-12 px-4">
    <h1 class="text-4xl font-extrabold text-white mb-8 drop-shadow-lg">Badges</h1>
    <div class="bg-gray-800 rounded-xl shadow-lg p-6 mb-10 w-full max-w-3xl">
      <h2 class="text-2xl font-bold text-green-400 mb-2">Your Achievements</h2>
      <p class="text-gray-300 mb-4 text-center">Unlock badges by reaching milestones with your skills. Earn them and show your progress!</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="bg-gray-900 rounded-lg shadow p-4 flex flex-col items-center border-2 border-gray-700">
          <div class="mb-2">
            <span class="inline-block text-3xl opacity-40">🏅</span>
          </div>
          <h3 class="text-lg font-bold mb-1 text-white">Well-Rounded</h3>
          <p class="text-sm text-gray-300 mb-2 text-center">Average ≥ 3.5</p>
          <div class="text-xs text-gray-400 mb-2 text-center">
            <span>To unlock: <span class="text-yellow-400 font-semibold">Average skill level ≥ 3.5</span></span>
          </div>
          <span class="px-2 py-1 bg-gray-700 text-gray-300 rounded text-xs font-semibold">Locked</span>
        </div>
        <div class="bg-gray-900 rounded-lg shadow p-4 flex flex-col items-center border-2 border-gray-700">
          <div class="mb-2">
            <span class="inline-block text-3xl opacity-40">🏅</span>
          </div>
          <h3 class="text-lg font-bold mb-1 text-white">Mastermind</h3>
          <p class="text-sm text-gray-300 mb-2 text-center">Average ≥ 4.5</p>
          <div class="text-xs text-gray-400 mb-2 text-center">
            <span>To unlock: <span class="text-yellow-400 font-semibold">Average skill level ≥ 4.5</span></span>
          </div>
          <span class="px-2 py-1 bg-gray-700 text-gray-300 rounded text-xs font-semibold">Locked</span>
        </div>
        <!-- Add more static badges as needed -->
      </div>
    </div>
    <div class="text-center">
      <router-link to="/skills" class="inline-block bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition font-semibold">Go to Skills</router-link>
    </div>
  </div>
</template>

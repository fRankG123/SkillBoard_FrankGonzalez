<template>
  <div class="min-h-screen bg-gray-900 flex flex-col items-center justify-center py-12 px-4">
    <h1 class="text-4xl font-extrabold text-white mb-8 drop-shadow-lg">Welcome to SkillBoard</h1>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-10 w-full max-w-3xl">
      <div class="bg-gray-800 rounded-xl shadow-lg p-6 flex flex-col items-center">
        <h2 class="text-2xl font-bold text-blue-400 mb-2">Skills Page</h2>
        <p class="text-gray-300 mb-4 text-center">Add your skills and set their level from 1 to 5. Track your progress and improve your abilities. You can edit or remove skills anytime.</p>
        <router-link to="/skills" class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition font-semibold">Go to Skills</router-link>
      </div>
      <div class="bg-gray-800 rounded-xl shadow-lg p-6 flex flex-col items-center">
        <h2 class="text-2xl font-bold text-green-400 mb-2">Badges Page</h2>
        <p class="text-gray-300 mb-4 text-center">Unlock badges by reaching milestones, like having 3 or 5 skills at level 5. Celebrate your achievements and share your progress!</p>
        <router-link to="/badges" class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 transition font-semibold">Go to Badges</router-link>
      </div>
    </div>
    <div class="text-gray-400 text-center max-w-xl">
      <p>SkillBoard helps you visualize your growth. Start by adding your skills, level them up, and earn badges for your dedication!</p>
    </div>
  </div>
</template>
<style>
</style>
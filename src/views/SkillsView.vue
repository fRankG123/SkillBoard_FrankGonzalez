<template>
  <div class="min-h-screen bg-gray-900 flex flex-col items-center py-12 px-4">
    <h1 class="text-4xl font-extrabold text-white mb-8 drop-shadow-lg">Skills</h1>
    <div class="bg-gray-800 rounded-xl shadow-lg p-6 mb-10 w-full max-w-2xl">
      <h2 class="text-2xl font-bold text-blue-400 mb-2">Add a Skill</h2>
      <p class="text-gray-300 mb-4 text-center">Enter a skill and select its level (1-5). You can always edit or remove skills later.</p>
      <form class="flex flex-col md:flex-row gap-4 mb-4 items-center justify-center">
        <input type="text" placeholder="Skill name. CSS, Vue.js, etc." class="border rounded px-3 py-2 focus:outline-none focus:ring w-full md:w-auto bg-white text-gray-900" disabled />
        <select class="border rounded px-3 py-2 focus:outline-none focus:ring bg-white text-gray-900" disabled>
          <option>Level 1</option>
          <option>Level 2</option>
          <option>Level 3</option>
          <option>Level 4</option>
          <option>Level 5</option>
        </select>
        <button type="button" class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition" disabled>Add Skill</button>
      </form>
    </div>

    <div class="bg-gray-800 rounded-xl shadow-lg p-6 w-full max-w-2xl mb-10">
      <h2 class="text-2xl font-bold text-green-400 mb-2">Skill History</h2>
      <p class="text-gray-300 mb-4 text-center">View and edit your skills. Click the level to change it, or remove a skill if needed.</p>
      <ul class="space-y-2">
        <li class="flex items-center justify-between bg-gray-700 rounded px-4 py-2">
          <span class="font-medium text-white">Skill Example</span>
          <div class="flex items-center gap-2">
            <span class="text-sm text-gray-300">Level:</span>
            <select class="border rounded px-2 py-1 bg-gray-800 text-white" disabled>
              <option>1</option>
              <option>2</option>
              <option>3</option>
              <option>4</option>
              <option>5</option>
            </select>
            <button type="button" class="text-red-400 hover:underline ml-2" disabled>Remove</button>
          </div>
        </li>
        <li class="flex items-center justify-between bg-gray-700 rounded px-4 py-2">
          <span class="font-medium text-white">Another Skill</span>
          <div class="flex items-center gap-2">
            <span class="text-sm text-gray-300">Level:</span>
            <select class="border rounded px-2 py-1 bg-gray-800 text-white" disabled>
              <option>1</option>
              <option>2</option>
              <option>3</option>
              <option>4</option>
              <option>5</option>
            </select>
            <button type="button" class="text-red-400 hover:underline ml-2" disabled>Remove</button>
          </div>
        </li>
      </ul>
    </div>

    <div class="text-center">
      <router-link to="/badges" class="inline-block bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 transition font-semibold">View Badges</router-link>
    </div>
  </div>
</template>
<style></style>

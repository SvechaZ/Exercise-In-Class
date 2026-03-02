<script setup></script>

<template>
  <div class="min-h-screen bg-[#0f172a] flex items-center justify-center px-6">
    <div class="grid md:grid-cols-3 gap-8 max-w-6xl w-full">
      <!-- Basic -->
      <div
        class="rounded-2xl bg-[#1e293b] border border-gray-700 p-8 shadow-lg hover:shadow-2xl hover:-translate-y-2 transition-all duration-300"
      >
        <h3 class="text-gray-400 text-sm tracking-widest mb-6 text-center">
          BASIC
        </h3>

        <div class="text-center mb-6">
          <h1 class="text-4xl font-semibold text-white">100GB</h1>
          <p class="text-gray-400 mt-2">$1.99/month</p>
        </div>
        <button class="w-full py-3 rounded-lg border border-purple-500 text-purple-400 hover:bg-purple-600 cursor-pointer hover:text-white transition duration-300">
          Purchase
        </button>
        <div class="border-t border-gray-700 my-8"></div>
        <ul class="space-y-4 text-gray-300 text-sm">
          <li>✔ 100 GB storage</li>
          <li>✔ Option to add members</li>
          <li>✔ Extra member benefits</li>
        </ul>
      </div>
      <!-- Standard -->
      <div class="rounded-2xl bg-[#2e1065] border border-purple-500 p-8 shadow-xl scale-105 hover:scale-110 transition-all duration-300">
        <h3 class="text-purple-300 text-sm tracking-widest mb-6 text-center">
          STANDARD
        </h3>

        <div class="text-center mb-6">
          <h1 class="text-4xl font-semibold text-white">200GB</h1>
          <p class="text-purple-200 mt-2">$3.99/month</p>
        </div>

        <button class="w-full py-3 rounded-lg bg-purple-600 text-white font-medium hover:bg-purple-700 cursor-pointer transition duration-300">Purchase</button>

        <div class="border-t border-purple-400 my-8"></div>

        <ul class="space-y-4 text-gray-200 text-sm">
          <li>✔ 200 GB storage</li>
          <li>✔ Option to add members</li>
          <li>✔ Extra member benefits</li>
        </ul>
      </div>
      
      <!-- Premium -->
        <div class="rounded-2xl bg-[#1e293b] border border-gray-700 p-8 shadow-lg hover:shadow-2xl hover:-translate-y-2 transition-all duration-300">
            <h3 class="text-gray-400 text-sm tracking-widest mb-6 text-center">PREMIUM</h3>

            <div class="text-center mb-6">
                <h1 class="text-4xl font-semibold text-white">2TB</h1>
                <p class="text-gray-400 mt-2">$8.99/month</p>
            </div>
            <button class="w-full py-3 rounded-lg border border-purple-500 text-purple-400 hover:bg-purple-600 cursor-pointer hover:text-white transition duration-300">Purchase</button>

            <div class="border-t border-gray-700 my-8"></div>
            <ul class="space-y-4 text-gray-300 text-sm">
                <li>✔ 2 TB storage</li>
                <li>✔ Option to add members</li>
                <li>✔ Extra member benefits</li>
            </ul>
        </div>
    </div>

    
  </div>
  
</template>

<style scoped></style>

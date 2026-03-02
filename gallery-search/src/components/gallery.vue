<template>
  <div class="min-h-screen bg-gray-100 flex justify-center pt-20">
    
    <!-- Card -->
    <div class="bg-white w-[900px] rounded-3xl shadow-2xl p-10">

      <!-- Top Bar -->
      <div class="flex items-center justify-between">
        

        <!-- Left Menu -->
        <div class="flex gap-8 text-gray-400 text-sm">
          <div class="hover:text-black transition cursor-pointer">Vector</div>
          <div class="hover:text-black transition cursor-pointer">Illustrations</div>
          <div class="hover:text-black transition cursor-pointer">Images</div>
          <div class="hover:text-black transition cursor-pointer">Icons</div>
        </div>

        <!-- Right Side -->
        <div class="flex items-center gap-4">

          <!-- Search -->
          <div class="relative">
            <input 
              type="text"
              placeholder="Search"
              class="border rounded-full px-4 py-2 pl-10 text-sm focus:outline-none focus:ring-2 focus:ring-gray-300"
            />
            <span class="absolute left-3 top-2.5 text-gray-400 text-sm">
             <i class="fa-solid fa-magnifying-glass"></i>
            </span>
          </div>

          <!-- Upload -->
          <button class="bg-black text-white px-6 py-2 rounded-lg text-sm hover:bg-gray-800 transition">
            Upload
          </button>

        </div>

      </div>
      <div class="grid grid-cols-3 gap-6 mt-10">
  <img src="../assets/bird_1.jpg" class="rounded-lg object-cover h-48 h-56 w-full">
  <img src="../assets/bird_2.jpg" class="rounded-lg object-cover h-48 h-56 w-full">
  <img src="../assets/bird_3.jpg" class="rounded-lg object-cover h-48 h-56 w-full">
  <img src="../assets/cat.jpg" class="rounded-lg object-cover h-48  h-56 w-full">
  <img src="../assets/cat2.jpg" class="rounded-lg object-cover h-48 h-56 w-full ">
  <img src="../assets/cat_1.jpg" class="rounded-lg object-cover h-48 h-56 w-full">
</div>

    </div>
    

  </div>
</template>
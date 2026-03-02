<script></script>

<template>
  <div class="min-h-screen bg-gray-100 flex items-center justify-center p-4 md:p-8">
    <div class="bg-white w-full max-w-5xl rounded-3xl shadow-xl p-6 md:p-10">
      
      <div class="flex justify-end mb-8 space-x-6 text-sm font-medium text-gray-500">
        <a href="#" class="hover:text-black transition duration-200">Vector</a>
        <a href="#" class="hover:text-black transition duration-200">Illustrations</a>
        <a href="#" class="text-black font-bold">Images</a>
        <a href="#" class="hover:text-black transition duration-200">Icons</a>
      </div>

      <div class="flex flex-col md:flex-row justify-between items-center mb-8 space-y-4 md:space-y-0">
        
        <div class="relative w-full md:w-72 border-b border-gray-300 pb-1 group">
          <svg class="w-5 h-5 text-gray-400 absolute left-2 top-1 group-focus-within:text-black transition duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
          </svg>
          <input 
            type="text" 
            placeholder="Search..." 
            class="pl-10 pr-4 py-1 w-full bg-transparent focus:outline-none placeholder:text-gray-300"
          >
        </div>
        
        <button class="w-full md:w-auto bg-black text-white px-8 py-3 rounded-lg hover:bg-zinc-800 transition duration-300 shadow-md font-medium">
          Upload
        </button>

      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
        
        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/1fc95c4231097ab37c831456e10f5b24.jpg" alt="Gallery image 1" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/2f7f199a14821ff42d75c37d8e5e2c4f.jpg" alt="Gallery image 2" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/74e4480d6e478ee226016106b47e0a40.jpg" alt="Gallery image 3" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/90c0309a198eb3504262615730c9f430.jpg" alt="Gallery image 4" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/b934d991b09cdf3030972144565190d6.jpg" alt="Gallery image 5" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

        <div class="overflow-hidden bg-gray-200 h-48 md:h-56">
          <img src="../assets/e3a6ed73607267ba25ec546fa1d1c721.jpg" alt="Gallery image 6" class="object-cover w-full h-full hover:scale-110 transition duration-500">
        </div>

      </div>
      
    </div>
  </div>
</template>

<style></style>
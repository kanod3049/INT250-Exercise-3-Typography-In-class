<template>
    <div class="flex items-center justify-center bg-zinc-700 h-screen">
        <div class="flex flex-col md:flex-row bg-zinc-800 mx-6 rounded-2xl overflow-hidden shadow-2xl">
            
            <div class="overflow-hidden" dir="ltr">
                <img src="../assets/FnHtaX8.jpeg" alt="" 
                class="object-cover h-80 w-full md:h-full md:w-64 transform hover:scale-110 duration-500 p-2 rounded-s-2xl">
            </div>

            <div class="p-8 md:p-12 flex flex-col justify-center">
                <h2 class="font-serif text-xl font-medium text-center text-white md:text-left">
                    Get diet and fitness tips in your inbox
                </h2>
                <p class="max-w-xs my-4 text-xs leading-5 tracking-wide text-center text-white md:text-left">
                    Eat better and exercise better. Sign up for the Diet & Fitness newsletter.
                </p>

                <div class="flex flex-col mt-5 space-y-4 md:space-x-3 md:flex-row md:space-y-0">
                    <input type="text" placeholder="Enter your email address" 
                    class="p-2 px-4 text-center text-white bg-zinc-700 border border-zinc-600 rounded-md
                    placeholder:text-xs placeholder:text-center md:text-left md:placeholder:text-left focus:outline-none focus:ring-1 focus:ring-lime-500">
                    
                    <button class="px-5 py-3 text-zinc-800 bg-lime-500 hover:bg-lime-700 hover:text-white duration-300 font-bold rounded-md">
                        Subscribe
                    </button>
                </div>
            </div>

        </div>
    </div>
</template>
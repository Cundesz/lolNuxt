<template>
  <Header />
  
  <div class="bg-black w-full h-[600px] md:h-[450px] text-white flex flex-col">
    <div class="w-[95%] md:w-[600px] lg:w-[900px] mx-auto my-5 flex justify-between items-center">
      <nuxt-img src="League-of-Legends-Logo-PNG-Image.png" alt="League of Legends Logo" class="w-[200px] h-auto object-contain"/>
      <button class="bg-[#11B0C8] h-[30px] rounded-lg p-1">Ver Favoritos!</button>
    </div>
    <div class="flex flex-row w-[95%] md:w-[600px] lg:w-[900px] mx-auto my-0 flex justify-between items-center">
      <div class="w-[95%] flex flex-col md:w-[600px] lg:w-[700px] mx-auto my-5 flex justify-between">
        <h1 class="text-3xl font-bold max-w-[300px]">Saiba tudo do seu Lolzinho em um so <span class="text-[#11B0C8]">lugar!</span></h1>
        <p class="text-sm mt-8 text-lg max-w-[300px]">Aqui você pode encontrar informações detalhadas sobre campeões, itens e muito mais!</p>
      </div>
      <nuxt-img src="poppyWallpaper.png" alt="League of Legends Logo" class="w-[400px] h-auto object-contain"/>
    </div>
  </div>

  <div class="bg-[#0D0907] min-h-[396px] text-white flex flex-col items-center justify-center p-10">
    <div class="flex justify-center mb-8">
       <h1 class="font-semibold text-2xl">Campeões</h1>
    </div>
    <div class="w-full flex justify-center">
      <Card />
    </div>
  </div>


  
</template>

<script lang="ts" setup>
import Header from '../components/Header/index.vue';
import Card from '../components/Card/index.vue';

</script>
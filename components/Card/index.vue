<template>

<div class="flex flex-wrap max-w-[1200px] mx-auto mt-2">
    <div v-for="champion in data?.data ? Object.values(data.data).slice(0, 10) : []" class="bg-[#313234] text-white rounded-lg p-[16px] m-2 w-[200px] min-h-[360px] flex flex-col">
        <img :src="`http://ddragon.leagueoflegends.com/cdn/14.15.1/img/champion/${champion.image.full}`" class="w-[200px] h-[200px] mb-4">
        <h1 class="font-bold text-xl"> {{ champion.name }} </h1>
        <p> {{ champion.title }}</p>
        <div class="mt-auto flex justify-items-end max-w-[110px] p-1 rounded-lg hover:bg-blue-700 transition-colors duration-200">
            <button class="flex gap-2 justify-center items-center">
              <i class="fa fa-info-circle" aria-hidden="true"></i>
              Saiba mais
            </button>
        </div>
        
    </div>
  </div>
</template>

<script lang="ts" setup>

const { data, error } = await useFetch('http://ddragon.leagueoflegends.com/cdn/14.15.1/data/pt_BR/champion.json');

</script>
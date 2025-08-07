<template>
    <div class="border rounded-lg overflow-hidden shadow hover:shadow-lg transition">
        <img :src="image" alt="" class="w-full h-48 object-cover">
        <div class="p-4">
            <h3 class="text-lg font-bold mb-2">{{ title }}</h3>
            <p class="text-gray-600 mb-4">{{ description }}</p>
            <NuxtLink :to="link" class="text-blue-600 hover:underline">Read more</NuxtLink>
        </div>
    </div>
</template>

<script setup>
defineProps({
    title: String,
    description: String,
    image: String,
    link: String
})
</script>

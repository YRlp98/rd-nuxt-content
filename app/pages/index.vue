<template>
    <h1 class="text-amber-500 text-3xl font-extrabold">Hi page</h1>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 p-6">
        <ContentCard v-for="card in cards" :key="card._path" :title="card.title" :description="card.description"
            :image="card.image" :link="card.link" />
    </div>

    <ContentRenderer :value="home" />
</template>

<script setup>
const { data: home } = await useAsyncData(() => queryCollection('content').path('/').first());

const { data: cards } = await useAsyncData('cards', () =>
    queryContent('cards').find()
)
</script>
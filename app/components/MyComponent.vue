<template>
    <div>
        <h3 class="text-2xl">{{ text }}</h3>
        <ul>
            <li v-for="item in data" :key="item.id">
                {{ item.name }}
            </li>
        </ul>


    </div>
</template>

<script setup>
defineProps({
    data: {
        type: Array,
        default: () => []
    },
    text: String,
})
</script>

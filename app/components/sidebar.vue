<template>
    <div>


        <!-- Sidebar -->


        <aside class="fixed inset-y-0 left-0 w-60 bg-gray-100  z-50 md:static md:translate-x-0 md:flex md:flex-col ">

            <nav class="flex-1">
                <ul>

                    <li v-for="m in menu" :key="m.id">
                        <NuxtLink class="flex items-center px-4 py-2 text-gray-700 hover:bg-gray-100 cursor-pointer"
                            :to="m.to" :class="{ 'bg-gray-700 text-white': activemenu === m.name }"
                            @click="toggleMenu(m.name)">
                            <i :class="m.icon" class="text-3xl"></i>
                            <span class="ms-2 text-lg font-semibold">{{ m.label }}</span>
                        </NuxtLink>

                    </li>



                </ul>
            </nav>
        </aside>

    </div>
</template>

<script setup>
import { ref } from 'vue';
const activemenu = ref('')

const toggleMenu = (menu) => {
    activemenu.value = menu
}


const menu = ref([
    {
        id: 1,
        name: 'index',
        icon: 'mdi mdi-numeric-1-box',
        to: '/',
        label: 'Dashboard'
    },
    {
        id: 2,
        name: 'settings',
        icon: 'mdi mdi-numeric-2-box',
        to: '/settings',
        label: 'Settings'
    },
    {
        id: 3,
        name: 'contact',
        icon: 'mdi mdi-file-document',
        to: '/contact',
        label: 'Document'
    }
])


</script>

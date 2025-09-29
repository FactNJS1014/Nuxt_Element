<script setup>
definePageMeta({
    layout: 'custom'
})

import { ref } from 'vue'
import axios from 'axios'
import MyComponent from '~/components/MyComponent.vue'

const dialogVisible = ref(false)
const dialogData = ref([]) // ค่า array/object ที่จะส่งไป component
const text_title = ref('')
const state1 = ref('')

// ฟังก์ชันกดปุ่มเพื่อเปิด Dialog
const openDialog = async () => {
    const res = await axios.get('https://nuxt-api-alpha.vercel.app/api/material/list')

    dialogData.value = res.data.results
    console.log(dialogData.value)  // ส่งค่าที่ต้องการไป component
    dialogVisible.value = true
    text_title.value = "List Material"
}

// ฟังก์ชันปิด Dialog
const handleClose = (done) => {
    dialogVisible.value = false
    done()
}

// Confirm button (optional)
const confirmDialog = () => {
    console.log('Confirmed:', dialogData.value)
    dialogVisible.value = false
}

// ฟังก์ชัน search
const querySearch = (queryString, cb) => {
    const results = queryString
        ? restaurants.value.filter(createFilter(queryString))
        : restaurants.value
    cb(results)
}

const createFilter = (queryString) => {
    return (restaurant) => {
        return restaurant.value.toLowerCase().indexOf(queryString.toLowerCase()) === 0
    }
}

// ดึงข้อมูลจาก API
const loadAll = async () => {
    try {
        const res = await axios.get('https://nuxt-api-alpha.vercel.app/api/material/list')
        restaurants.value = res.data.results.map((item) => ({
            value: item.name,   // ใช้สำหรับ autocomplete

        }))
    } catch (err) {
        console.error('Error fetching data:', err)
    }
}

const handleSelect = (item) => {
    console.log('Selected:', item)
}

onMounted(() => {
    loadAll()
})
</script>

<template>
    <div>
        <!-- ปุ่มกด เปิด Dialog และส่งค่า -->
        <el-button plain @click="openDialog">
            Click to open the Dialog
        </el-button>

        <!-- Dialog -->
        <el-dialog v-model="dialogVisible" title="Data Materials" width="500" class="text-3xl"
            :before-close="handleClose">

            <!-- ส่งค่าที่เลือกไป component -->
            <MyComponent :data="dialogData" :text="text_title" />


        </el-dialog>
    </div>

    <el-autocomplete v-model="state1" :fetch-suggestions="querySearch" clearable class="w-45 mt-5"
        placeholder="Please Input" @select="handleSelect" />
</template>
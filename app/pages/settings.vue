<script setup>
definePageMeta({
    layout: 'custom'
})

import { ref } from 'vue'
import axios from 'axios'
import MyComponent from '~/components/MyComponent.vue'

const dialogVisible = ref(false)
const dialogData = ref([]) // ค่า array/object ที่จะส่งไป component

// ฟังก์ชันกดปุ่มเพื่อเปิด Dialog
const openDialog = async () => {
    const res = await axios.get('https://nuxt-api-alpha.vercel.app/api/material/list')

    dialogData.value = res.data.results
    console.log(dialogData.value)  // ส่งค่าที่ต้องการไป component
    dialogVisible.value = true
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
            <MyComponent :data="dialogData" />


        </el-dialog>
    </div>
</template>
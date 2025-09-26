<script setup>
definePageMeta({
    layout: 'custom'
})

import { reactive } from 'vue'
const name = ref('')
const region = ref('')
const status_one = ref(false)
const type = ref([])
const choice = ref([])
// do not use same name with ref


const save = () => {

    const form = {
        name: name.value,
        region: region.value,
        status_one: status_one.value,
        type: type.value,
        choice: choice.value
    }

    if (form.type) {
        form.type = form.type.map(a => `${a}`).join(',');
    }
    if (form.choice) {
        form.choice = form.choice.map(b => `${b}`).join(',')
    }

    if (form.status_one === true) {
        form.status_one = 1
    } else {
        form.status_one = 0
    }

    console.log(form)
    console.log(form.type.split(','))
    console.log(form.choice.split(','))
}
const options = [
    {
        value: 'Option1',
        label: 'Option1',
    },
    {
        value: 'Option2',
        label: 'Option2',
    },
    {
        value: 'Option3',
        label: 'Option3',
    },
    {
        value: 'Option4',
        label: 'Option4',
    },
    {
        value: 'Option5',
        label: 'Option5',
    },
]


</script>

<template>
    <h1 class="text-2xl font-semibold text-blue-800">Example Form</h1>
    <el-form :model="form" label-width="auto" class="max-w-[400px] mt-5">
        <el-form-item>
            <label for="name" class="text-lg font-medium">Name:</label>
            <el-input v-model="name" />
        </el-form-item>
        <el-form-item>
            <label for="region" class="text-lg font-medium">Region</label>
            <el-select v-model="region" placeholder="please select your zone">
                <el-option label="Zone one" value="shanghai" />
                <el-option label="Zone two" value="beijing" />
            </el-select>
        </el-form-item>
        <el-form-item>
            <el-switch v-model="status_one" />
        </el-form-item>
        <el-form-item>
            <el-select v-model="choice" multiple placeholder="Select" style="width: 240px">
                <el-option v-for="item in options" :key="item.value" :label="item.label" :value="item.value" />
            </el-select>
        </el-form-item>
        <el-form-item>
            <el-checkbox-group v-model="type">
                <el-checkbox value="Online activities" name="type">
                    Online activities
                </el-checkbox>
                <el-checkbox value="Promotion activities" name="type">
                    Promotion activities
                </el-checkbox>
                <el-checkbox value="Offline activities" name="type">
                    Offline activities
                </el-checkbox>
                <el-checkbox value="Simple brand exposure" name="type">
                    Simple brand exposure
                </el-checkbox>
            </el-checkbox-group>
        </el-form-item>
        <el-button type="success" @click="save">
            <i class="mdi mdi-content-save-plus text-2xl"></i>
        </el-button>


    </el-form>

</template>

<template>
    <div class="common-layout">
        <el-container>
            <el-header class="bg-gray-400 flex items-center text-2xl">MyApp</el-header>
            <el-container>
                <el-aside>
                    <sidebar />
                </el-aside>
                <el-main>
                    <slot />
                </el-main>
            </el-container>
        </el-container>
    </div>
</template>
<script setup>
import sidebar from '~/components/sidebar.vue';
</script>

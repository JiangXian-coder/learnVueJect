<!-- 相当于js -->
<script setup>
import { ref } from 'vue';
let message = ref('Hello Vue')
</script>

<!-- 相当于html -->
<template>
  <h1>{{ message }}</h1>
</template>

<!-- 相当于css -->
<style scoped></style>

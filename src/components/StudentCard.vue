<script setup>

import { ref } from 'vue';

const name = ref('')
const age = ref ('')

function submitStudent() {
    alert(`student successfully submitted!`)
}

</script>

<template>
    <div>
        <h1>Student Card</h1>
    </div>

    <form @submit.prevent="submitStudent">
        <input v-model="name" type="text" placeholder="Enter your name">
        <input v-model="age" type="number" placeholder="Enter your age">

        <button type="submit">Submit</button>
    </form>

</template>
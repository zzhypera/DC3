<!-- <script setup>

import { ref } from 'vue';

const name = ref('')
const age = ref ('')

function submitStudent() {
    alert(`student successfully submitted!`)
}

const emit = defineEmits([`submitStudents`]);

function submitStudents() {
        emit(`submitStudents`, {
            name: name.value,
            age: age.value
        })
}
</script>

<template>

     <div>
        <h1>Student Form</h1>
    </div>

    <form @submit.prevent="submitStudent">
        <input v-model="name" type="text" placeholder="Enter your name">
        <input v-model="age" type="number" placeholder="Enter your age">

        <button type="submit ">Submit</button>
    </form>

    
</template> -->


<script setup>




const emit = defineEmits([`submitStudents`]);

function submitStudents() {
        emit(`submitStudents`, {
            name: 'Clake',
            age: 12.
        })
}
</script>

<template>

     <div>
        <h1>Student Form</h1>
    </div>

    <form @submit.prevent="submitStudent">
       

        <button @click="submitStudents ">Submit</button>
    </form>

    
</template>
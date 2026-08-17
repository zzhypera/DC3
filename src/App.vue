<script setup>
import { ref } from 'vue'
import StudentForm from './components/StudentForm.vue'

const student = ref(null)

function receivStudents(data) {
  student.value = data

  console.log(student.value.age)
  console.log(student.value.name)

  alert(`Student: ${student.value.name}\nAge: ${student.value.age}`)
}
</script>

<template>
  <StudentForm @submitStudents="receivStudents" />

  <div v-if="student">
    <h2>Student info</h2>

    <p>Name: {{ student.name }}</p>
    <p>Age: {{ student.age }}</p>
  </div>
</template>
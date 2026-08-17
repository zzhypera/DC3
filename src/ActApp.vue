<script setup>
import { ref } from 'vue'
import WelcomeForm from './components/WelcomeForm.vue'
import RegistrationForm from './components/RegistrationForm.vue'
import StudentEnrollee from './components/StudentEnrollee.vue'

const student = ref({
  name: 'Clarke',
  age: 20,
  address: 'Legazpi City',
  course: 'BSIT',
  year: 2
})

const updatedStudent = ref(null)

function receiveData(data) {
  updatedStudent.value = data
}
</script>

<template>
  <div>
    <WelcomeForm />

    <hr />

    <RegistrationForm />

    <hr />

    <StudentEnrollee
      :name="student.name"
      :age="student.age"
      :address="student.address"
      :course="student.course"
      :year="student.year"
      @enrollment-changed="receiveData"
    />

    <div v-if="updatedStudent"> 
      <h2>Updated Student Information</h2>

      <p>Name: {{ updatedStudent.name }}</p>
      <p>Age: {{ updatedStudent.age }}</p>
      <p>Address: {{ updatedStudent.address }}</p>
      <p>Course: {{ updatedStudent.course }}</p>
      <p>Year: {{ updatedStudent.year }}</p>
    </div>
  </div>
</template>
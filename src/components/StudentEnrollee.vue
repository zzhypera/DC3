<script setup>
import { ref } from 'vue'

const props = defineProps({
  name: {
    type: String,
    default: ''
  },
  age: {
    type: [String, Number],
    default: ''
  },
  address: {
    type: String,
    default: ''
  },
  course: {
    type: String,
    default: ''
  },
  year: {
    type: [String, Number],
    default: ''
  }
})

const studentName = ref(props.name)
const studentAge = ref(props.age)
const studentAddress = ref(props.address)
const studentCourse = ref(props.course)
const studentYear = ref(props.year)

const emit = defineEmits(['enrollmentChanged'])

function notifyParent() {
  emit('enrollmentChanged', {
    name: studentName.value,
    age: studentAge.value,
    address: studentAddress.value,
    course: studentCourse.value,
    year: studentYear.value
  })
}
</script>

<template>
  <div>
    <h2>Student Enrollee</h2>

    <form @submit.prevent="notifyParent">

      <div>
        <label>Name:</label>
        <input
          v-model="studentName"
          type="text"
          required
        />
      </div>

      <div>
        <label>Age:</label>
        <input
          v-model="studentAge"
          type="number"
          min="1"
          required
        />
      </div>

      <div>
        <label>Address:</label>
        <input
          v-model="studentAddress"
          type="text"
          required
        />
      </div>

      <div>
        <label>Course:</label>
        <input
          v-model="studentCourse"
          type="text"
          required
        />
      </div>

      <div>
        <label>Year:</label>
        <input
          v-model="studentYear"
          type="number"
          min="1"
          max="4"
          required
        />
      </div>

      <button type="submit">Update Parent</button>
    </form>
  </div>
</template>
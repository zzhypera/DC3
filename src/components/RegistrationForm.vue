<script setup>
import { ref } from 'vue'

const lname = ref('')
const fname = ref('')
const mI = ref('')
const address = ref('')
const email = ref('')
const birthdate = ref('')
const shortDesc = ref('')
const submitted = ref(false)

function submitForm() {
  submitted.value = true
}
</script>

<template>
  <div>
    <h1>Registration Form</h1>

    <form @submit.prevent="submitForm">

      <div>
        <label>Last Name:</label>
        <input
          v-model="lname"
          type="text"
          placeholder="Last Name"
          required
        />
      </div>

      <div>
        <label>First Name:</label>
        <input
          v-model="fname"
          type="text"
          placeholder="First Name"
          required
        />
      </div>

      <div>
        <label>Middle Initial:</label>
        <input
          v-model="mI"
          type="text"
          placeholder="Middle Initial"
          maxlength="1"
          required
        />
      </div>

      <div>
        <label>Address:</label>
        <input
          v-model="address"
          type="text"
          placeholder="Address"
          required
        />
      </div>

      <div>
        <label>Email:</label>
        <input
          v-model="email"
          type="email"
          placeholder="Email"
          required
        />
      </div>

      <div>
        <label>Birth Date:</label>
        <input
          v-model="birthdate"
          type="date"
          required
        />
      </div>

      <div>
        <label>Short Description:</label>
        <textarea
          v-model="shortDesc"
          placeholder="Short Description"
          required
        ></textarea>
      </div>

      <button type="submit">Submit</button>
    </form>

    <div v-if="submitted">
      <h2>Registration Successful!</h2>

      <p>Full Name: {{ fname }} {{ mI }} {{ lname }}</p>
      <p>Address: {{ address }}</p>
      <p>Email: {{ email }}</p>
      <p>Birth Date: {{ birthdate }}</p>
      <p>Description: {{ shortDesc }}</p>
    </div>

    <div v-else>
      <p>Please complete the registration form.</p>
    </div>
  </div>
</template>
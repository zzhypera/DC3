<script setup>
import { ref } from 'vue';

const name = ref('');
const age = ref('');
const address = ref('');
const course = ref('');
const year = ref('');



</script>

<template>
  <div>
    <h2>Welcome Form</h2>
    <form>
      <div>
        <label for="name">Name:</label>
        <input id="name" v-model="name" 
        placeholder="Enter your name"/>
      </div>
      <div>
        <label for="age">Age:</label>
        <input id="age" v-model="age" type="number" placeholder="Enter your age"/>
      </div>
      <div>
        <label for="address">Address:</label>
        <input id="address" v-model="address" placeholder="Enter your address"/>
      </div>
      <div>
        <label for="course">Course:</label>
        <input id="course" v-model="course" placeholder="Enter your course"/>
      </div>
      <div>
        <label for="year">Year:</label>
        <input id="year" v-model="year" type="number" placeholder="Enter your year"/>
      </div>
    </form>
  </div>
  

  <p>Name: {{ name }}</p>
  <p>Age: {{ age }}</p>
  <p>Address: {{ address }}</p>
  <p>Course: {{ course }}</p>
  <p>Year: {{ year }}</p>

</template>
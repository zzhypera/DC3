<script setup>
import { h, ref } from 'vue'

const count = ref(0);

function increment() {
  count.value++;
}

const image = ref("https://imageio.forbes.com/specials-images/imageserve/646e6affb9a2a85595a62c39/0x0.jpg?format=jpg&crop=1573,1574,x239,y256,safe&height=416&width=416&fit=bounds");


// Employee Profile

// Name: Maria Santos
// Department: Human Resources
// Position: Staff

// Task 2
// Number 1: 25
// Number 2: 4

// Product: 100
// Task 3
// Likes: 0
// [ Like 👍 ]

// After 5 clicks

// Likes: 5
// Task 4
// Before
// Current Theme: Light Mode

// After Clicking

// Current Theme: Dark Mode
// Task 5
// Display a company logo.
// Task 6
// Open Google
// Task 7



const name = ref('Maria Santos');
const department = ref('Human Resources');
const position = ref('Staff');

const num1 = 25;
const num2 = 4;
const product = ref(num1 * num2);

const message = ref('Light Mode');
const mes = ref('Dark Mode');

const website = ref("https://www.google.com");

const isDisabled = true;

</script>

<template>
  <div class="employee-profile">
    <h3>Task 1</h3>
    <h4>Employee Profile</h4>
    <p><strong>Name:</strong> {{ name }}</p>
    <p><strong>Department:</strong> {{ department }}</p>
    <p><strong>Position:</strong> {{ position }}</p>
    <hr>

    <h3>Task 2</h3>
    <p>Number 1: {{ num1 }}</p>
    <p>Number 2: {{ num2 }} </p>
    <p>Product: {{ product }}</p>
    <hr>

    <h3>Task 3</h3>
    <p>Likes: 0</p>
    <button @click="increment">Like</button>
    <button @click="count = 0">Reset Likes</button>
    <p>[ Like 👍 ]</p>
    <p>After {{ count }} clicks</p>
    <p>Likes: {{ count }} 👍</p>

    <hr>
    
    <div :style="{ backgroundColor: bgColor, color: textColor }">
     <h3>Task 4</h3>  
     Current Theme: {{ message }}
     
     <button @click="message='Light Mode'; bgColor='white'; textColor='black'">Go Light</button>
     <button @click="message='Dark Mode'; bgColor='black'; textColor='white'">Go Dark</button>
    </div>
<hr>

<h3>Task 5</h3>
    <img :src="image" alt="Company Logo" style="width: 100px; height: 100px;">
  </div>

  <h3>Task 6</h3>
    <a v-bind:href="website" target="_blank">open Google</a>

    <h3>Task 7</h3>
  <button :disabled="isDisabled" style="padding: 10px; font-size: 16px;">[ Save ]</button>
</template>

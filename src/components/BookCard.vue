<script setup>
import { defineComponent } from 'vue';


defineProps({
    name: String,
    authur: String,
    isSold: Boolean
})

</script>
<template>
    
    <div :class="{ sold: !isSold }">
        <h3>{{ name }}</h3>
        <p>Author: {{ author }}</p>
    </div>

</template>

<style>
.sold{
    color: red;
    font-weight: bold;
}
</style>
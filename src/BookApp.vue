<script setup>
import BookCard from './components/BookCard.vue'
</script>

<template>
    <BookCard name="The Great Gatsby" author="F. Scott Fitzgerald" :isSold="true" />
    <BookCard name="To Kill a Mockingbird" author="Harper Lee" :isSold="false" />
    <BookCard name="1984" author="George Orwell" :isSold="true" />
</template>
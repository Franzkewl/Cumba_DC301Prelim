<script setup>

defineProps({
  learner: {
    name: String,
    program: String,
    learningTrack: String,
    learnerID: Number
  }
})


</script>

<template>
  <div>
    <h3>{{ learner.name }}</h3>
    <p>Program: {{ learner.program }}</p>
    <p>Learning Track: {{ learner.learningTrack }}</p>
    <p>Learner ID: {{ learner.learnerID }}</p>
  </div>
</template>
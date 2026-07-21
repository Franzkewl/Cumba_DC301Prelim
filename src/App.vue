<script setup>
import InfoSystem from './components/InfoSystem.vue'
import CourseList from './components/CourseList.vue'
import logo from './assets/logo.png'
import { ref } from 'vue'

const complete = ref(0);

function increment() {
  complete.value++;
}

function decrement() {
  if(complete.value > 0) {
  complete.value--;
  } else {
    alert("Cannot go below 0");
  }
}

</script>

<template>
<h1>Online Course Enrollment System</h1>

<img :src="logo" alt="Logo" width="200" height="200" />


  <InfoSystem :learner="{
    name: 'Franz Martin Cumba',
    program: 'Information Technology',
    learningTrack: 'Full Stack Development',
    learnerID: 10000
  }" />

  <p>Completed Courses: {{ complete }}</p>
  <button @click="increment">Complete</button>
  <button @click="decrement">Undo</button>

<CourseList />

</template>

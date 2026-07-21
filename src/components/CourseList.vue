<script setup>
import { ref, computed } from 'vue';

const courses = ref([
    {id: 1, name: 'Introduction to Programming', completed: true},
    {id: 2, name: 'Web Development Basics', completed: true},
    {id: 3, name: 'Database Management', completed: true},
    {id: 4, name: 'Data Structures and Algorithms', completed: false},
    {id: 5, name: 'Software Engineering Principles', completed: false},
]);

const numCourses = computed(() => courses.value.length);

function classification() {
   if (courses.value.length >= 5){
    return "Advanced Learner";
   } else if (courses.value.length >= 3) {
    return "Intermediate Learner";
   } else {
    return "Beginner Learner";
   }
}

</script>

<template>
<h4>Courses:</h4>
  <ul v-for="(course, index) in courses" :key="id">
    <div v-if="course.completed">
      <li :class="{ pass: course.completed }">{{ course.name }} - Completed</li>
    </div>
    <div v-else class="in-progress">
      <li>{{ course.name }} - In Progress</li>
    </div>
  </ul>
<br>
<p>Number of Courses: {{ numCourses }}</p>
<p>Classification: {{ classification() }}</p>

</template>

<style>
  .pass {
    color: red;
  }
  .in-progress {
    color: green;
  }
</style>
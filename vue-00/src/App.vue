<script>
export default {
  data() {
    return {
      name: "Sazame Estyl",
      status: 'pending',
      tasks: ['Task 01', 'Task 02', 'Task 03'],
      link: 'https://www.youtube.com',
    };
  },
  methods: {
    toggleStatus() {
      if (this.status === 'active'){
        this.status = 'pending';
      } else if (this.status === 'pending'){
        this.status = 'inactive';
      } else {
        this.status = 'active';
      }
    }
  }
};
</script>

<template>
  <h1>Hello World</h1>
  <p>Starting the Vue journey today 06-06-2026</p>
  <p>- {{ name }}</p>
  <p v-if="status === 'active'">Current status is <em>Active</em>.</p>
  <p v-else-if="status === 'pending'">Current status is <em>Pending</em>.</p>
  <p v-else>Current status is <em>Unknown</em>.</p>

  <h2>Tasks:</h2>
  <ul>
    <li v-for="task in tasks" :key="task">{{ task }}</li>
  </ul>
  <a :href="link">Head over to Youtube.</a>

  <h2>On Events:</h2>
  <button @click="toggleStatus">Change Status</button>
</template>

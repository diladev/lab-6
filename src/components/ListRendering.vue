<template>
  <div>
    <ul>
      <li v-for="student in students" :key="student">
        {{ student }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      students: ['Ali', 'Sara', 'John', 'Ahmed']
    }
  }
}
</script>
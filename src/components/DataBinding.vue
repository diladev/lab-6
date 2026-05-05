<template>
  <div>
    <h1>{{ message }}</h1>
    <p>{{ course }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: 'Welcome Students',
      course: 'Vue Basics'
    }
  }
}
</script>
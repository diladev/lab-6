<template>
  <div>
    <button @click="show = !show">Toggle</button>
    <h2 v-if="show">Visible Text</h2>
  </div>
</template>

<script>
export default {
  data() {
    return { show: true }
  }
}
</script>
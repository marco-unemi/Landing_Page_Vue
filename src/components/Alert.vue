<script setup>
defineProps({
  message: {
    type: String,
    default: "",
  },
  type: {
    type: String,
    default: "info",
  },
});
</script>

<template>
  <div class="alert" :class="`alert-${type}`">
    <p>{{ message }}</p>
  </div>
</template>

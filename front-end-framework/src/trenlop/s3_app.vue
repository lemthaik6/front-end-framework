<script setup>
  import { ref , reactive } from 'vue';
  let age = ref(18);
  let age2 = ref(25);
</script>
<template>
   <div class="container">
 <div v-if="age > 18">ban da truong thanh</div>
 <div v-else>ban chua truong thanh</div>
   </div>
</template>
<style>

</style>
<script setup lang="ts">
defineOptions({
  name: "Welcome"
});

const btnclick = () => {
  console.log(new Date().getTime());
};
</script>

<template>
  <div>
    <el-button v-debounce:500="btnclick" type="primary">欢迎使用</el-button>
  </div>
</template>
<style lang="scss" scoped>
.title-wel {
  background: $main-color;
}
</style>

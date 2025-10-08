<template>
  <div id="app">
    <!-- Header cố định trên cùng -->
    <AppHeader />

    <!-- Nội dung chính -->
    <div class="container mt-5">
      <router-view />
    </div>
  </div>
</template>

<script>
import AppHeader from "@/components/AppHeader.vue";

export default {
  name: "App",
  components: { AppHeader },
};
</script>

<style>
body {
  margin: 0;
}

/* Tạo khoảng trống để nội dung không bị che header */
.container {
  padding-top: 3.5rem; /* tương ứng chiều cao header */
  max-width: 750px; /* giống đề bài thầy */
  margin: auto;
}

.page {
  max-width: 400px;
  margin: auto;
}
</style>

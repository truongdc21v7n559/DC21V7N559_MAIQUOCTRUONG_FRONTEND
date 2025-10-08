<template>
  <nav class="navbar navbar-expand navbar-dark bg-dark">
    <!-- Tên ứng dụng -->
    <a href="/" class="navbar-brand">Ứng dụng Quản lý danh bạ</a>

    <!-- Menu “Danh bạ” -->
    <div class="mr-auto navbar-nav">
      <li class="nav-item">
        <router-link :to="{ name: 'contactbook' }" class="nav-link">
          Danh bạ <i class="fas fa-address-book"></i>
        </router-link>
      </li>
    </div>
  </nav>
</template>

<script>
export default {
  name: "AppHeader",
};
</script>

<style scoped>
/* Đảm bảo navbar luôn cố định trên cùng */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 0.5rem 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}
</style>

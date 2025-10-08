<template>
  <div class="contact-card p-3 border rounded">
    <div class="p-1"><strong>Tên:</strong> {{ contact.name }}</div>
    <div class="p-1"><strong>E-mail:</strong> {{ contact.email }}</div>
    <div class="p-1"><strong>Địa chỉ:</strong> {{ contact.address }}</div>
    <div class="p-1"><strong>Điện thoại:</strong> {{ contact.phone }}</div>
    <div class="p-1">
      <strong>Liên hệ yêu thích:&nbsp;</strong>
      <i v-if="contact.favorite" class="fas fa-check text-success"></i>
      <i v-else class="fas fa-times text-danger"></i>
    </div>
    <!-- Nút chỉnh sửa -->
    <div class="p-1 mt-2">
      <button class="btn btn-sm btn-primary">
        <i class="fas fa-edit"></i> Chỉnh sửa
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "ContactCard",
  props: {
    contact: { type: Object, required: true },
  },
};
</script>

<style scoped>
.contact-card {
  background-color: #f9f9f9;
}
</style>

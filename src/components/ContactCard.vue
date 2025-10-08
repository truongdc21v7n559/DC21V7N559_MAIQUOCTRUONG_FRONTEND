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

    <!-- Nút hành động -->
    <div class="p-1 mt-2 d-flex gap-2">
      <!-- Hiệu chỉnh -->
      <router-link
        :to="{ name: 'contact.edit', params: { id: contact._id } }"
        class="btn btn-sm btn-warning"
      >
        <i class="fas fa-edit"></i> Hiệu chỉnh
      </router-link>

      <!-- Xóa -->
      <button class="btn btn-sm btn-danger" @click="deleteContact">
        <i class="fas fa-trash"></i> Xóa
      </button>

      <!-- Thoát -->
      <button class="btn btn-sm btn-secondary" @click="cancelView">
        <i class="fas fa-times"></i> Thoát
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
  emits: ["delete-contact"],
  methods: {
    deleteContact() {
      if (confirm(`Bạn có chắc muốn xóa liên hệ "${this.contact.name}"?`)) {
        this.$emit("delete-contact", this.contact._id);
      }
    },
    cancelView() {
      // Quay về danh sách chính
      this.$router.push({ name: "contactbook" });
    },
  },
};
</script>

<style scoped>
.contact-card {
  background-color: #f9f9f9;
}
.d-flex {
  display: flex;
}
.gap-2 {
  gap: 0.5rem;
}
</style>

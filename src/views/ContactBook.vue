<template>
  <div class="container mt-4">
    <div class="row">
      <!-- Danh sách liên hệ + nút hành động -->
      <div class="col-md-4">
        <h4>Danh sách liên hệ</h4>
        <InputSearch v-model="searchText" placeholder="Tìm theo tên..." />

        <ContactList
          :contacts="filteredContacts"
          :activeIndex="activeIndex"
          @update:activeIndex="activeIndex = $event"
        />

        <!-- Nút làm mới, thêm mới, xóa tất cả -->
        <div class="mt-3 d-flex justify-content-between">
          <button class="btn btn-sm btn-primary" @click="refreshList">
            <i class="fas fa-redo"></i> Làm mới
          </button>
          <button class="btn btn-sm btn-success" @click="goToAddContact">
            <i class="fas fa-plus"></i> Thêm mới
          </button>
          <button class="btn btn-sm btn-danger" @click="removeAllContacts">
            <i class="fas fa-trash"></i> Xóa tất cả
          </button>
        </div>
      </div>

      <!-- Chi tiết liên hệ -->
      <div class="col-md-8" v-if="activeContact">
        <h4>Chi tiết liên hệ</h4>
        <ContactCard
          :contact="activeContact"
          @delete-contact="handleDeleteContact"
        />

        <!-- Nút Hiệu chỉnh -->
        <router-link
          :to="{ name: 'contact.edit', params: { id: activeContact._id } }"
        >
          <span class="mt-2 badge badge-warning">
            <i class="fas fa-edit"></i> Hiệu chỉnh
          </span>
        </router-link>

        <!-- Thông tin chi tiết -->
        <div class="mt-3">
          <p><strong>Email:</strong> {{ activeContact.email }}</p>
          <p><strong>Điện thoại:</strong> {{ activeContact.phone }}</p>
          <p><strong>Địa chỉ:</strong> {{ activeContact.address }}</p>
          <p><strong>Nghề nghiệp:</strong> {{ activeContact.profession }}</p>
          <!-- thêm nghề nghiệp -->
          <p>
            <strong>Yêu thích:</strong>
            <span v-if="activeContact.favorite">⭐ Có</span>
            <span v-else>Không</span>
          </p>
        </div>
      </div>

      <div class="col-md-8" v-else>
        <p>Vui lòng chọn một liên hệ để xem chi tiết.</p>
      </div>
    </div>
  </div>
</template>

<script>
import ContactList from "@/components/ContactList.vue";
import ContactCard from "@/components/ContactCard.vue";
import InputSearch from "@/components/InputSearch.vue";
import ContactService from "@/services/contact.service";

export default {
  name: "ContactBook",
  components: { ContactList, ContactCard, InputSearch },
  data() {
    return {
      contacts: [],
      activeIndex: -1,
      searchText: "",
    };
  },
  computed: {
    filteredContacts() {
      if (!this.searchText) return this.contacts;
      return this.contacts.filter((c) =>
        c.name.toLowerCase().includes(this.searchText.toLowerCase())
      );
    },
    activeContact() {
      return this.filteredContacts[this.activeIndex] || null;
    },
  },
  methods: {
    async refreshList() {
      try {
        this.contacts = await ContactService.getAll();
        this.activeIndex = -1;
      } catch (error) {
        console.error(error);
      }
    },
    goToAddContact() {
      this.$router.push({ name: "contact.add" });
    },
    async removeAllContacts() {
      if (confirm("Bạn có chắc muốn xóa tất cả liên hệ?")) {
        try {
          await ContactService.deleteAll();
          this.refreshList();
        } catch (error) {
          console.error(error);
        }
      }
    },
    async handleDeleteContact(id) {
      if (confirm("Bạn có chắc muốn xóa liên hệ này?")) {
        try {
          await ContactService.delete(id);
          this.refreshList();
        } catch (error) {
          console.error(error);
        }
      }
    },
  },
  mounted() {
    this.refreshList();
  },
};
</script>

<style scoped>
.mt-3 {
  margin-top: 1rem;
}
.d-flex {
  display: flex;
  justify-content: space-between;
  gap: 0.5rem;
}
</style>

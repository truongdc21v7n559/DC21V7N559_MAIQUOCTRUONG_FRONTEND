<template>
  <div class="container mt-4">
    <div class="row">
      <!-- Danh sách liên hệ -->
      <div class="col-md-4">
        <h4>Danh sách liên hệ</h4>
        <InputSearch v-model="searchTerm" placeholder="Tìm theo tên..." />
        <ContactList
          :contacts="filteredContacts"
          :activeIndex="activeIndex"
          @update:activeIndex="activeIndex = $event"
        />
      </div>

      <!-- Chi tiết liên hệ -->
      <div class="col-md-8" v-if="activeContact">
        <ContactCard :contact="activeContact" />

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
          <p>
            <strong>Yêu thích:</strong>
            <span v-if="activeContact.favorite">⭐ Có</span>
            <span v-else>Không</span>
          </p>
        </div>
      </div>

      <!-- Thông báo khi chưa chọn liên hệ -->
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
  components: {
    ContactList,
    ContactCard,
    InputSearch,
  },
  data() {
    return {
      contacts: [],
      activeIndex: -1,
      searchTerm: "",
    };
  },
  computed: {
    filteredContacts() {
      if (!this.searchTerm) return this.contacts;
      return this.contacts.filter((c) =>
        c.name.toLowerCase().includes(this.searchTerm.toLowerCase())
      );
    },
    activeContact() {
      return this.contacts[this.activeIndex] || null;
    },
  },
  async created() {
    try {
      this.contacts = await ContactService.getAll();
    } catch (error) {
      console.error("Không thể lấy danh bạ:", error);
    }
  },
};
</script>

<style scoped>
.mt-2 {
  margin-top: 0.5rem;
}
.mt-3 {
  margin-top: 1rem;
}
</style>

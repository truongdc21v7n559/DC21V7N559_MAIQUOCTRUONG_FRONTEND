<template>
  <!-- Wrapper căn giữa màn hình -->
  <div class="input-wrapper">
    <div class="input-group">
      <input
        type="text"
        class="form-control"
        placeholder="Nhập thông tin cần tìm"
        :value="modelValue"
        @input="updateModelValue"
        @keyup.enter="submit"
      />
      <button class="btn btn-outline-secondary" type="button" @click="submit">
        <i class="fas fa-search"></i> Tìm kiếm
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "InputSearch",
  props: { modelValue: { type: String, default: "" } },
  emits: ["submit", "update:modelValue"],
  methods: {
    updateModelValue(e) {
      this.$emit("update:modelValue", e.target.value);
    },
    submit() {
      this.$emit("submit");
    },
  },
};
</script>

<style scoped>
/* Wrapper căn giữa màn hình */
.input-wrapper {
  display: flex;
  justify-content: center; /* căn giữa ngang */
  margin: 1rem 0; /* cách header và nội dung khác */
}

/* Input nhóm */
.input-group {
  max-width: 400px;
  width: 100%;
}

.form-control {
  border-radius: 0.25rem 0 0 0.25rem;
}

.btn {
  border-radius: 0 0.25rem 0.25rem 0;
  display: flex;
  align-items: center;
}

.btn i {
  margin-right: 0.3rem;
}
</style>

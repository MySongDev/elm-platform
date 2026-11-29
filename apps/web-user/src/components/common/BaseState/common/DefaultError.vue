<script setup>
defineProps({
  title: {
    type: String,
    default: '加载失败',
  },
  description: String,
  retryText: {
    type: String,
    default: '重试',
  },
})

defineEmits(['retry'])
</script>

<template>
  <div class="error">
    <p>{{ title }}</p>
    <p
      v-if="description"
      class="error-desc"
    >
      {{ description }}
    </p>
    <button
      type="button"
      @click="$emit('retry')"
    >
      {{ retryText }}
    </button>
  </div>
</template>

<style scoped>
.error {
  text-align: center;
}

.error-desc {
  max-width: 36ch;
  padding: 0 12px;
  margin: 4px auto 0;
  font-size: 14px;
  line-height: 1.5;
  color: #595959;
  overflow-wrap: anywhere;
}

button {
  padding: 4px 10px;
  margin-top: 8px;
  color: #fff;
  background: #fb7299;
  border: none;
  border-radius: 4px;
}
</style>

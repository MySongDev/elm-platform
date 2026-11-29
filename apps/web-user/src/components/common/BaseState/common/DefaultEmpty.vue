<script setup>
defineProps({
  text: {
    type: String,
    default: '什么都没有',
  },
  actionText: String,
})

defineEmits(['action'])
</script>

<template>
  <div class="empty">
    <p>{{ text }}</p>
    <van-button
      v-if="actionText"
      class="empty-action"
      type="primary"
      native-type="button"
      @click="$emit('action')"
    >
      {{ actionText }}
    </van-button>
  </div>
</template>

<style scoped>
.empty {
  color: #aaa;
  text-align: center;
}

.empty-action {
  margin-top: 8px;
}
</style>

<script setup>
defineProps({
  loading: Boolean,
  finished: Boolean,
  failed: Boolean,
})

const emit = defineEmits(['retry'])
</script>

<template>
  <div class="list-load-more">
    <div
      v-if="failed && !loading"
      class="list-load-more__error"
    >
      <span>加载失败</span>
      <button
        type="button"
        class="list-load-more__retry"
        @click="emit('retry')"
      >
        重试
      </button>
    </div>
    <div
      v-else-if="loading"
      class="list-load-more__status"
    >
      <van-loading size="18px">
        加载中...
      </van-loading>
    </div>
    <div
      v-else-if="finished"
      class="list-load-more__status"
    >
      —— 到底了 ——
    </div>
  </div>
</template>

<style lang="scss" scoped>
.list-load-more {
  padding: 15px 0;
  font-size: 12px;
  color: #999;
  text-align: center;
}

.list-load-more__error {
  display: flex;
  gap: 8px;
  align-items: center;
  justify-content: center;
}

.list-load-more__retry {
  padding: 2px 10px;
  color: #3190e8;
  background: #fff;
  border: 1px solid #3190e8;
  border-radius: 4px;
}
</style>

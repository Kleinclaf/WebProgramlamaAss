<script setup>
const props = defineProps({
  items: {
    type: Array,
    default: () => [
      { id: 'slider', label: 'Ana Slider' },
      { id: 'header', label: 'Header' },
      { id: 'footer', label: 'Footer' }
    ]
  },
  modelValue: {
    type: String,
    default: 'slider'
  }
})

const emit = defineEmits(['update:modelValue'])

function selectItem(id) {
  emit('update:modelValue', id)
}
</script>

<template>
  <aside class="menu">
    <h3 class="menu-title">Component Listesi</h3>
    <ul class="menu-list">
      <li
        v-for="item in items"
        :key="item.id"
      >
        <button
          type="button"
          class="menu-btn"
          :class="{ 'menu-btn--active': item.id === modelValue }"
          @click="selectItem(item.id)"
        >
          {{ item.label }}
        </button>
      </li>
    </ul>
  </aside>
</template>

<style scoped>
.menu {
  width: 200px;
  background: #f5f5f5;
  padding: 12px 10px;
  border-right: 1px solid #ddd;
  font-family: Arial, sans-serif;
  font-size: 13px;
}

.menu-title {
  font-size: 14px;
  font-weight: 700;
  margin: 0 0 8px;
}

.menu-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.menu-btn {
  width: 100%;
  text-align: left;
  padding: 6px 8px;
  margin-bottom: 4px;
  border-radius: 4px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 13px;
}

.menu-btn:hover {
  background: #e0e0e0;
}

.menu-btn--active {
  background: #022737;
  color: #fff;
}
</style>

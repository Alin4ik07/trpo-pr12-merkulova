<template>
  <section class="items-grid">
    <ItemCard
      v-for="item in items"
      :key="item.id"
      :item="item"
      :is-selected="item.id === selectedItemId"
      @select="$emit('select', $event)"
      @cycle-status="$emit('cycle-status', $event)"
      @remove="$emit('remove', $event)"
    />
  </section>
</template>

<script>
import ItemCard from './ItemCard.vue'

export default {
  name: 'ItemList',

  components: {
    ItemCard
  },

  props: {
    items: {
      type: Array,
      required: true
    },
    selectedItemId: {
      type: Number,
      default: null
    }
  },

  emits: ['select', 'cycle-status', 'remove']
}
</script>

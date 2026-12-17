<template>
  <article
    class="item-card"
    :class="[`status-${item.status}`, { 'is-selected': isSelected }]"
    @click="$emit('select', item.id)"
  >
    <div class="card-top">
      <span class="status-pill" :class="`pill-${item.status}`">
        {{ statusLabel }}
      </span>
      <span class="priority-badge" :class="`prio-${item.priority}`">
        Приоритет {{ item.priority }}
      </span>
    </div>

    <h3 class="item-title">{{ item.title }}</h3>
    <p class="item-meta">ID записи: #{{ item.id }}</p>

    <div class="card-footer" @click.stop>
      <button
        type="button"
        class="btn btn-sm btn-outline"
        @click="$emit('cycle-status', item.id)"
      >
        Сменить статус
      </button>
      <button
        type="button"
        class="btn btn-sm btn-danger"
        @click="$emit('remove', item.id)"
      >
        Удалить
      </button>
    </div>
  </article>
</template>

<script>
export default {
  name: 'ItemCard',

  props: {
    item: {
      type: Object,
      required: true
    },
    isSelected: {
      type: Boolean,
      default: false
    }
  },

  emits: ['select', 'cycle-status', 'remove'],

  computed: {
    statusLabel() {
      const map = {
        new: 'Новая',
        doing: 'В работе',
        done: 'Готово'
      }
      return map[this.item.status] || this.item.status
    }
  }
}
</script>

<template>
  <section class="filter-panel">
    <div class="filter-tabs" role="tablist" aria-label="Фильтр по статусу">
      <button
        v-for="filter in filters"
        :key="filter.id"
        type="button"
        class="tab-btn"
        :class="{ active: selectedStatus === filter.id }"
        @click="$emit('update:status', filter.id)"
      >
        {{ filter.title }}
      </button>
    </div>

    <div class="filter-controls">
      <input
        type="text"
        :value="searchQuery"
        placeholder="Поиск по названию задачи..."
        class="input-control search-input"
        @input="$emit('update:search', $event.target.value)"
      />

      <select
        :value="sortBy"
        class="input-control select-control"
        @change="$emit('update:sort', $event.target.value)"
      >
        <option value="default">По порядку (ID)</option>
        <option value="priority_desc">Сначала высокий приоритет</option>
        <option value="priority_asc">Сначала низкий приоритет</option>
      </select>

      <button
        v-if="hasActiveFilters"
        type="button"
        class="btn btn-secondary"
        @click="$emit('reset')"
      >
        Сбросить
      </button>
    </div>
  </section>
</template>

<script>
export default {
  name: 'FilterPanel',

  props: {
    filters: {
      type: Array,
      required: true
    },
    selectedStatus: {
      type: String,
      required: true
    },
    searchQuery: {
      type: String,
      default: ''
    },
    sortBy: {
      type: String,
      default: 'default'
    }
  },

  emits: ['update:status', 'update:search', 'update:sort', 'reset'],

  computed: {
    hasActiveFilters() {
      return (
        this.selectedStatus !== 'all' ||
        this.searchQuery.trim() !== '' ||
        this.sortBy !== 'default'
      )
    }
  }
}
</script>

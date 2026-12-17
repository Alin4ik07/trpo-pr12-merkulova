<template>
  <div class="app-shell">
    <header class="app-header">
      <div class="header-top">
        <div>
          <h1>Трекер учебных задач</h1>
          <p class="subtitle">Практическая работа №12 — Vue 3 (Options API)</p>
        </div>

        <div class="state-switcher" v-if="uiStates.length">
          <span class="switcher-label">Демо-состояние UI:</span>
          <button
            v-for="st in uiStates"
            :key="st.state"
            type="button"
            class="state-btn"
            :class="{ active: currentState === st.state }"
            @click="applyUiState(st)"
          >
            {{ st.state }}
          </button>
        </div>
      </div>
    </header>

    <main class="app-main">
      <!-- Состояние LOADING -->
      <section v-if="currentState === 'loading'" class="state-box state-loading">
        <div class="spinner"></div>
        <p>Загрузка списка задач...</p>
      </section>

      <!-- Состояние ERROR -->
      <section v-else-if="currentState === 'error'" class="state-box state-error">
        <h2>Не удалось загрузить данные</h2>
        <p>{{ errorMessage }}</p>
        <button type="button" class="btn btn-primary" @click="loadData">
          Повторить загрузку
        </button>
      </section>

      <!-- Состояния EMPTY и SUCCESS -->
      <template v-else>
        <ItemForm @create="handleCreateItem" />

        <FilterPanel
          :filters="filters"
          :selected-status="selectedStatus"
          :search-query="searchQuery"
          :sort-by="sortBy"
          @update:status="selectedStatus = $event"
          @update:search="searchQuery = $event"
          @update:sort="sortBy = $event"
          @reset="resetFilters"
        />

        <section class="stats-bar">
          <div class="stats-left">
            <span>Всего задач: <strong>{{ activeItems.length }}</strong></span>
            <span>Показано: <strong>{{ filteredItems.length }}</strong></span>
          </div>
          <div v-if="selectedItem" class="selected-banner">
            Выбрана: <strong>{{ selectedItem.title }}</strong> (приоритет {{ selectedItem.priority }})
          </div>
        </section>

        <section v-if="filteredItems.length === 0" class="state-box state-empty">
          <h2>Задачи не найдены</h2>
          <p>Измените параметры фильтрации или добавьте новую задачу выше.</p>
          <button
            type="button"
            class="btn btn-primary"
            @click="resetToSuccess"
          >
            Сбросить фильтры и показать список
          </button>
        </section>

        <ItemList
          v-else
          :items="filteredItems"
          :selected-item-id="selectedItemId"
          @select="handleSelectItem"
          @cycle-status="handleCycleStatus"
          @remove="handleRemoveItem"
        />
      </template>
    </main>
  </div>
</template>

<script>
import FilterPanel from './components/FilterPanel.vue'
import ItemForm from './components/ItemForm.vue'
import ItemList from './components/ItemList.vue'

export default {
  name: 'App',

  components: {
    FilterPanel,
    ItemForm,
    ItemList
  },

  data() {
    return {
      items: [],
      filters: [],
      uiStates: [],
      currentState: 'loading',
      errorMessage: '',
      selectedStatus: 'all',
      searchQuery: '',
      sortBy: 'default',
      selectedItemId: null
    }
  },

  computed: {
    activeItems() {
      return this.currentState === 'empty' ? [] : this.items
    },

    filteredItems() {
      const query = this.searchQuery.trim().toLowerCase()

      const filtered = this.activeItems.filter((item) => {
        const matchesStatus =
          this.selectedStatus === 'all' || item.status === this.selectedStatus
        const matchesQuery =
          query === '' || item.title.toLowerCase().includes(query)

        return matchesStatus && matchesQuery
      })

      if (this.sortBy === 'priority_desc') {
        return [...filtered].sort((a, b) => b.priority - a.priority)
      }
      if (this.sortBy === 'priority_asc') {
        return [...filtered].sort((a, b) => a.priority - b.priority)
      }

      return filtered
    },

    selectedItem() {
      return this.activeItems.find((item) => item.id === this.selectedItemId) || null
    }
  },

  methods: {
    async loadData() {
      this.currentState = 'loading'
      this.errorMessage = ''

      try {
        const [itemsRes, filtersRes, statesRes] = await Promise.all([
          fetch('/data/items.json'),
          fetch('/data/filters.json'),
          fetch('/data/ui_states.json')
        ])

        if (!itemsRes.ok || !filtersRes.ok || !statesRes.ok) {
          throw new Error('Ошибка HTTP при загрузке JSON-файлов из /data/')
        }

        const [itemsData, filtersData, statesData] = await Promise.all([
          itemsRes.json(),
          filtersRes.json(),
          statesRes.json()
        ])

        this.items = Array.isArray(itemsData) ? itemsData : []
        this.filters = Array.isArray(filtersData) ? filtersData : []
        this.uiStates = Array.isArray(statesData) ? statesData : []
        this.currentState = 'success'
      } catch (err) {
        this.errorMessage = err.message || 'Неизвестная ошибка загрузки'
        this.currentState = 'error'
      }
    },

    applyUiState(stateObj) {
      this.currentState = stateObj.state
      if (stateObj.state === 'error') {
        this.errorMessage = stateObj.message || 'Test error'
      }
    },

    resetFilters() {
      this.selectedStatus = 'all'
      this.searchQuery = ''
      this.sortBy = 'default'
    },

    resetToSuccess() {
      this.resetFilters()
      this.currentState = 'success'
    },

    handleCreateItem(payload) {
      const nextId =
        this.items.reduce((max, item) => Math.max(max, Number(item.id) || 0), 0) + 1

      this.items.unshift({
        id: nextId,
        title: payload.title,
        status: payload.status,
        priority: payload.priority
      })

      if (this.currentState === 'empty') {
        this.currentState = 'success'
      }
    },

    handleSelectItem(id) {
      this.selectedItemId = this.selectedItemId === id ? null : id
    },

    handleCycleStatus(id) {
      const order = ['new', 'doing', 'done']
      const target = this.items.find((item) => item.id === id)
      if (!target) return

      const nextIndex = (order.indexOf(target.status) + 1) % order.length
      target.status = order[nextIndex]
    },

    handleRemoveItem(id) {
      this.items = this.items.filter((item) => item.id !== id)
      if (this.selectedItemId === id) {
        this.selectedItemId = null
      }
    }
  },

  mounted() {
    this.loadData()
  }
}
</script>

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
        <section class="stats-bar">
          <span>Всего задач: <strong>{{ activeItems.length }}</strong></span>
          <span>Показано: <strong>{{ filteredItems.length }}</strong></span>
        </section>

        <section v-if="filteredItems.length === 0" class="state-box state-empty">
          <h2>Список задач пуст</h2>
          <p>Нет задач для выбранного состояния или фильтра.</p>
          <button
            v-if="currentState === 'empty'"
            type="button"
            class="btn btn-primary"
            @click="resetToSuccess"
          >
            Вернуть данные (success)
          </button>
        </section>

        <section v-else class="preview-list">
          <p>Загружено задач: {{ filteredItems.length }} (компоненты списка подключим на следующем шаге)</p>
        </section>
      </template>
    </main>
  </div>
</template>

<script>
export default {
  name: 'App',

  data() {
    return {
      items: [],
      filters: [],
      uiStates: [],
      currentState: 'loading',
      errorMessage: '',
      selectedStatus: 'all',
      searchQuery: '',
      selectedItemId: null
    }
  },

  computed: {
    activeItems() {
      return this.currentState === 'empty' ? [] : this.items
    },

    filteredItems() {
      const query = this.searchQuery.trim().toLowerCase()

      return this.activeItems.filter((item) => {
        const matchesStatus =
          this.selectedStatus === 'all' || item.status === this.selectedStatus
        const matchesQuery =
          query === '' || item.title.toLowerCase().includes(query)

        return matchesStatus && matchesQuery
      })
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

    resetToSuccess() {
      this.selectedStatus = 'all'
      this.searchQuery = ''
      this.currentState = 'success'
    }
  },

  mounted() {
    this.loadData()
  }
}
</script>

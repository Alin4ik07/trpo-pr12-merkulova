<template>
  <section class="form-panel">
    <h2>Добавить новую задачу</h2>

    <form class="create-form" @submit.prevent="handleSubmit" novalidate>
      <div class="form-field field-title">
        <label for="task-title">Название задачи <span class="req">*</span></label>
        <input
          id="task-title"
          v-model="title"
          type="text"
          placeholder="Например: Подготовить отчёт по ПР №12"
          class="input-control"
          :class="{ 'input-invalid': errors.title }"
        />
        <span v-if="errors.title" class="field-error">{{ errors.title }}</span>
      </div>

      <div class="form-field">
        <label for="task-status">Статус <span class="req">*</span></label>
        <select
          id="task-status"
          v-model="status"
          class="input-control"
          :class="{ 'input-invalid': errors.status }"
        >
          <option value="new">Новая</option>
          <option value="doing">В работе</option>
          <option value="done">Готово</option>
        </select>
        <span v-if="errors.status" class="field-error">{{ errors.status }}</span>
      </div>

      <div class="form-field">
        <label for="task-priority">Приоритет <span class="req">*</span></label>
        <select
          id="task-priority"
          v-model.number="priority"
          class="input-control"
          :class="{ 'input-invalid': errors.priority }"
        >
          <option :value="1">1 — Низкий</option>
          <option :value="2">2 — Средний</option>
          <option :value="3">3 — Высокий</option>
        </select>
        <span v-if="errors.priority" class="field-error">{{ errors.priority }}</span>
      </div>

      <div class="form-submit">
        <button type="submit" class="btn btn-primary">Добавить</button>
      </div>
    </form>
  </section>
</template>

<script>
export default {
  name: 'ItemForm',

  emits: ['create'],

  data() {
    return {
      title: '',
      status: 'new',
      priority: 2,
      errors: {}
    }
  },

  methods: {
    validate() {
      const nextErrors = {}
      const cleanTitle = this.title.trim()

      if (cleanTitle === '') {
        nextErrors.title = 'Введите название задачи.'
      } else if (cleanTitle.length < 3) {
        nextErrors.title = 'Название должно содержать минимум 3 символа.'
      }

      if (!['new', 'doing', 'done'].includes(this.status)) {
        nextErrors.status = 'Выберите корректный статус.'
      }

      if (![1, 2, 3].includes(Number(this.priority))) {
        nextErrors.priority = 'Укажите приоритет от 1 до 3.'
      }

      this.errors = nextErrors
      return Object.keys(nextErrors).length === 0
    },

    handleSubmit() {
      if (!this.validate()) {
        return
      }

      this.$emit('create', {
        title: this.title.trim(),
        status: this.status,
        priority: Number(this.priority)
      })

      this.title = ''
      this.status = 'new'
      this.priority = 2
      this.errors = {}
    }
  }
}
</script>

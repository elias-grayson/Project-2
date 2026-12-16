<script setup lang="ts">
import { reactive, ref } from 'vue'

type Priority = 'Low' | 'Med' | 'High'

interface Task {
  id: number
  title: string
  description: string
  deadline: string // stored as YYYY-MM-DD
  priority: Priority
  isComplete: boolean
}

const tasks = ref<Task[]>([])
let nextId = 1

// Modal state
const isModalOpen = ref(false)
const modalMode = ref<'add' | 'edit'>('add')
const editingTaskId = ref<number | null>(null)

// Form state
const form = reactive<{
  title: string
  description: string
  deadline: string
  priority: Priority
}>({
  title: '',
  description: '',
  deadline: getTodayISO(),
  priority: 'Low',
})

const errors = reactive<{
  title: string
  description: string
}>({
  title: '',
  description: '',
})

// Toast feedback
const toastMessage = ref('')
let toastTimer: ReturnType<typeof setTimeout> | null = null

function showToast(message: string) {
  toastMessage.value = message
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 3000)
}

function getTodayISO(): string {
  const now = new Date()
  const year = now.getFullYear()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const day = String(now.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

function formatDeadline(isoDate: string): string {
  if (!isoDate) return ''
  const [year, month, day] = isoDate.split('-')
  if (!year || !month || !day) return isoDate
  return `${month}/${day}/${year.slice(-2)}`
}

function resetValidation() {
  errors.title = ''
  errors.description = ''
}

function openAddModal() {
  modalMode.value = 'add'
  editingTaskId.value = null
  form.title = ''
  form.description = ''
  form.deadline = getTodayISO()
  form.priority = 'Low'
  resetValidation()
  isModalOpen.value = true
}

function openEditModal(task: Task) {
  modalMode.value = 'edit'
  editingTaskId.value = task.id
  form.title = task.title
  form.description = task.description
  form.deadline = task.deadline
  form.priority = task.priority
  resetValidation()
  isModalOpen.value = true
}

function closeModal() {
  isModalOpen.value = false
  resetValidation()
}

function validateTitle(): boolean {
  const trimmed = form.title.trim()
  if (!trimmed) {
    errors.title = 'Title is Required!'
    return false
  }
  const duplicate = tasks.value.some(
    (t) => t.title.toLowerCase() === trimmed.toLowerCase()
  )
  if (duplicate) {
    errors.title = 'Title already exists!'
    return false
  }
  errors.title = ''
  return true
}

function validateDescription(): boolean {
  if (!form.description.trim()) {
    errors.description = 'Description is Required!'
    return false
  }
  errors.description = ''
  return true
}

function handleSubmit() {
  if (modalMode.value === 'add') {
    const isTitleValid = validateTitle()
    const isDescValid = validateDescription()
    if (!isTitleValid || !isDescValid) return

    tasks.value.push({
      id: nextId++,
      title: form.title.trim(),
      description: form.description.trim(),
      deadline: form.deadline,
      priority: form.priority,
      isComplete: false,
    })

    closeModal()
    showToast('Task added successfully!')
  } else {
    const isDescValid = validateDescription()
    if (!isDescValid || editingTaskId.value === null) return

    const target = tasks.value.find((t) => t.id === editingTaskId.value)
    if (target) {
      target.description = form.description.trim()
      target.deadline = form.deadline
      target.priority = form.priority
    }

    closeModal()
    showToast('Task updated successfully!')
  }
}

function deleteTask(id: number) {
  tasks.value = tasks.value.filter((t) => t.id !== id)
  showToast('Task deleted successfully!')
}
</script>

<template>
  <div class="app-wrapper">
    <!-- Top Banner -->
    <header class="app-bar">
      <div class="app-bar-title">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M3 18h18v-2H3v2zm0-5h18v-2H3v2zm0-7v2h18V6H3z" />
        </svg>
        <span>FRAMEWORKS</span>
      </div>

      <button type="button" class="app-bar-add-btn" @click="openAddModal">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path
            d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm5 11h-4v4h-2v-4H7v-2h4V7h2v4h4v2z"
          />
        </svg>
        <span>ADD</span>
      </button>
    </header>

    <!-- Task Table -->
    <main class="table-container">
      <table class="task-table">
        <thead>
          <tr>
            <th>Title</th>
            <th>Description</th>
            <th>Deadline</th>
            <th>Priority</th>
            <th>Is Complete</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="task in tasks" :key="task.id">
            <td>{{ task.title }}</td>
            <td>{{ task.description }}</td>
            <td>{{ formatDeadline(task.deadline) }}</td>
            <td>{{ task.priority.toLowerCase() }}</td>
            <td>
              <label class="checkbox-wrapper">
                <input v-model="task.isComplete" type="checkbox" />
              </label>
            </td>
            <td>
              <div class="action-group">
                <button
                  v-if="!task.isComplete"
                  type="button"
                  class="btn btn-primary"
                  @click="openEditModal(task)"
                >
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <path
                      d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04a1.003 1.003 0 0 0 0-1.42l-2.34-2.34a1.003 1.003 0 0 0-1.42 0l-1.83 1.83 3.75 3.75 1.84-1.82z"
                    />
                  </svg>
                  <span>UPDATE</span>
                </button>

                <button
                  type="button"
                  class="btn btn-danger"
                  @click="deleteTask(task.id)"
                >
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <path
                      d="M12 2C6.47 2 2 6.47 2 12s4.47 10 10 10 10-4.47 10-10S17.53 2 12 2zm5 13.59L15.59 17 12 13.41 8.41 17 7 15.59 10.59 12 7 8.41 8.41 7 12 10.59 15.59 7 17 8.41 13.41 12 17 15.59z"
                    />
                  </svg>
                  <span>DELETE</span>
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </main>

    <!-- Add / Edit Task Dialog -->
    <div v-if="isModalOpen" class="modal-backdrop" @click.self="closeModal">
      <div class="modal-card" role="dialog" aria-modal="true">
        <div class="modal-header">
          <svg
            v-if="modalMode === 'add'"
            width="20"
            height="20"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm5 11h-4v4h-2v-4H7v-2h4V7h2v4h4v2z"
            />
          </svg>
          <svg
            v-else
            width="20"
            height="20"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04a1.003 1.003 0 0 0 0-1.42l-2.34-2.34a1.003 1.003 0 0 0-1.42 0l-1.83 1.83 3.75 3.75 1.84-1.82z"
            />
          </svg>
          <span>{{ modalMode === 'add' ? 'Add Task' : 'Edit Task' }}</span>
        </div>

        <form @submit.prevent="handleSubmit" novalidate>
          <div class="modal-body">
            <!-- Title (Add mode only) -->
            <div v-if="modalMode === 'add'" class="field-group">
              <div class="outlined-input-box" :class="{ 'has-error': Boolean(errors.title) }">
                <label v-if="form.title || errors.title" class="outlined-label" for="task-title">
                  Title
                </label>
                <input
                  id="task-title"
                  v-model="form.title"
                  type="text"
                  class="outlined-input"
                  placeholder="Title"
                  @blur="validateTitle"
                  @input="validateTitle"
                />
              </div>
              <span v-if="errors.title" class="error-text">{{ errors.title }}</span>
            </div>

            <!-- Description -->
            <div class="field-group">
              <div
                class="outlined-input-box"
                :class="{ 'has-error': Boolean(errors.description) }"
              >
                <label
                  v-if="form.description || errors.description"
                  class="outlined-label"
                  for="task-desc"
                >
                  Description
                </label>
                <input
                  id="task-desc"
                  v-model="form.description"
                  type="text"
                  class="outlined-input"
                  placeholder="Description"
                  @blur="validateDescription"
                  @input="validateDescription"
                />
              </div>
              <span v-if="errors.description" class="error-text">{{ errors.description }}</span>
            </div>

            <!-- Deadline -->
            <div class="field-group">
              <div class="outlined-input-box">
                <label class="outlined-label" for="task-deadline">Deadline</label>
                <input
                  id="task-deadline"
                  v-model="form.deadline"
                  type="date"
                  class="outlined-input"
                />
              </div>
            </div>

            <!-- Priority -->
            <div class="priority-group">
              <span class="priority-label">Priority</span>
              <div class="radio-row">
                <label class="radio-option">
                  <input v-model="form.priority" type="radio" value="Low" />
                  <span>Low</span>
                </label>
                <label class="radio-option">
                  <input v-model="form.priority" type="radio" value="Med" />
                  <span>Med</span>
                </label>
                <label class="radio-option">
                  <input v-model="form.priority" type="radio" value="High" />
                  <span>High</span>
                </label>
              </div>
            </div>
          </div>

          <div class="modal-footer">
            <button type="submit" class="btn btn-primary">
              <svg
                v-if="modalMode === 'add'"
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="currentColor"
                aria-hidden="true"
              >
                <path
                  d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm5 11h-4v4h-2v-4H7v-2h4V7h2v4h4v2z"
                />
              </svg>
              <svg
                v-else
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="currentColor"
                aria-hidden="true"
              >
                <path
                  d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04a1.003 1.003 0 0 0 0-1.42l-2.34-2.34a1.003 1.003 0 0 0-1.42 0l-1.83 1.83 3.75 3.75 1.84-1.82z"
                />
              </svg>
              <span>{{ modalMode === 'add' ? 'ADD' : 'EDIT' }}</span>
            </button>

            <button type="button" class="btn btn-danger" @click="closeModal">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                <path
                  d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zM4 12c0-4.42 3.58-8 8-8 1.85 0 3.55.63 4.9 1.69L5.69 16.9A7.902 7.902 0 0 1 4 12zm8 8c-1.85 0-3.55-.63-4.9-1.69L18.31 7.1A7.902 7.902 0 0 1 20 12c0 4.42-3.58 8-8 8z"
                />
              </svg>
              <span>CANCEL</span>
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Success and failure toast -->
    <div v-if="toastMessage" class="toast" role="status">
      {{ toastMessage }}
    </div>
  </div>
</template>

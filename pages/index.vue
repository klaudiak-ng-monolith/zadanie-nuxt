<template>
  <v-container fluid>
    <v-row justify="center">
      <v-col cols="12" sm="8" md="6" lg="5">
        <v-card class="mt-10 elevation-4">
          <v-card-title class="text-h4 text-center bg-primary pa-5">
            <span class="text-white">Lista TODO</span>
          </v-card-title>

          <v-card-text class="pa-6">
            <v-text-field
              v-model="newTask"
              label="Nowe zadanie"
              placeholder="Wpisz zadanie i naciśnij Enter"
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-plus-circle"
              @keyup.enter="addTask"
              clearable
              class="mb-6"
            ></v-text-field>

            <v-list v-if="tasks.length > 0" lines="two" class="pa-0">
              <TransitionGroup name="list" tag="div">
                <v-list-item
                  v-for="(task, index) in tasks"
                  :key="task.id"
                  class="mb-3 elevation-2 rounded-lg"
                  :class="{ 'bg-grey-lighten-4': task.completed }"
                >
                  <template v-slot:prepend>
                    <v-list-item-action start>
                      <v-checkbox-btn
                        v-model="task.completed"
                        color="primary"
                      ></v-checkbox-btn>
                    </v-list-item-action>
                  </template>

                  <v-list-item-title
                    :class="{ 'text-decoration-line-through text-grey': task.completed }"
                    class="font-weight-medium"
                  >
                    {{ task.text }}
                  </v-list-item-title>

                  <v-badge
                    color="info"
                    content="Ukończona"
                    :modelValue="task.completed"
                    inline
                  ></v-badge>

                  <template v-slot:append>
                    <div class="d-flex ga-2">
                      <v-btn
                        icon="mdi-arrow-up"
                        size="small"
                        variant="tonal"
                        color="primary"
                        :disabled="index === 0"
                        @click="moveUp(index)"
                      ></v-btn>

                      <v-btn
                        icon="mdi-arrow-down"
                        size="small"
                        variant="tonal"
                        color="primary"
                        :disabled="index === tasks.length - 1"
                        @click="moveDown(index)"
                      ></v-btn>

                      <v-btn
                        icon="mdi-delete"
                        size="small"
                        variant="tonal"
                        color="error"
                        @click="removeTask(index)"
                      ></v-btn>
                    </div>
                  </template>
                </v-list-item>
              </TransitionGroup>
            </v-list>

            <v-alert
              v-else
              type="info"
              variant="tonal"
              class="mt-4"
            >
              <v-alert-title>Brak zadań</v-alert-title>
              Dodaj swoje pierwsze zadanie używając pola powyżej!
            </v-alert>
          </v-card-text>

          <v-card-actions class="bg-grey-lighten-5 pa-4">
            <v-spacer></v-spacer>
            <span class="text-caption text-grey-darken-2">
              Zadania: {{ tasks.length }} | Ukończone: {{ completedCount }}
            </span>
            <v-spacer></v-spacer>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
interface Task {
  id: number
  text: string
  completed: boolean
}

// Stan dla nowego zadania
const newTask = ref('')

const tasks = ref<Task[]>([
  { id: 1, text: 'Nauczyć się Vue.js', completed: false },
  { id: 2, text: 'Zrobić zakupy', completed: false },
  { id: 3, text: 'Przeczytać książkę', completed: true },
  { id: 4, text: 'Pójść na spacer', completed: false },
])

let nextId = 5

const completedCount = computed(() => {
  return tasks.value.filter(task => task.completed).length
})

const addTask = () => {
  if (newTask.value.trim()) {
    tasks.value.unshift({
      id: nextId++,
      text: newTask.value.trim(),
      completed: false
    })
    newTask.value = ''
  }
}

const removeTask = (index: number) => {
  tasks.value.splice(index, 1)
}

const moveUp = (index: number) => {
  if (index > 0) {
    const task = tasks.value[index]
    tasks.value.splice(index, 1)
    tasks.value.splice(index - 1, 0, task)
  }
}

const moveDown = (index: number) => {
  if (index < tasks.value.length - 1) {
    const task = tasks.value[index]
    tasks.value.splice(index, 1)
    tasks.value.splice(index + 1, 0, task)
  }
}

useHead({
  title: 'TODO Lista - Zarządzaj swoimi zadaniami',
  meta: [
    {
      name: 'description',
      content: 'Prosta aplikacja TODO do zarządzania codziennymi zadaniami'
    }
  ]
})
</script>

<style scoped>
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-leave-active {
  position: absolute;
  width: 100%;
}
</style>
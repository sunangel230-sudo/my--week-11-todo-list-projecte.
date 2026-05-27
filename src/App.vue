<template>
  <v-app>
    <v-container class="py-10" style="background:#f5f5fb; min-height:100vh">

      <!-- TITLE -->
      <v-row justify="center" class="mb-8">
        <v-col cols="12" class="text-center">
          <h1 class="text-h2 font-weight-black" style="color:#5a5a7c">
            TODO LIST
          </h1>
        </v-col>
      </v-row>

      <!-- CONTROLS -->
      <v-row align="center" justify="space-between" class="mb-6">

        <!-- ADD BUTTON -->
        <v-col cols="12" sm="3">
          <v-btn color="indigo" size="x-large" rounded="lg">
            Add Task
          </v-btn>
        </v-col>

        <!-- FILTER -->
        <v-col cols="12" sm="2">
          <v-select
            label="All"
            :items="['All','Completed','Pending']"
            variant="solo"
            flat
            hide-details
            bg-color="#dcdceb"
          />
        </v-col>

      </v-row>

      <!-- LIST CONTAINER -->
      <v-card
        class="pa-5"
        rounded="xl"
        elevation="0"
        style="background:#e8e8f3"
      >

        <v-list bg-color="transparent">

          <!-- STATIC ITEMS -->
          <v-list-item class="mb-4 px-0">
            <TodoCard title="Create a Vuetify Project✌️" date="5:23 AM, 01/06/2022" />
          </v-list-item>

          <v-list-item class="mb-4 px-0">
            <TodoCard title="Learn Vuetify🖤" date="5:22 AM, 01/06/2022" />
          </v-list-item>

          <v-list-item class="mb-0 px-0">
            <TodoCard
              title="Create a Todo App 👨‍💻"
              date="5:21 AM, 01/06/2022"
              completed
            />
          </v-list-item>

        </v-list>

      </v-card>

    </v-container>
  </v-app>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import TodoCard from './components/TodoCard.vue'
import { supabase } from './supabase'

const tasks = ref([])
const filter = ref('All')
</script>
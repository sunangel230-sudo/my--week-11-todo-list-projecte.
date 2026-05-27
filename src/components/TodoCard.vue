<template>
  <v-card class="pa-4" rounded="lg" elevation="0">

    <v-row align="center" justify="space-between">

      <!-- LEFT -->
      <v-col cols="12" sm="8">
        <div class="d-flex align-center">

          <v-checkbox
            hide-details
            density="compact"
            color="indigo"
            class="mr-3"
            :model-value="completed"
          />

          <div>
            <div
              class="text-h6 font-weight-bold"
              :style="completed ? 'text-decoration:line-through;opacity:0.6' : ''"
            >
              {{ title }}
            </div>

            <div class="text-subtitle-2 text-grey">
              {{ date }}
            </div>
          </div>

        </div>
      </v-col>

      <!-- ACTIONS -->
      <v-col cols="12" sm="4" class="d-flex justify-end">

        <v-btn icon variant="text">
          <v-icon>mdi-pencil</v-icon>
        </v-btn>

        <v-btn icon variant="text">
          <v-icon>mdi-delete</v-icon>
        </v-btn>

      </v-col>

    </v-row>

  </v-card>
</template>

<script setup>
defineProps({
  title: String,
  date: String,
  completed: Boolean
})
</script>
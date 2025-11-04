<script setup>
import DateCalendar from "./DateCalendar.vue";
</script>

<template>
  <div class="container m-auto grid grid-cols-1">
    <div class="mx-auto max-w-2xl py-4 sm:py-8 lg:pt-16">
      <div>
        <DateCalendar
          :key="key"
          :initialDate="initialData"
          v-model:date="selectedDate"
          :lang="locale"
        />
      </div>
      <div>
        <div>
          Locale:
          <select v-model="locale">
            <option value="en">en</option>
            <option value="ru">ru</option>
          </select>
        </div>
      </div>
      <div>
        InitialDate: {{ initialData }}
        <button
          class="px-3 py-1.5 text-sm bg-blue-500 text-white rounded"
          @click="
            initialData = '';
            key += 1;
          "
        >
          Clear
        </button>
      </div>
      <div>Selected Date: {{ selectedDate }}</div>
    </div>
  </div>
</template>

<style scoped></style>

<script>
export default {
  data() {
    return {
      initialData: "2010-02-23",
      locale: "en",
      selectedDate: "",
      key: 0,
    };
  },
};
</script>

<template>
  <div class="w-80 bg-white border border-gray-300 rounded shadow-sm">
    <div class="flex items-center justify-between px-4 py-3 border-b border-gray-300">
      <button class="text-gray-700 hover:text-gray-900 cursor-pointer" @click="prevMonth">
        <svg class="w-5 h-5" fill="currentColor" view-box="0 0 20 20">
          <path
            fillr-rule="evenodd"
            d="M12.707 5.293a1 1 0 010 1.414L9.414 10l3.293 3.293a1 1 0 01-1.414 1.414l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 0z"
            clip-rule="evenodd"
          />
        </svg>
      </button>
      <div class="text-gray-900 font-medium">
        <select
          v-model="selectedMonth"
          @change="updateDays"
          className="bg-transparent border-none background-none text-gray-800 cursor-pointer focus:outline-none appearance-none"
        >
          <option v-for="month in months" :value="month" :key="month">
            {{ monthShortName(month - 1) }}
          </option>
        </select>

        <select
          v-model="selectedYear"
          @change="updateDays"
          className="bg-transparent background-none border-none text-gray-800 cursor-pointer focus:outline-none appearance-none"
        >
          <option v-for="year in years" :value="year" :key="year">
            {{ year }}
          </option>
        </select>
      </div>
      <button class="text-gray-700 hover:text-gray-900 cursor-pointer" @click="nextMonth">
        <svg class="w-5 h-5" fill="currentColor" view-box="0 0 20 20">
          <path
            fill-rule="evenodd"
            d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z"
            clip-rule="evenodd"
          />
        </svg>
      </button>
    </div>

    <div class="p-4">
      <div class="grid grid-cols-7 gap-1 mb-2">
        <div
          v-for="weekday in locale.weekdaysShort"
          :key="{ weekday }"
          class="text-center text-sm font-medium text-gray-600 py-1"
        >
          {{ weekday }}
        </div>
      </div>

      <div class="grid grid-cols-7 gap-1">
        <div
          v-for="i in Array.from({ length: startingDayOfWeek - 1 }, (v, k) => k)"
          :key="`empty-${i}`"
          class="p-2"
        ></div>
        <div
          v-for="day in days"
          :key="day"
          class="text-center py-2 text-sm border"
          :class="{
            'border-blue-400 text-white-700': selectedDay === day,
            'border-transparent text-gray-700 hover:bg-gray-100 rounded cursor-pointer':
              selectedDay !== day,
          }"
          @click="selectDay(day)"
        >
          {{ day }}
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, computed, watch } from "vue";

const props = defineProps({
  initialDate: String,
  date: String,
  lang: {
    type: String,
    required: false,
    default: "en",
    validator: (value) => {
      const validLangs = ["en", "ru"];
      if (!validLangs.includes(value)) {
        console.warn(`Invalid lang prop: "${value}". Must be one of: ${validLangs.join(", ")}`);
        return false;
      }
      return true;
    },
  },
});

const locales = {
  ru: {
    months: [
      "Январь",
      "Февраль",
      "Март",
      "Апрель",
      "Май",
      "Июнь",
      "Июль",
      "Август",
      "Сентябрь",
      "Октябрь",
      "Ноябрь",
      "Декабрь",
    ],
    monthsShort: [
      "Янв",
      "Фев",
      "Мар",
      "Апр",
      "Май",
      "Июн",
      "Июл",
      "Авг",
      "Сен",
      "Окт",
      "Ноя",
      "Дек",
    ],
    weekdays: ["Понедельник", "Вторник", "Среда", "Четверг", "Пятница", "Суббота", "Воскресенье"],
    weekdaysShort: ["Пн", "Вт", "Ср", "Чт", "Пт", "Сб", "Вс"],
  },
  en: {
    months: [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June",
      "July",
      "August",
      "September",
      "October",
      "November",
      "December",
    ],
    monthsShort: [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov",
      "Dec",
    ],
    weekdays: ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    weekdaysShort: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
  },
};

const initialData = {
  year: new Date().getFullYear(),
  month: new Date().getMonth() + 1,
  day: new Date().getDate(),
};

if (props.initialDate) {
  const [year, month, day] = props.initialDate.split("-").map(Number);
  initialData.year = year;
  initialData.month = month;
  initialData.day = day;
}

const selectedYear = ref(initialData.year);
const selectedMonth = ref(initialData.month);
const selectedDay = ref(initialData.day);
const locale = ref(locales.en);
const years = ref(Array.from({ length: 90 }, (v, k) => new Date().getFullYear() + k - 80));
const months = ref(Array.from({ length: 12 }, (v, k) => k + 1));
const days = ref(
  Array.from(
    { length: new Date(selectedYear.value, selectedMonth.value - 1, 0).getDate() },
    (_v, k) => k + 1
  )
);

const emit = defineEmits(["update:date"]);

watch(
  () => props.lang,
  (newLang) => {
    locale.value = locales[newLang] || locales.en;
  },
  { immediate: true }
);

if (props.lang && (locale.value = locales[props.lang])) {
  locale.value = locales[props.lang];
}

const selectedDate = computed({
  get() {
    return new Date(selectedYear.value, selectedMonth.value - 1, selectedDay.value);
  },
  set(value) {
    selectedYear.value = value.getFullYear();
    selectedMonth.value = value.getMonth() + 1;
    selectedDay.value = value.getDate();
  },
});
const startingDayOfWeek = computed({
  get() {
    return new Date(selectedYear.value, selectedMonth.value - 1, 1).getDay();
  },
});

const updateDays = () => {
  const daysInMonth = new Date(selectedYear.value, selectedMonth.value, 0).getDate();

  days.value = Array.from({ length: daysInMonth }, (_v, k) => k + 1);
};

const prevMonth = () => {
  if (selectedMonth.value === 1) {
    selectedMonth.value = 12;
    selectedYear.value -= 1;
  } else {
    selectedMonth.value -= 1;
  }

  updateDays();
};

const nextMonth = () => {
  if (selectedMonth.value === 12) {
    selectedMonth.value = 1;
    selectedYear.value += 1;
  } else {
    selectedMonth.value += 1;
  }

  updateDays();
};

const monthShortName = (monthIndex) => {
  return locale.value.monthsShort[monthIndex];
};

const selectDay = (day) => {
  selectedDay.value = day;
  selectedDate.value = new Date(selectedYear.value, selectedMonth.value - 1, selectedDay.value);

  emit(
    "update:date",
    `${selectedYear.value}-${String(selectedMonth.value).padStart(2, "0")}-${String(
      selectedDay.value
    ).padStart(2, "0")}`
  );
};

selectDay(initialData.day);
updateDays();
</script>

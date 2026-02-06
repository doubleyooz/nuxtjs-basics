<template>
  <div class="grid grid-cols-7 w-full max-w-[400px] mx-auto">
    <div v-for="day in days" :key="day" class="">
      <app-box :day="day" class="border-b border-r border-gray-800"
        :class="[
          day - 7 < 1 && 'border-t',
          (day - 1) % 7 === 0 && 'border-l']" />
    </div>
  </div>
</template>

<script setup lang="ts">
type ValidDays = 28 | 29 | 30 | 31;
export interface CalendarComponentType {
  days?: ValidDays;
}

const props = withDefaults(defineProps<CalendarComponentType>(), {
  days: 30,
});

</script>

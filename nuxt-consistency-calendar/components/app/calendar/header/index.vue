<template>
   <div v-for="day in days" :key="day" class="">
      <app-calendar-header-day :text="day" italic/>
    </div>
</template>
<script lang="ts" setup>
import type { CalendarHeaderValidDayType } from './day.vue';

const days: CalendarHeaderValidDayType[] = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
</script>
<template>
    <div>
        <app-calendar-banner :overlay-text="overlayText" />
        <div class="grid grid-cols-7 w-full max-w-fit mx-auto px-2">
            <app-calendar-header />

            <app-calendar-box v-for="day in days + startingDay" :key="day" :day="day - startingDay" size="large"
                class="border-b border-r border-gray-800" :class="[
                    day - 7 < 1 && 'border-t',
                    (day - 1) % 7 === 0 && 'border-l']" :state="dayStates[day] ?? 'none'" :editable="day > startingDay"
                @update:state="newState => updateDayState(day, newState)" />


        </div>
    </div>

</template>

<script setup lang="ts">
import type { BoxStateType } from './box.vue';

type ValidDays = 28 | 29 | 30 | 31;
type StartingDay = 1 | 2 | 3 | 4 | 5 | 6;
export interface CalendarComponentType {
    days?: ValidDays;
    startingDay?: StartingDay;
    overlayText?: string;
}

const props = withDefaults(defineProps<CalendarComponentType>(), {
    days: 31,
    startingDay: 6,
    overlayText: 'October countdown',
});

const dayStates = ref<Record<number, BoxStateType>>({})

function updateDayState(day: number, newState: BoxStateType) {
    dayStates.value[day] = newState;
    console.log(`Day ${day} state updated to: ${newState}`);
}

</script>

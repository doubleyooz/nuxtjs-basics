<template>
    <div class="flex justify-center items-center px-1 text-xs" 
    :class="[sizeClasses, italic && 'italic']">
        {{ text }}
    </div>

</template>
<script lang="ts" setup>
export type CalendarHeaderValidDayType = 'Sunday' | 'Monday' | 'Tuesday' | 'Wednesday' | 'Thursday' | 'Friday' | 'Saturday' | 'Sun' | 'Mon' | 'Tue' | 'Wed' | 'Thu' | 'Fri' | 'Sat';
export interface CalendarHeaderDayComponentType {
    text: CalendarHeaderValidDayType;
    size?: CalendarHeaderDaySizeType;
    italic?: boolean;
    showNonPositive?: boolean;
}
export type CalendarHeaderDaySizeType = 'small' | 'medium' | 'large';

const props = withDefaults(defineProps<CalendarHeaderDayComponentType>(), {
    text: 'Friday',
    size: 'medium',
    italic: false,
});


const sizeClasses = {
  small: 'w-full min-w-5 h-5 text-[7px]',
  medium: 'w-full min-w-6 h-6 text-[9px]',
  large: 'w-full min-w-7 h-7 text-[11px]',
}[props.size]

</script>

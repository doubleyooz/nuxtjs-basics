<template>
  <div class="flex justify-start items-start px-1 "
   :class="[sizeClasses, border ? 'border border-gray-800' : '']">
    {{ day }}
  </div>
</template>
<script setup lang="ts">
type Size = 'small' | 'medium' | 'large';
export interface BoxComponentType {
  day: number;
  size?: Size;
  border?: boolean;
}

const props = withDefaults(defineProps<BoxComponentType>(), {
 day: 1,
 size: 'medium',
 border: false
});

const sizeClasses = {
  small: 'w-full min-w-11 h-11 text-sm',
  medium: 'w-full min-w-14 h-14 text-base',
  large: 'w-full min-w-18 h-18 text-lg',
}[props.size]

</script>
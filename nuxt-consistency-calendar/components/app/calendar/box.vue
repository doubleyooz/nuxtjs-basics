<template>
  <div class="flex justify-start items-start px-1 select-none"
   :class="[sizeClasses, stateClasses, editable && 'cursor-pointer', border ? 'border border-gray-800' : '']"
   @click="handleClick">
    {{ showNonPositive ? day : (day > 0 ? day : '')}}
  </div>
</template>
<script setup lang="ts">

export type BoxSizeType = 'small' | 'medium' | 'large';
export type BoxStateType = 'very easy' |'easy' | 'medium' | 'hard' | 'very hard' | 'defeated' | 'none';

export interface BoxComponentType {
  day: number;
  size?: BoxSizeType;
  state?: BoxStateType;
  border?: boolean;
  editable?: boolean;
  showNonPositive?: boolean;
  onStateChange?: (newState: BoxStateType) => void
}

const props = withDefaults(defineProps<BoxComponentType>(), {
 day: 1,
 size: 'medium',
 state: 'none',
 border: false,
 editable: false,
 showNonPositive: false,

});

const emit = defineEmits<{
  (e: 'update:state', value: BoxStateType): void
  (e: 'change', value: BoxStateType): void
}>()

const stateOrder: BoxStateType[] = [
  'very easy',
  'easy',
  'medium',
  'hard',
  'very hard',
  'defeated',
  'none',
]

const stateOrderLength = computed(() => Math.max(0, stateOrder.length))

const currentIndex = computed(() => {
  const idx = stateOrder.indexOf(props.state)
  return Math.max(0, Math.min(idx, stateOrderLength.value - 1))
})

const nextState: ComputedRef<BoxStateType> = computed(() => {
  const nextIdx = (currentIndex.value + 1) % stateOrderLength.value
  
  return stateOrder[nextIdx] as BoxStateType
})

function handleClick() {
  if (!props.editable) return

  const newState = nextState.value

  // Emit both ways so parent can use either v-model or @change
  emit('update:state', newState)
  emit('change', newState)

  // Optional: call callback prop if provided
  if (props.onStateChange) {
    props.onStateChange(newState)
  }
}



const sizeClasses = {
  small: 'w-full h-full min-w-14 min-h-14 text-sm',
  medium: 'w-full h-full min-w-16 min-h-16 text-base',
  large: 'w-full h-full min-w-[80px] min-h-[80px] text-lg',
}[props.size]

const stateClasses = computed(() => {
  return {
    'very easy': 'bg-cyan-200',
    'easy': 'bg-green-400',
    'medium': 'bg-yellow-300',
    'hard': 'bg-orange-400',
    'very hard': 'bg-red-500',
    'defeated': 'bg-gray-800 text-white',
    'none': 'bg-white',
  }[props.state]
})


</script>
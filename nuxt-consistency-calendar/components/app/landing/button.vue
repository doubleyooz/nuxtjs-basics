<template>
    <button
        :class="buttonClasses"
        :disabled="disabled || loading">
        <NuxtLoadingIndicator v-if="loading" />
        <template v-else>
            <Icon v-if="prependIcon" :name="prependIcon" />
            <Icon v-if="icon" :name="icon" />
            <span v-else class="font-semibold mb-0.5"> {{ text }}</span>
            <Icon v-if="appendIcon" :name="appendIcon" />

        </template>
    </button>

</template>

<script setup lang="ts">
import type { Variant, Size } from '@/types/styles';
export interface LandingButtonComponentType {

    text?: string;
    prependIcon?: string;
    appendIcon?: string;
    icon?: string;
    loading?: boolean;
    variant?: Variant
    size?: Size;
    disabled?: boolean;
    fullWidth?: boolean;
}

const props = withDefaults(defineProps<LandingButtonComponentType>(), {
    text: 'Continue with ...',
    prependIcon: undefined,
    appendIcon: undefined,
    icon: undefined,
    loading: false,
    variant: 'primary',
    size: 'md',
    disabled: false,
    fullWidth: false,
});
const baseClasses = 'relative inline-flex items-center justify-center gap-2 font-semibold transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-offset-slate-900 disabled:opacity-50 disabled:cursor-not-allowed overflow-hidden'

const variantClasses = computed(() => {
  const variants: Record<Variant, string> = {
    primary: 'bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-500 hover:to-pink-500 text-white shadow-lg hover:shadow-purple-500/50 focus:ring-purple-500 active:scale-95',
    
    secondary: 'bg-white/5 hover:bg-white/10 text-white border border-white/10 focus:ring-purple-500 active:scale-95',
    
    ghost: 'bg-transparent hover:bg-white/10 text-purple-200 hover:text-white focus:ring-purple-500',
    
    danger: 'bg-gradient-to-r from-red-600 to-rose-600 hover:from-red-500 hover:to-rose-500 text-white shadow-lg hover:shadow-red-500/50 focus:ring-red-500 active:scale-95',
    
    success: 'bg-gradient-to-r from-green-600 to-emerald-600 hover:from-green-500 hover:to-emerald-500 text-white shadow-lg hover:shadow-green-500/50 focus:ring-green-500 active:scale-95',
    
    neo: 'group bg-white hover:bg-gray-50 text-gray-900 shadow-2xl hover:shadow-purple-500/50 focus:ring-purple-500 active:scale-95'
  }
  
  return variants[props.variant]
})

const sizeClasses = computed(() => {
  const sizes: Record<Size, string> = {
      sm: 'px-4 py-2 text-sm rounded-lg',
      md: 'px-6 py-3 text-base rounded-xl',
      lg: 'px-8 py-4 text-lg rounded-2xl',
      xl: 'px-10 py-5 text-xl rounded-2xl',
      xs: 'px-2 py-1 text-xs rounded-md'
  }
  
  return sizes[props.size]
})

const widthClasses = computed(() => {
  return props.fullWidth ? 'w-full' : ''
})

const buttonClasses = computed(() => {
  return [
    baseClasses,
    variantClasses.value,
    sizeClasses.value,
    widthClasses.value
  ].join(' ')
})
</script>
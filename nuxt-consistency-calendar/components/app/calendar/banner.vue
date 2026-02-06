<template>
     <div class="relative w-full h-28 sm:h-32 md:h-40 overflow-hidden rounded-lg shadow-md">
            <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"
                alt="Calendar cover - mountain landscape" class="w-full h-full object-cover" />

            <!-- Optional overlay text -->
            <div v-if="props.overlayText" class="absolute inset-0 flex items-center justify-center bg-black/30">
                <h2 class="text-white text-xl sm:text-2xl font-bold tracking-wide">
                    {{ props.overlayText }}
                </h2>
            </div>
        </div>
</template>
<script lang="ts" setup>    
export interface CalendarBannerComponentType {
    overlayText?: string;
}

const props = withDefaults(defineProps<CalendarBannerComponentType>(), {
    overlayText: undefined,
});
</script>

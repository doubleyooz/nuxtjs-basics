<template>
    <div
        class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 relative overflow-hidden">
        <div class="absolute inset-0 opacity-20">
            <div class="absolute top-20 left-20 w-72 h-72 bg-purple-500 rounded-full filter blur-3xl animate-pulse">
            </div>
            <div class="absolute bottom-20 right-20 w-96 h-96 bg-blue-500 rounded-full filter blur-3xl animate-pulse delay-1000"></div>
        </div>

        <div class="relative z-10 text-center px-6">
            <div class="mb-8 flex items-center justify-center">
                <div
                    class="flex items-center justify-center w-24 h-24 bg-gradient-to-br from-purple-500 to-pink-500 rounded-3xl shadow-2xl mb-6 mx-auto transform hover:scale-110 transition-transform">
                    <Icon name="material-symbols:target" class="w-16 h-16 mx-auto bg-white" />
                </div>
            </div>

            <h1 class="text-7xl font-black text-white mb-4 tracking-tight">
                Consistency
            </h1>
            <p class="text-2xl text-purple-200 mb-12 font-light tracking-wide">
                Track your journey. Build your streak.
            </p>

            <app-landing-button
                text="Continue with Google"
                prepend-icon="logos:google-icon"
                variant="neo"
                @click="$router.push('/calendar')">
            </app-landing-button>

            <div class="mt-16 flex items-center justify-center gap-12 text-purple-300">
                <div class="text-center">
                    <Icon name="token:flame" class="w-8 h-8 mx-auto mb-2 bg-orange-700" />
                    <p class="text-sm font-semibold">Track Streaks</p>
                </div>
                <div class="text-center">
                    <Icon name="mingcute:trophy-line" class="w-8 h-8 mx-auto mb-2 bg-yellow-400" />
                    <p class="text-sm font-semibold">Earn Badges</p>
                </div>
                <div class="text-center">
                    <Icon name="ic:round-calendar-month" class="w-8 h-8 mx-auto mb-2 bg-blue-400" />
                    <p class="text-sm font-semibold">Multiple Calendars</p>
                </div>
            </div>
        </div>
    </div>
</template>
<script lang="ts" setup>
</script>

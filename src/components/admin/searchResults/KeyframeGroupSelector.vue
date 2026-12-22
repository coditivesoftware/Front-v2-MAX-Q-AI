<script setup>
const acts = defineModel('acts')
const selectAct = defineModel('selectAct')
const selectedAct = defineModel('selectedAct')
</script>


<template>
    <button
        v-for="act in acts"
        :key="act.id"
        @click="selectAct(act.id)"
        :class="[
        'w-full text-left p-2 border rounded',
        selectedAct === act.id
            ? 'border-[#F8F8F8] bg-[#404040]'
            : 'border-white/10 hover:border-[#F8F8F8]/40 hover:bg-[#404040]/5'
        ]"
        >
        <h1 class="text-xs font-medium">{{ act.label }}</h1>
        <p class="text-[10px] ">
        {{ act.kfCount }} keyframes
        </p>
</button>
</template>


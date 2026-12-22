<script setup>
import AIChatNameHandler from './AIChatNameHandler.vue'
import { ref, computed } from 'vue'

const film = ref({
  mainIdea: 'A powerful gangster family taking over a casino.',
  world: 'Gangster Family',
  duration: 6240
})



</script>

<template>
      <div class="flex flex-nowrap gap-3 mt-4">
        <div class="shrink-0">
            <img class="w-5 h-5 rounded-full" src="/src/assets/logos/max-q-logo.png">
        </div>
        <div class="pb-6 pl-3 pr-3 pt-2  bg-(--color-on-primary)">
              <AIChatNameHandler />

              <slot></slot>
            
            </div>

        </div>

</template>
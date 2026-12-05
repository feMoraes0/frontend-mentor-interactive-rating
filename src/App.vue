<script setup lang="ts">
  import { ref } from 'vue';
  import RateForm from '@/components/RateForm.vue';
  import ThanksCard from '@/components/ThanksCard.vue';

  const MAX_RATE = 5;
  const ratePicked = ref<number | null>(null);

  const onRateSubmitted = (selectedRate: number) => {
    ratePicked.value = selectedRate;
  };
</script>

<template>
  <main>
    <RateForm
      v-if="!ratePicked"
      :rate-limit="MAX_RATE"
      @submit="onRateSubmitted"
    />
    <ThanksCard v-else :selected-rate="ratePicked" :rate-limit="MAX_RATE" />
  </main>
</template>

<style lang="scss" scoped>
  main {
    display: flex;
    width: 100vw;
    height: 100vh;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background-color: $grey-950;
    padding: 0 $space-300;
  }
</style>

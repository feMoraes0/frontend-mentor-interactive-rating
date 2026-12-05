<script setup lang="ts">
  import { ref } from 'vue';
  import RateSelector from '@/components/RateSelector.vue';

  withDefaults(defineProps<{ rateLimit?: number }>(), { rateLimit: 5 });

  const emits = defineEmits<{
    submit: [selected: number];
  }>();
  const rateSelected = ref<number | null>(null);
  const setRateSelected = (selected: number) => {
    rateSelected.value = selected;
  };
  const submitRateForm = (event: { preventDefault: () => void }) => {
    event?.preventDefault();
    if (!rateSelected.value) return;
    emits('submit', rateSelected.value);
  };
</script>

<template>
  <article class="card-wrapper">
    <div class="icon">
      <img src="@/assets/star.svg" alt="star" />
    </div>
    <h1 class="title-1 text-preset-2">How did we do?</h1>
    <p class="content text-preset-5">
      Please let us know how we did with your support request. All feedback is
      appreciated to help us improve our offering!
    </p>
    <form @submit="submitRateForm">
      <div class="rate-box">
        <RateSelector
          v-for="index in rateLimit"
          :key="index"
          :isPressed="index === rateSelected"
          type="button"
          @click="() => setRateSelected(index)"
        >
          {{ index }}
        </RateSelector>
      </div>
      <button class="app-button text-preset-5-bold" type="submit">
        Submit
      </button>
    </form>
  </article>
</template>

<style lang="scss" scoped>
  @use '@/scss/_styles.scss';
  @use '@/scss/elements.scss';

  article {
    .icon {
      background-color: $grey-900;
      border-radius: 100%;
      width: 40px;
      height: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: $space-300;
    }

    .title-1 {
      color: $white;
      margin-bottom: $space-200;
    }

    .content {
      color: $grey-500;
      margin-bottom: $space-200;
    }

    .rate-box {
      margin-bottom: $space-300;
      display: flex;
      gap: $space-200;
    }
  }
</style>

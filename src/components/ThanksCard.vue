<script setup lang="ts">
  withDefaults(defineProps<{ selectedRate: number; rateLimit?: number }>(), {
    rateLimit: 5,
  });
</script>

<template>
  <article class="card-wrapper">
    <img src="@/assets/phone-card-credit.svg" alt="Thanks image" />
    <div class="selected-pill">
      <span class="text-preset-5"
        >You selected {{ selectedRate }} out of {{ rateLimit }}</span
      >
    </div>
    <h1 class="title-1 text-preset-2">Thank you!</h1>
    <p class="content text-preset-5">
      We appreciate you taking the time to give a rating. If you ever need more
      support, don't hesitate to get in touch!
    </p>
  </article>
</template>

<style lang="scss" scoped>
  @use '@/scss/_styles.scss';
  @use '@/scss/elements.scss';

  article {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;

    img {
      width: 144px;
      height: 96px;
      margin-bottom: $space-300;
    }

    .selected-pill {
      padding: 6px 12px;
      border-radius: 22.5px;
      color: $orange-500;
      background-color: $grey-900;
      width: fit-content;
      margin-bottom: $space-300;

      .text-preset-5 {
        line-height: 20px;
      }
    }

    .title-1 {
      color: $white;
      margin-bottom: $space-200;
    }

    .content {
      color: $grey-500;
      margin-bottom: $space-200;
    }
  }
</style>

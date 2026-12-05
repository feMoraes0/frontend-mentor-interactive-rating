<script lang="ts" setup>
  type RateSelectorProps = {
    isPressed?: boolean;
    type?: 'button' | 'submit' | 'reset';
  };

  withDefaults(defineProps<RateSelectorProps>(), {
    isPressed: false,
    type: 'button',
  });
</script>

<template>
  <button
    :class="{ 'is-pressed': isPressed }"
    :aria-pressed="isPressed"
    :type="type"
    class="text-preset-3"
  >
    <slot />
  </button>
</template>

<style lang="scss" scoped>
  button {
    border-radius: 100%;
    width: 42px;
    height: 42px;
    border: none;
    background-color: $grey-900;
    cursor: pointer;
    color: $grey-500;

    &:hover {
      background-color: $white;
      color: $grey-900;
    }

    &:active,
    &:focus-visible,
    &.is-pressed {
      background-color: $orange-500 !important;
      color: $grey-900;
    }
  }
</style>

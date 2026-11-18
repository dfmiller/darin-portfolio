<script setup lang="ts">
import { Analytics } from '@vercel/analytics/vue'
import DefaultLayout from './layouts/DefaultLayout.vue'
const hideAnalytics = localStorage.getItem("va-disable") !== null;
</script>

<template>
  <Analytics v-if="hideAnalytics"  />
  <DefaultLayout />
</template>
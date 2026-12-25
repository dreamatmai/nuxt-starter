<script setup>
import terms from '@/content/voi-terms-of-service.md?raw'

useHead({
  title: "Voi Terms of Use | Apollo Apps Inc",
  meta: [
    { name: "description", content: "The terms for using Voi, the podcast app for iPhone, Mac and Apple TV, and its subscription." },
  ],
});

definePageMeta({
  layout: "voi",
});
</script>

<template>
  <LegalDoc :markdown="terms"></LegalDoc>
</template>

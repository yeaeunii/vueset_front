<template>
  <DefaultLayout />

  <Commodal
    :open="showAuthExpired"
    title="알림"
    :message="authExpiredMessage"
    :show-cancel="false"
    confirm-text="확인"
    @close="handleAuthExpiredClose"
    @confirm="handleAuthExpiredClose"
  />

  <Commodal
    :open="showInvalidAccess"
    title="알림"
    :message="invalidAccessMessage"
    :show-cancel="false"
    confirm-text="확인"
    @close="handleInvalidAccessClose"
    @confirm="handleInvalidAccessClose"
  />

</template>

<script setup lang="ts">

import DefaultLayout from '@/layouts/DefaultLayout.vue'
import Commodal from '@/components/modal/Commodal.vue'

</script>

<template>
  <div :style='{margin: extensionMode ? "0" : "0 0 160px 0"}' class='flex justify-center items-center fill-parent'>
    <RecoveryWallet />
  </div>
</template>

<script setup lang='ts'>
import { oneshotsetting } from 'src/localstores'
import { computed } from 'vue'

import RecoveryWallet from 'src/components/RecoveryWallet.vue'

const setting = oneshotsetting.useSettingStore()
const extensionMode = computed(() => setting.extensionMode)
</script>

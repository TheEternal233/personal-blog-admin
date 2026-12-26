<script setup lang="ts">
import { useAppStore } from '~/stores/app'
import { useI18nLocale } from '~/composables/i18n-locale'
import { storeToRefs } from 'pinia'
import TokenProvider from '~/components/token-provider/index.vue'

const appStore = useAppStore()
const { theme } = storeToRefs(appStore)
const { antd } = useI18nLocale()
</script>

<template>
  <a-config-provider :theme="theme" :locale="antd">
    <a-app class="h-full font-chinese antialiased">
      <TokenProvider>
        <RouterView />
      </TokenProvider>
    </a-app>
  </a-config-provider>
</template>

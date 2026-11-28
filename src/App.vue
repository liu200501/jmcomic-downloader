<script setup lang="ts">
// This starter template is using Vue 3 <script setup> SFCs
// Check out https://vuejs.org/api/sfc-script-setup.html#script-setup
import { computed, watchEffect } from 'vue'
import AppContent from './AppContent.vue'
import {
  darkTheme,
  GlobalThemeOverrides,
  NConfigProvider,
  NGlobalStyle,
  NMessageProvider,
  NModalProvider,
  NNotificationProvider,
  useOsTheme,
} from 'naive-ui'
import { useStore } from './store.ts'

const store = useStore()

const osTheme = useOsTheme()

// 根据配置决定实际使用的主题：跟随系统 / 浅色 / 深色
const isDark = computed(() => {
  switch (store.config?.theme) {
    case 'Dark':
      return true
    case 'Light':
      return false
    case 'System':
    default:
      return osTheme.value === 'dark'
  }
})

const theme = computed(() => (isDark.value ? darkTheme : null))

// 同步一个 dark class 到根节点，方便 UnoCSS 的 dark: 变体生效
watchEffect(() => {
  document.documentElement.classList.toggle('dark', isDark.value)
})

const themeOverrides: GlobalThemeOverrides = {
  common: {
    primaryColor: '#FF7A00',
    primaryColorHover: '#FFB152',
    primaryColorPressed: '#D96200',
    primaryColorSuppl: '#FFB152',
    borderRadius: '4px',
    borderRadiusSmall: '3px',
    heightMedium: '32px',
  },
  Button: {
    paddingSmall: '0 8px',
    paddingMedium: '0 12px',
  },
  Radio: {
    buttonColorActive: '#FF7A00',
    buttonTextColorActive: '#FFF',
  },
  Dropdown: {
    borderRadius: '5px',
    padding: '6px 2px',
    optionColorHover: '#FF7A00',
    optionTextColorHover: '#FFF',
    optionHeightMedium: '28px',
  },
}
</script>

<template>
  <n-config-provider :theme="theme" :theme-overrides="themeOverrides">
    <n-global-style />
    <n-modal-provider>
      <n-notification-provider placement="bottom-right" :max="3">
        <n-message-provider>
          <app-content />
        </n-message-provider>
      </n-notification-provider>
    </n-modal-provider>
  </n-config-provider>
</template>

<script setup lang="ts">
import { useStore } from '../../../store.ts'
import { NRadioButton, NRadioGroup } from 'naive-ui'

const store = useStore()
</script>

<template>
  <div v-if="store.config !== undefined" class="flex flex-col">
    <span class="font-bold mt-2">外观主题</span>
    <n-radio-group v-model:value="store.config.theme" size="small">
      <n-radio-button value="System">跟随系统</n-radio-button>
      <n-radio-button value="Light">浅色</n-radio-button>
      <n-radio-button value="Dark">深色</n-radio-button>
    </n-radio-group>
  </div>
</template>

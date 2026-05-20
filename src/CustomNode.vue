<template>
  <div v-if="node.id === '2'" class="custom-root-node my-node-animation-01">
    <div class="custom-root-label">
      {{ node.text }}
    </div>
  </div>

  <div v-else class="custom-normal-node">
    <component :is="iconComponent" :size="30" color="currentColor" />
    <div class="my-node-text">
      {{ node.text }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { HelpCircle, Monitor, Sandwich, Trophy, Truck, Utensils } from 'lucide-vue-next';
import type { RGNodeSlotProps } from '@relation-graph/vue';
import './node-animations.scss';

const props = defineProps<RGNodeSlotProps>();

const iconComponent = computed(() => {
  const iconName = props.node.data?.myicon;
  switch (iconName) {
    case 'desktop':
      return Monitor;
    case 'burger':
      return Sandwich;
    case 'delivery_truck':
      return Truck;
    case 'fries':
      return Utensils;
    case 'football':
      return Trophy;
    default:
      return HelpCircle;
  }
});
</script>


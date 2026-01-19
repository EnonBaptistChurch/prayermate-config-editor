<script setup>
import { computed } from "vue";
import { useSortable } from "@dnd-kit/sortable";
import { CSS } from "@dnd-kit/utilities";

const props = defineProps({
  id: { type: String, required: true }
});

const { attributes, listeners, setNodeRef, transform, transition } = useSortable({ id });

const style = computed(() => ({
  transform: CSS.Transform.toString(transform.value),
  transition: transition.value
}));
</script>

<template>
  <li
    ref="setNodeRef"
    :style="style"
    v-bind="attributes"
    v-on="listeners"
    class="flex items-center justify-between p-3 bg-white cursor-grab active:cursor-grabbing"
  >
    <slot />
  </li>
</template>

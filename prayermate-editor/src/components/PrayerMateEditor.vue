<script setup>
import { ref, computed } from "vue";

const config = ref(null);
const error = ref("");

function subjectId(subject) {
  return `${subject.createdDate}-${subject.name}`;
}

function handleFile(file) {
  if (!file) return;
  if (!file.name.toLowerCase().endsWith(".json")) {
    error.value = "Please upload a PrayerMate JSON file";
    return;
  }
  const reader = new FileReader();
  reader.onload = () => {
    try {
      const parsed = JSON.parse(reader.result);
      if (!Array.isArray(parsed.Categories)) throw new Error("Invalid PrayerMate config");
      config.value = parsed;
      error.value = "";
    } catch (e) {
      error.value = e.message || "Invalid JSON file";
      config.value = null;
    }
  };
  reader.readAsText(file);
}

function onDrop(e) {
  e.preventDefault();
  handleFile(e.dataTransfer.files[0]);
}

function onFileChange(e) {
  handleFile(e.target.files[0]);
}

const churchCategory = computed(() => config.value?.Categories.find(c => c.name === "My Church") || null);

const orderedSubjects = computed(() =>
  churchCategory.value
    ? [...churchCategory.value.subjects].sort((a, b) => getScheduledDay(a) - getScheduledDay(b))
    : []
);

function renumberOrdering(list) {
  list.forEach((s,i) => s.ordering = i);
}

function removeSubject(subject) {
  const list = churchCategory.value.subjects;
  const index = list.findIndex(s => s === subject);
  if (index === -1) return;
  list.splice(index,1);
  renumberOrdering(list);
}

function getScheduledDay(subject){
    if(!subject) return;
    return subject.ordering;

    // return new Date(subject.schedulingTimestamp).getDay();
}

function downloadConfig() {
  const blob = new Blob([JSON.stringify(config.value,null,2)], {type:"application/json"});
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "prayermate-config-updated.json";
  a.click();
  URL.revokeObjectURL(url);
}
</script>

<template>
  <div class="space-y-6">
    <div class="border-2 border-dashed rounded-lg p-6 text-center hover:bg-gray-50" @drop="onDrop" @dragover.prevent>
      <p class="font-medium">Drag & drop PrayerMate config</p>
      <p class="text-sm text-gray-500">or select a file</p>
      <input type="file" accept=".json" @change="onFileChange" class="mt-2" />
    </div>

    <p v-if="error" class="text-red-600 text-sm">{{ error }}</p>

    <div v-if="churchCategory" class="space-y-4">
      <h2 class="text-xl font-semibold">My Church ({{ orderedSubjects.length }})</h2>

      <ul class="grid grid-cols-2 divide-y border rounded-lg bg-white">
        <li v-for="subject in orderedSubjects" :key="subjectId(subject)" class="p-2 flex justify-between items-start">
          <div>
            <p class="font-medium">{{ subject.ordering + 1 }}. {{ subject.name }}</p>
            <p class="text-xs text-gray-500">Ordering: {{ subject.ordering }} • Cards: {{ subject.cards.length }}</p>

            <ul class="pl-4 mt-1 space-y-1">
              <li v-for="card in subject.cards" :key="card.createdDate + card.text" class="text-sm text-gray-600">
                {{ card.text }}
              </li>
            </ul>
          </div>

          <button @click.stop="removeSubject(subject)" class="text-red-600 text-sm hover:underline">Remove</button>
        </li>
      </ul>

      <button @click="downloadConfig" class="mt-4 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
        Download updated config
      </button>
    </div>
  </div>
</template>

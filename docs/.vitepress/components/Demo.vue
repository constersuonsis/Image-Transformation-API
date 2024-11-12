<script setup>
import { computed, reactive } from "vue";

const state = reactive({
  base: "/v1/transform",
  url: "https://images.unsplash.com/photo-1469474968028-56623f02e42e",
  width: 800,
  height: 500,
  format: "webp",
  fit: "cover",
  grayscale: false
});

const requestUrl = computed(() => {
  const params = new URLSearchParams({
    url: state.url,
    width: String(state.width),
    height: String(state.height),
    format: state.format,
    fit: state.fit,
    grayscale: String(state.grayscale)
  });

  return `${state.base}?${params.toString()}`;
});
</script>

<template>
  <section class="demo-card">
    <h2>Transformation Playground</h2>
    <p class="muted">Select parameters and copy the generated request URL.</p>

    <div class="controls">
      <label>
        Image URL
        <input v-model="state.url" type="url" placeholder="https://example.com/image.jpg" />
      </label>

      <div class="row">
        <label>
          Width
          <input v-model.number="state.width" type="number" min="1" />
        </label>

        <label>
          Height
          <input v-model.number="state.height" type="number" min="1" />
        </label>
      </div>

      <div class="row">
        <label>
          Format
          <select v-model="state.format">
            <option value="jpeg">jpeg</option>
            <option value="png">png</option>
            <option value="webp">webp</option>
            <option value="avif">avif</option>
          </select>
        </label>

        <label>
          Fit
          <select v-model="state.fit">
            <option value="cover">cover</option>
            <option value="contain">contain</option>
            <option value="fill">fill</option>
          </select>
        </label>
      </div>

      <label class="checkbox">
        <input v-model="state.grayscale" type="checkbox" />
        <span>Grayscale</span>
      </label>
    </div>

    <h3>Request URL</h3>
    <pre><code>{{ requestUrl }}</code></pre>
  </section>
</template>

<style scoped>
.demo-card {
  border: 1px solid var(--vp-c-divider);
  border-radius: 14px;
  padding: 20px;
  background: linear-gradient(180deg, rgba(32, 128, 176, 0.08), rgba(32, 128, 176, 0.02));
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.08);
  margin: 20px 0;
}

h2 {
  margin: 0 0 6px;
  font-size: 1.2rem;
}

h3 {
  margin: 16px 0 8px;
  font-size: 1rem;
}

.muted {
  margin: 0 0 16px;
  color: var(--vp-c-text-2);
}

.controls {
  display: grid;
  gap: 12px;
}

.row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

label {
  display: grid;
  gap: 6px;
  font-size: 0.9rem;
  color: var(--vp-c-text-2);
}

input,
select {
  width: 100%;
  border: 1px solid var(--vp-c-divider);
  border-radius: 8px;
  padding: 8px 10px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 0.92rem;
}

.checkbox {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.checkbox input {
  width: auto;
}

pre {
  margin: 0;
  padding: 12px;
  border-radius: 10px;
  background: var(--vp-code-block-bg);
  white-space: pre-wrap;
  word-break: break-all;
}

@media (max-width: 680px) {
  .row {
    grid-template-columns: 1fr;
  }
}
</style>

<script setup lang="ts">
import { Clipboard, Dialogs, System, Window } from "@wailsio/runtime";

const result = ref("Click a button to try it.");
const text = ref("Hello from Wails");

async function run(action: () => Promise<unknown>) {
    try {
        const value = await action();
        result.value =
            typeof value === "string"
                ? value || "(empty)"
                : value
                  ? JSON.stringify(value, null, 2)
                  : "Done.";
    } catch (error) {
        result.value = `Failed: ${error}`;
    }
}

const systemInfo = () => run(() => System.Environment());
const showDialog = () =>
    run(() => Dialogs.Info({ Title: "Test", Message: "Native dialog works." }));
const pickFile = () =>
    run(() => Dialogs.OpenFile({ Title: "Pick a file", CanChooseFiles: true }));
const copy = () =>
    run(async () => {
        await Clipboard.SetText(text.value);
        return "Copied to clipboard.";
    });
const paste = () => run(() => Clipboard.Text());
const minimise = () => run(() => Window.Minimise());
const maximise = () => run(() => Window.ToggleMaximise());
const fullscreen = () => run(() => Window.ToggleFullscreen());
</script>

<template>
    <main class="page">
        <div class="content">
            <NuxtLink to="/">Back to home</NuxtLink>
            <h1>Test page</h1>

            <h2>System and dialogs</h2>
            <div class="row">
                <button @click="systemInfo">Show system info</button>
                <button @click="showDialog">Show dialog</button>
                <button @click="pickFile">Pick a file</button>
            </div>

            <h2>Clipboard</h2>
            <div class="row">
                <input v-model="text" aria-label="Text to copy" />
                <button @click="copy">Copy</button>
                <button @click="paste">Read clipboard</button>
            </div>

            <h2>Window</h2>
            <div class="row">
                <button @click="minimise">Minimise</button>
                <button @click="maximise">Toggle maximise</button>
                <button @click="fullscreen">Toggle fullscreen</button>
            </div>

            <pre aria-live="polite">{{ result }}</pre>
        </div>
    </main>
</template>

<style scoped>
.page {
    --bg: #f7f8fa;
    --text: #1c2230;
    --line: #d8dce4;
    --field: #ffffff;
    --accent: #c4323d;

    min-height: 100vh;
    padding: 32px;
    background: var(--bg);
    color: var(--text);
    font-family:
        system-ui,
        -apple-system,
        "Segoe UI",
        sans-serif;
}

@media (prefers-color-scheme: dark) {
    .page {
        --bg: #171a21;
        --text: #eceef3;
        --line: #323845;
        --field: #1f232c;
        --accent: #e8656e;
    }
}

.content {
    max-width: 640px;
    margin: 0 auto;
}

a {
    color: var(--accent);
}

h1 {
    margin: 16px 0 8px;
    font-size: 28px;
}

h2 {
    margin: 24px 0 8px;
    font-size: 15px;
}

.row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

button,
input {
    font: inherit;
    padding: 8px 14px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: var(--field);
    color: var(--text);
}

button {
    cursor: pointer;
}

button:hover {
    border-color: var(--accent);
}

pre {
    margin-top: 24px;
    padding: 16px;
    min-height: 120px;
    border-radius: 8px;
    border: 1px solid var(--line);
    background: var(--field);
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}
</style>

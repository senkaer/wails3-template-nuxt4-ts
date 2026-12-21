<script setup lang="ts">
import { Application, Browser } from "@wailsio/runtime";

const name = ref("");
const greetings = ref("");

async function shutdown() {
    await Application.Quit();
}

async function greetMe() {
    const res = await GreetService.Greet(name.value);
    greetings.value = res;
}

async function openURL(url: string) {
    await Browser.OpenURL(url);
}
</script>

<template>
    <main class="welcome">
        <div class="content">
            <div class="brand">
                <button
                    class="logo"
                    type="button"
                    @click="openURL('https://v3.wails.io')"
                >
                    <img src="/wails.png" alt="Wails" />
                </button>
                <span aria-hidden="true">+</span>
                <button
                    class="logo"
                    type="button"
                    @click="openURL('https://nuxt.com')"
                >
                    <img src="/nuxt.png" alt="Nuxt" />
                </button>
            </div>

            <h1>Your app is running</h1>
            <p class="subtitle">
                Wails and Nuxt are connected. Type your name to test a call to
                Go.
            </p>

            <form class="greet" @submit.prevent="greetMe">
                <input
                    v-model="name"
                    type="text"
                    placeholder="Your name"
                    aria-label="Your name"
                />
                <button class="primary" type="submit">Say hello</button>
            </form>

            <p class="message" aria-live="polite">{{ greetings }}</p>

            <footer>
                <NuxtLink to="/test">Open test page</NuxtLink>
                <button class="quit" type="button" @click="shutdown">
                    Quit app
                </button>
            </footer>
        </div>

        <aside class="art" aria-hidden="true">
            <pre>
GreetService.Greet("{{ name || "..." }}")
{{ greetings || "// waiting for Go" }}</pre>
        </aside>
    </main>
</template>

<style scoped>
:global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.welcome {
    --bg: #f7f8fa;
    --text: #1c2230;
    --muted: #5d6678;
    --line: #d8dce4;
    --field: #ffffff;
    --accent: #c4323d;

    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    background: var(--bg);
    color: var(--text);
    font-family:
        system-ui,
        -apple-system,
        "Segoe UI",
        sans-serif;
}

@media (prefers-color-scheme: dark) {
    .welcome {
        --bg: #171a21;
        --text: #eceef3;
        --muted: #9ba3b4;
        --line: #323845;
        --field: #1f232c;
        --accent: #d9434e;
    }
}

.content {
    width: 100%;
    max-width: 484px;
    padding: 32px;
    place-self: center;
}

.art {
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: flex-end;
    padding: 48px;
    color: #fff;
    background: linear-gradient(150deg, #1d2b53, #6d2b5c 55%, #d9434e);
}

/* lingkaran konsentris sebagai hiasan */
.art::before {
    content: "";
    position: absolute;
    width: 120vmin;
    aspect-ratio: 1;
    top: -40vmin;
    right: -40vmin;
    border-radius: 50%;
    background: repeating-radial-gradient(
        circle,
        transparent 0 47px,
        rgba(255, 255, 255, 0.14) 47px 48px
    );
}

.art pre {
    position: relative;
    font:
        15px/1.8 ui-monospace,
        Consolas,
        monospace;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.brand {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 32px;
    color: var(--muted);
}

.logo {
    display: flex;
    background: none;
    border: none;
    cursor: pointer;
}

.logo img {
    height: 48px;
    width: auto;
    max-width: 150px;
    object-fit: contain;
}

h1 {
    font-size: 28px;
    letter-spacing: -0.01em;
    margin-bottom: 8px;
}

.subtitle {
    color: var(--muted);
    line-height: 1.6;
    margin-bottom: 24px;
}

.greet {
    display: flex;
    gap: 8px;
}

input,
.primary {
    font: inherit;
    padding: 10px 14px;
    border-radius: 8px;
}

input {
    flex: 1;
    min-width: 0;
    border: 1px solid var(--line);
    background: var(--field);
    color: var(--text);
}

.primary {
    border: 1px solid var(--accent);
    background: var(--accent);
    color: #fff;
    font-weight: 600;
    cursor: pointer;
}

.primary:hover {
    filter: brightness(1.08);
}

input:focus-visible,
button:focus-visible,
a:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
}

.message {
    min-height: 24px;
    margin: 12px 0 24px;
}

footer {
    display: flex;
    justify-content: space-between;
    padding-top: 16px;
    border-top: 1px solid var(--line);
    font-size: 14px;
}

footer a,
.quit {
    font: inherit;
    background: none;
    border: none;
    color: var(--muted);
    text-decoration: none;
    cursor: pointer;
}

footer a:hover {
    color: var(--text);
    text-decoration: underline;
}

.quit:hover {
    color: var(--accent);
}

@media (max-width: 720px) {
    .welcome {
        grid-template-columns: 1fr;
    }

    .art {
        min-height: 180px;
        padding: 24px;
    }
}
</style>

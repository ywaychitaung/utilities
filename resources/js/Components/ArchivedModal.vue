<script setup>
import { onMounted, ref } from 'vue'

const dialog = ref(null)

onMounted(() => dialog.value.showModal())
</script>

<template>
    <dialog
        ref="dialog"
        aria-labelledby="archived-title"
        class="w-[calc(100%-2rem)] max-w-md rounded-2xl border border-white/10 bg-neutral-900 p-8 text-center text-white shadow-2xl backdrop:bg-black/70 backdrop:backdrop-blur-sm"
    >
        <h2 id="archived-title" class="text-2xl font-bold">
            This Project Has Been Archived
        </h2>

        <p class="mt-4 text-neutral-300">
            Please visit
            <a
                href="https://utils.team7labs.dev"
                class="font-medium text-white underline underline-offset-4"
                >utils.team7labs.dev</a
            >
            for better utility tools and the latest updates. Thank you!
        </p>

        <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:justify-center">
            <a
                href="https://utils.team7labs.dev"
                class="rounded-lg bg-white px-5 py-2.5 font-medium text-black hover:bg-neutral-200"
            >
                Visit New Site
            </a>
            <button
                type="button"
                class="rounded-lg border border-white/20 px-5 py-2.5 font-medium hover:bg-white/10"
                @click="dialog.close()"
            >
                Close
            </button>
        </div>
    </dialog>
</template>

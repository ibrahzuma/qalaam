<template>
    <app-modal :modal-id="modalId"
               modal-size="large"
               :title="'View Wallpaper'"
               :preloader="preloader"
               :show-save-button="false"
               @close="closeModal">
        <template v-slot:body>
            <div class="d-flex justify-content-left mb-3">
                <span style="font-family: Georgia , 'Times New Roman', Times, serif">{{ data.name }}</span>
            </div>
            <div style="overflow-x: auto; white-space: nowrap; display: flex; justify-content: center;">
                <img :src="urlGenerator(data.image)" alt="" style="max-height: 600px; width: 40%;">
            </div>
        </template>
    </app-modal>
</template>

<script setup>
import {urlGenerator} from "@/utilities/urlGenerator.js";
import {useSubmitForm} from "@/composable/useSubmitForm.js";
const props = defineProps({
    modalId: String,
    data: String,
})

const emit = defineEmits(['close'])

const {
    preloader,
    closeModal
} = useSubmitForm(props, emit);
</script>

<template>
    <app-modal :modal-id="modalId"
               modal-size="large"
               :title="selectedUrl ? 'Update Wallpaper' : 'Add Wallpaper'"
               :preloader="preloader"
               @submit="submit"
               @close="closeModal">

        <template v-slot:body>
            <app-loader v-if="pageLoader"/>
            <form v-else>
            <div class="mb-3">
                <label class="name">Name<span class="text-danger">*</span></label>
                <input type="text"
                       id="name"
                       v-model="formData.name"
                       class="form-control"
                       placeholder="Enter name">
                <small class="text-danger" v-if="errors.name">{{ errors.name[0] }}</small>
            </div>


            <div class="mb-3">
                <label class="category">Category <span class="text-danger">*</span></label>
                <select id="category"
                        v-model="formData.category_id"
                        class="form-control">
                    <option value="">Select Category</option>
                    <option v-for="category in categoryList" :value="category.id">{{ category.name }}</option>
                </select>
                <small class="text-danger" v-if="errors.category_id">{{ errors.category_id[0] }}</small>
            </div>

                <div class="mb-3">
                    <label for="image">Upload Image</label>
                    <input type="file"
                           id="image"
                           @change="handleFileUpload"
                           class="form-control">
                    <small class="text-danger" v-if="errors.image">{{ errors.image[0] }}</small>
                </div>
            </form>
        </template>
    </app-modal>
</template>

<script setup>
import {useSubmitForm} from "@/composable/useSubmitForm.js";
import {ref, onMounted,watch} from "vue";
import {urlGenerator} from "@/utilities/urlGenerator.js";
import Axios from "@/services/axios/index.js";

const props = defineProps({
    modalId: String,
    selectedUrl: String,
})

const emit = defineEmits(['close'])

// Fetch category list from server
const categoryList = ref([]);

const handleFileUpload = (event) => {
    const selectedFile = event.target.files[0];
    if (!selectedFile) return;

    formData.value.image = selectedFile; // Save the file for submission
};

onMounted(async () => {
    const response = await axios.get(urlGenerator('api/wallpaper-category'));
    categoryList.value = response.data;
});



const {
    preloader,
    pageLoader,
    errors,
    afterSuccess,
    afterError,
    afterFinalResponse,
    closeModal
} = useSubmitForm(props, emit);
const formData = ref({
    name: '',
    category_id: '',
    image: '',
});



const submit = async () => {
    preloader.value = true;

    try {
        const submitData = new FormData();
        submitData.append('name', formData.value.name);
        submitData.append('category_id', formData.value.category_id);
        submitData.append('image', formData.value.image);

        if (props.selectedUrl) {
            submitData.append('id', formData.value.id);
            submitData.append('_method', 'PATCH')
        }

        // Ensure that this request is always triggered, regardless of file size
        await Axios.post(props.selectedUrl || 'wallpaper', submitData, {
            headers: {
                'Content-Type': 'multipart/form-data'
            }
        }).then((response) => {
            afterSuccess(response)
        }).catch(({response}) => {
            afterError(response)
        }).finally(() => afterFinalResponse())

    } catch (error) {
        console.error("Submission Error:", error);
        afterError(error.response);
    } finally {
        afterFinalResponse();
    }
};

const fetchFormData = async () => {
    if (props.selectedUrl) {

        preloader.value = true;
        try {
            const response = await Axios.get(props.selectedUrl);
            formData.value = response.data;
        } catch (error) {
            console.error("Fetch Error:", error);
        } finally {
            preloader.value = false;
        }
    }
};

watch(() => props.selectedUrl, fetchFormData, {immediate: true});

</script>

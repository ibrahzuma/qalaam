<template>
    <main class="content">
        <div class="container-fluid p-0">
            <div class="mb-3">
                <h1 class="h3 d-inline align-middle"><strong>Wallpaper List</strong></h1>
                <a href="" v-if="$canAccess('view_wallpaper')" @click.prevent="isModalActive = true"
                   class="btn bg-primary text-white float-end">
                    Add wallpaper
                </a>
            </div>

            <div class="search-container d-flex justify-content-end align-items-center mb-3">
                <input type="text" class="form-control w-25" v-model="search" @input="getSearchValue()"
                       placeholder="Search...">
            </div>

            <div class="row">
                <div class="col-12">
                    <app-loader v-if="preloader"/>

                    <div v-else class="row">
                        <div class="col-md-6 col-lg-4 col-xl-3 mb-4" v-for="dataObj in dataSetList.data"
                             :key="dataObj.id">
                            <div class="wallpaper-card">
                                <div class="card-image-wrapper">
                                    <img style="cursor: pointer" @click.prevent="viewModal(dataObj)" :src="urlGenerator(dataObj.image)" class="card-img" alt="Wallpaper"/>
                                </div>
                                <div class="card-content">
                                    <h5 class="card-title">
                                        <div>{{ dataObj.name }}</div>
                                    </h5>
                                    <p class="card-subtitle">{{ dataObj.category.name }}</p>
                                    <div class="card-actions flex-wrap">
                                        <button
                                            @click.prevent="viewModal(dataObj)"
                                            v-if="$canAccess('view_wallpaper')"
                                            class="modern-btn edit-btn"
                                        >
                                            <img
                                                :src="urlGenerator('assets/img/icons/file.png')"
                                                alt="View"
                                                width="16"
                                                class="me-2"
                                            />
                                            View
                                        </button>
                                        <button
                                            @click.prevent="editData(dataObj)"
                                            v-if="$canAccess('update_wallpaper')"
                                            class="modern-btn edit-btn"
                                        >
                                            <img
                                                :src="urlGenerator('assets/img/icons/edit.svg')"
                                                alt="Edit"
                                                width="16"
                                                class="me-2"
                                            />
                                            Edit
                                        </button>

                                        <button
                                            @click.prevent="deleteData(dataObj)"
                                            v-if="$canAccess('delete_wallpaper')"
                                            class="modern-btn delete-btn"
                                        >
                                            <img
                                                :src="urlGenerator('assets/img/icons/trash.svg')"
                                                alt="Delete"
                                                width="16"
                                                class="me-2"
                                            />
                                            Delete
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <div class="d-flex justify-content-center mt-4">
                        <bootstrap5-pagination :data="dataSetList" @pagination-change-page="getServerData"/>
                    </div>
                </div>
            </div>
        </div>

        <wallpaper-modal v-if="isModalActive"
                         modal-id="wallpaper-modal"
                         :selected-url="selectedData"
                         @close="closeModal"/>

        <view-wallpaper-modal v-if="activeViewModal"
                              modal-id="view-wallpaper-modal"
                              :data="rowData"
                              @close="activeViewModal = false"/>

        <app-delete-modal v-if="isDeleteModal"
                          :selected-url="deleteUrl"
                          @cancelled="cancelled"/>
    </main>
</template>


<script setup>
import {ref, onMounted} from "vue";
import Axios from "@/services/axios/index.js";
import useEmitter from "@/composable/useEmitter.js";
import { useOpenModal } from "@/composable/useOpenModal.js";
import { useDeleteModal } from "@/composable/useDeleteModal.js";
import { Bootstrap5Pagination } from "laravel-vue-pagination";
import { urlGenerator } from "@/utilities/urlGenerator.js";
import { debounce as _debounce } from "lodash";
import WallpaperModal from "@/components/wallpaper/wallpaperModal.vue";
import ViewWallpaperModal from "@/components/wallpaper/viewWallpaperModal.vue";

const {isModalActive, selectedData, closeModal} = useOpenModal();
const {deleteUrl, isDeleteModal, cancelled} = useDeleteModal();

const dataSetList = ref({});
const preloader = ref(false);
const search = ref("");

const getSearchValue = _debounce(() => {
    if (search.value) {
        getServerData(1, search.value);
    } else {
        getServerData(1);
    }
}, 500);

const getServerData = async (page = 1, search = "") => {
    preloader.value = true;
    try {
        const response = await Axios.get(`wallpaper?page=${page}&search=${search}`);
        dataSetList.value = response.data;
    } catch (error) {
        console.error("Error fetching data:", error);
    } finally {
        preloader.value = false;
    }
};

const editData = (row) => {
    isModalActive.value = true;
    selectedData.value = `wallpaper/${row.id}`;
};

const rowData = ref({});
const activeViewModal = ref(false);
const viewModal = (row) => {
    activeViewModal.value = true;
    rowData.value = row;
};

const deleteData = (row) => {
    isDeleteModal.value = true;
    deleteUrl.value = `wallpaper/${row.id}`;
};

const emitter = useEmitter();
const reloadDataTable = () => {
    emitter.on("reload-table", (value = true) => {
        if (value) {
            getServerData();
        }
    });
};

onMounted(() => {
    getServerData();
    reloadDataTable();
});
</script>
<style scoped>
/* --- make the action row wrap and breathe --- */
.card-actions {
    display: flex;
    flex-wrap: wrap;          /* key line */
    gap: 8px;
}

/* --- button sizing on small viewports --- */
.modern-btn {
    flex: 1 1 auto;           /* allow them to shrink/grow */
    min-width: 48%;           /* two‑per‑row on phones */
}

/* --- tune things for very small screens (<420 px) --- */
@media (max-width: 420px) {
    .modern-btn {
        min-width: 100%;      /* one‑per‑row */
        justify-content: center;
        padding: 10px;
    }

    /* optional: hide the text and keep only the icon */
    .modern-btn span,
    .modern-btn::after {      /* <span> OR inline text */
        display: none;
    }

    .modern-btn img {
        margin: 0;            /* center the icon */
    }
}

/* --- restore the “inline buttons” look on tablets/desktops --- */
@media (min-width: 768px) {
    .modern-btn {
        min-width: auto;
        flex: 0 0 auto;
    }
}

.modern-btn {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 8px 14px;
    font-size: 14px;
    font-weight: 500;
    border: none;
    border-radius: 8px;
    background-color: #f9f9f9;
    color: #333;
    transition: all 0.2s ease;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}

.modern-btn img {
    opacity: 0.7;
}

.modern-btn:hover {
    background-color: #eaeaea;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.08);
    transform: translateY(-1px);
}

/* Specific color styles */
.edit-btn {
    color: #2563eb;
    background-color: #eef4ff;
}

.edit-btn:hover {
    background-color: #dbeafe;
}

.delete-btn {
    color: #dc2626;
    background-color: #fef2f2;
}

.delete-btn:hover {
    background-color: #fee2e2;
}

.wallpaper-card {
    background: #ffffff;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    display: flex;
    flex-direction: column;
    transition: all 0.25s ease-in-out;
    height: 100%;
}


.card-image-wrapper {
    overflow: hidden;
    position: relative;
    height: 180px;
}

.card-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
    display: block;
}

.wallpaper-card:hover .card-img {
    transform: scale(1.1);
}

.card-content {
    padding: 16px;
    flex: 1;
    display: flex;
    flex-direction: column;
}

.card-title {
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 4px;
    color: #111827;
    font-family: 'Poppins', sans-serif;
}

.card-subtitle {
    font-size: 14px;
    color: #6b7280;
    margin-bottom: 12px;
}

.card-actions {
    display: flex;
    gap: 8px;
    margin-top: auto;
}
</style>

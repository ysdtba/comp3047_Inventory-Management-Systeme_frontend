<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/">Home</router-link>
                        <router-link class="breadcrumb-item active" aria-current="page" to="/search">Search
                        </router-link>
                    </ol>
                </div>
            </div>
        </nav>


    </div>



    <div class="card-group">
        <router-link class="card" v-for="item in searchs.slice(0, 3)" :key="item._id" :to="`/book/detail/${item._id}`">
            <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1773&q=80"
                class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </router-link>
    </div>
    <div class="card-group">
        <router-link class="card" v-for="item in searchs.slice(3, 6)" :key="item._id" :to="`/book/detail/${item._id}`">
            <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1773&q=80"
                class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </router-link>
    </div>

    <nav aria-label="">
        <ul class="pagination">
            <li class="page-item">
                <span class="page-link" @click="fetchPage(currPage - 1)">{{ i }}Previous</span>
            </li>
            <a class="page-link" href="#" v-for="i in pages.slice(currPage - 1, currPage + 2)" :key="i"
                @click="fetchPage(i)">{{ i }}</a>
            <li class="page-item">
                <a class="page-link" @click="fetchPage(currPage + 1)">{{ i }}Next</a>
            </li>
        </ul>
    </nav>


    <!-- </div> -->

</template>

<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, computed, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'SearchView',
    components: {
        // HelloWorld
    }, setup() {
        const searchs = ref([]);
        const lastPage = ref(0);
        const perPage = ref(2);
        const currPage = ref(0);
        const route = useRoute();

        const pages = computed(() => {
            var pages = [];

            for (var i = 1; i <= lastPage.value; i++) {
                pages.push(i)
            }

            return pages;
        })
        const fetchPage = async function (page) {

            currPage.value = page

            var response = await fetch("/api/search?perPage=" + perPage.value + "&page=" + page + "&title=" + route.query.search);

            if (response.ok) {
                var data = await response.json();

                searchs.value = data.searchs;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };
        onMounted(function () {
            fetchPage(1);
        });
            // async () => {
            //     if (route.params.id) {
            //         var response = await fetch("/api/searchs/" + route.params.title);

            //         if (response.ok) {
            //             searchs.value = await response.json();
            //         } else {
            //             alert(response.statusText);
            //         }
            //     }
            // });
        return {
            searchs, fetchPage, pages, currPage
        }
    }

}
</script>
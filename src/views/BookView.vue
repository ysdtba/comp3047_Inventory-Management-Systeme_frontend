<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                        <li class="breadcrumb-item active" aria-current="page">Books</li>
                    </ol>
                </div>
                <div class="col-1">
                    <button class="btn btn-primary">Add</button>
                </div>
            </div>
        </nav>


    </div>







    <div class="card-group">
        <div class="card" v-for="item in bookings.slice(0, 3)" :key="item._id">
            <img src="#" class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </div>
    </div>
    <div class="card-group">
        <div class="card" v-for="item in bookings.slice(3, 6)" :key="item._id">
            <img src="#" class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </div>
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

export default {
    name: 'BookView',
    components: {
        // HelloWorld
    }, setup() {
        // const options = ref({});
        // const series = ref([44, 55, 41, 17, 15]);
        const bookings = ref([]);
        const lastPage = ref(0);
        const perPage = ref(2);
        const currPage = ref(0);

        const pages = computed(() => {
            var pages = [];

            for (var i = 1; i <= lastPage.value; i++) {
                pages.push(i)
            }

            return pages;
        })
        const fetchPage = async function (page) {

            currPage.value = page

            var response = await fetch("/api/items?perPage=" + perPage.value + "&page=" + page);

            if (response.ok) {
                var data = await response.json();

                bookings.value = data.items;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };
        onMounted(function () {
            fetchPage(1);
        });
        return {
            bookings, fetchPage, pages, currPage
        }
    }

}
</script>
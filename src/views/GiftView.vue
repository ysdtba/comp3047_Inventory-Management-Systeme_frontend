<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                        <li class="breadcrumb-item active" aria-current="page">Gifts</li>
                    </ol>
                </div>
                <router-link to="/addgift" class="col-1">
                    <button class="btn btn-primary" >Add</button>
                </router-link>
            </div>
        </nav>


    </div>







    <div class="card-group">
        <router-link class="card" v-for="item in gifts.slice(0, 3)" :key="item._id" :to="`/gift/detail/${item._id}`">
            <img src="https://cdn.pixabay.com/photo/2019/12/16/15/47/vector-4699584_1280.png" class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </router-link>
    </div>
    <div class="card-group">
        <router-link class="card" v-for="item in gifts.slice(3, 6)" :key="item._id" :to="`/gift/detail/${item._id}`">
            <img src="https://cdn.pixabay.com/photo/2019/12/16/15/47/vector-4699584_1280.png" class="card-img-top" alt="">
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

export default {
    name: 'GiftView',
    components: {
        // HelloWorld
    }, setup() {
        const gifts = ref([]);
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

            var response = await fetch("/api/gifts?perPage=" + perPage.value + "&page=" + page);

            if (response.ok) {
                var data = await response.json();

                gifts.value = data.gifts;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };
        onMounted(function () {
            fetchPage(1);
        });
        return {
            gifts, fetchPage, pages, currPage
        }
    }

}
</script>
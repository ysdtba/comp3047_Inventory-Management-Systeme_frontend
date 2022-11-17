<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                        <li class="breadcrumb-item active" aria-current="page">Games</li>
                    </ol>
                </div>
                <router-link to="/addgame" class="col-1">
                    <button class="btn btn-primary" >Add</button>
                </router-link>
            </div>
        </nav>


    </div>







    <div class="card-group">
        <router-link class="card" v-for="item in games.slice(0, 3)" :key="item._id" :to="`/game/detail/${item._id}`">
            <img src="https://img.freepik.com/free-vector/joystick-game-sport-technology_138676-2045.jpg?w=2000" class="card-img-top" alt="">
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
            </div>
        </router-link>
    </div>
    <div class="card-group">
        <router-link class="card" v-for="item in games.slice(3, 6)" :key="item._id" :to="`/game/detail/${item._id}`">
            <img src="https://img.freepik.com/free-vector/joystick-game-sport-technology_138676-2045.jpg?w=2000" class="card-img-top" alt="">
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
    name: 'GameView',
    components: {
        // HelloWorld
    }, setup() {
        const games = ref([]);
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

            var response = await fetch("/api/games?perPage=" + perPage.value + "&page=" + page);

            if (response.ok) {
                var data = await response.json();

                games.value = data.games;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };
        onMounted(function () {
            fetchPage(1);
        });
        return {
            games, fetchPage, pages, currPage
        }
    }

}
</script>
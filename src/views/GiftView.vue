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
                    <button class="btn btn-primary">Add</button>
                </router-link>
            </div>
        </nav>


    </div>







    <div class="card-group">
        <div class="card" v-for="item in gifts.slice(0, 3)" :key="item._id">
            <router-link :to="`/gift/detail/${item._id}`">
                <img src="https://cdn.pixabay.com/photo/2019/12/16/15/47/vector-4699584_1280.png" class="card-img-top"
                    alt="">
            </router-link>
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }}</p>
                <div class="row">
                    <div class="col-6">
                        <p class="card-text"><small class="text-muted"></small>{{ item.amount-item.GiftID.length }} Remaining</p>
                    </div>
                    <div class="col-6">
                        <button class="btn btn-primary" @click="consume(item._id)">Consume</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="card-group">
        <div class="card" v-for="item in gifts.slice(3, 6)" :key="item._id">
            <router-link :to="`/gift/detail/${item._id}`">
                <img src="https://cdn.pixabay.com/photo/2019/12/16/15/47/vector-4699584_1280.png" class="card-img-top"
                    alt="">
            </router-link>
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text">{{ item.description }} </p>
                <div class="row">
                    <div class="col-6">
                        <p class="card-text"><small class="text-muted"></small>{{ item.amount-item.GiftID.length }} Remaining</p>
                    </div>
                    <div class="col-6">
                        <button class="btn btn-primary" @click="consume(item._id)">Consume</button>
                    </div>
                </div>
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
import jwt_decode from "jwt-decode";




export default {
    name: 'GiftView',
    components: {
        // HelloWorld
    }, setup() {
        const gifts = ref([]);
        const lastPage = ref(0);
        const perPage = ref(2);
        const currPage = ref(0);
        const user = ref({});
        const token = ref("");

        const pages = computed(() => {
            var pages = [];

            for (var i = 1; i <= lastPage.value; i++) {
                pages.push(i)
            }

            return pages;
        });


        onMounted(function () {
            token.value = localStorage.getItem("user");


            if (token.value) {
                var decoded = jwt_decode(token.value);
                alert(JSON.stringify(decoded))
                user.value = decoded;
            }
            fetchPage(1);

        });



        const fetchPage = async function (page) {

            currPage.value = page

            var response = await fetch("/api/gifts?perPage=" + perPage.value + "&page=" + page, {
                headers: {
                    "x-access-token": token.value
                }
            });

            if (response.ok) {
                var data = await response.json();

                gifts.value = data.gifts;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };


        const consume = async function (id) {

            var response = await fetch("/api/gifts/consume/" + id, {

                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json',
                    "x-access-token": token.value

                },

                // body: new URLSearchParams(new FormData(event.target))
                // body: JSON.stringify(gifts._id, user._id)

            });

            if (response.ok) {

                location.assign("/")

            }


        }






        return {
            gifts, fetchPage, pages, currPage, consume
        }
    }

}
</script>
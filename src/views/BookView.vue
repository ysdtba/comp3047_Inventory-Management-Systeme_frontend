<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/">Home</router-link>
                        <li class="breadcrumb-item active" aria-current="page">Books</li>
                    </ol>
                </div>
                <router-link to="/addbook" class="col-1">
                    <button class="btn btn-primary">Add</button>
                </router-link>
            </div>
        </nav>


    </div>




    <div class="card-group">
        <div class="card" v-for="item in books.slice(0, 3)" :key="item._id">
            <router-link :to="`/book/detail/${item._id}`">
                <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1773&q=80"
                    class="card-img-top" alt="">
            </router-link>
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text mb-2">{{ item.description }}</p>
                <div class="row">
                    <p class="card-text"  v-if="item.user.length > 0"><small class="text-muted"  ></small> Borrowed by  {{ item.user[0].name }}</p>

                    <div class="col-6">
                        <button class="btn btn-primary" v-if="item.user.length == 0" @click="borrow(item._id)">Borrow</button>
                    </div>
                    <div class="col-6">
                        <button class="btn btn-primary" v-if="item.user.length > 0 && item.user[0]._id == user._id"  @click="returnbook(item._id)">Return</button>
                    </div>
                </div>
            </div>
        </div>

    </div>
    <div class="card-group">
        <div class="card" v-for="item in books.slice(3, 6)" :key="item._id">
            <router-link :to="`/book/detail/${item._id}`">
                <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1773&q=80"
                    class="card-img-top" alt="">
            </router-link>
            <div class="card-body">
                <h5 class="card-title">{{ item.title }}</h5>
                <p class="card-text mb-2">{{ item.description }}</p>

                <div class="row">
                    <p class="card-text"  v-if="item.user.length > 0"><small class="text-muted" ></small> Borrowed by  {{ item.user[0].name }}</p>
                    <div class="col-6">
                        <button class="btn btn-primary" v-if="item.user.length == 0" @click="borrow(item._id)">Borrow</button>
                    </div>
                    <div class="col-6">
                        <button class="btn btn-primary" v-if="(item.user.length > 0 && item.user[0]._id == user._id)" @click="returnbook(item._id)">Return</button>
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
    name: 'BorrowView',
    components: {
        // HelloWorld
    }, setup() {
        const books = ref([]);
        const lastPage = ref(0);
        const perPage = ref(2);
        const currPage = ref(0);
        const token = ref("");
        const user = ref({});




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

            var response = await fetch("/api/books?perPage=" + perPage.value + "&page=" + page, {
                headers: {
                    "x-access-token": token.value
                }
            });

            if (response.ok) {
                var data = await response.json();

                books.value = data.books;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };

        const borrow = async function (id) {

            var response = await fetch("/api/books/borrow/" + id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json',
                    "x-access-token": token.value
                },

                // body: new URLSearchParams(new FormData(event.target))
                // body: JSON.stringify(books.value)
            });

            if (response.ok) {

                location.assign("/")

            }
        };


        const returnbook = async function (id) {
            console.log('returnbook')
            var response = await fetch("/api/books/return/" + id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json',
                    "x-access-token": token.value
                },

                // body: new URLSearchParams(new FormData(event.target))
                // body: JSON.stringify(books.value)
            });

            if (response.ok) {

                location.assign("/")

            }
        };





        return {
            books, fetchPage, pages, currPage, token, user, borrow ,returnbook
        }
    }

}
</script>
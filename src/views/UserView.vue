<template>
    <!-- <div class="row"> -->
    <div class="col-11">

        <nav aria-label="breadcrumb">
            <div class="row">
                <div class="col-11">
                    <ol class="breadcrumb">
                        <router-link class="breadcrumb-item" to="/">Home</router-link>
                        <li class="breadcrumb-item active" aria-current="page">Users</li>
                    </ol>
                </div>
                <router-link to="/adduser" class="col-1">
                    <button class="btn btn-primary" >Add</button>
                </router-link>
            </div>
        </nav>




    </div>







    <div class="card-group">
        <div class="card" v-for="item in users.slice(0, 4)" :key='item._id'>
            <div class="card-body">
                <h5 class="card-title">{{ item.name }}</h5>
                <p class="card-text">{{ item.email }}</p>
                <RouterLink class="stretched-link" :key="item._id" :to="`/user/update/${item._id}`">Updates</RouterLink>
            </div>
        </div>
    </div>
    <div class="card-group">
        <div class="card" v-for="item in users.slice(4, 8)" :key='item._id'>
            <div class="card-body">
                <h5 class="card-title">{{ item.name }}</h5>
                <p class="card-text">{{ item.email }}</p>
                <RouterLink class="stretched-link" :key="item._id" :to="`/user/update/${item._id}`">Updates</RouterLink>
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
    name: 'UserView',
    components: {
        // HelloWorld
    }, setup() {
        const users = ref([]);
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

            var response = await fetch("/api/users?perPage=" + perPage.value + "&page=" + page);

            if (response.ok) {
                var data = await response.json();

                users.value = data.users;
                lastPage.value = data.pages

            } else {
                alert(response.statusText);
            }
        };
        onMounted(function () {
            fetchPage(1);
        });
        return {
            users, fetchPage, pages, currPage
        }
    }

}
</script>
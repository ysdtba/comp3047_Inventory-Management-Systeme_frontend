<template>
    <nav aria-label="breadcrumb">
        <div class="row">
            <div class="col-11">
                <ol class="breadcrumb">
                    <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                    <router-link class="breadcrumb-item" to="/book"><a href="#">Games</a></router-link>
                    <li class="breadcrumb-item active" aria-current="page">Games Detail</li>
                </ol>
            </div>
        </div>
    </nav>


    <form class="row g-3">
        <div class="col-md-6">
            <label for="inputTitle" class="form-label">Title</label>
            <input type="String" class="form-control" v-model="games.title">
        </div>
        <div class="col-md-6">
            <label for="inputCategory" class="form-label">Category</label>
            <select v-model="games.category" class="form-select" aria-label="Default select example">
                <option selected>Sandbox</option>
                <option selected>Real-time strategy (RTS)</option>
                <option selected>Shooters (FPS and TPS)</option>
                <option selected>Multiplayer online battle arena (MOBA)</option>
                <option selected>Role-playing (RPG, ARPG, and More)</option>
                <option selected>Simulation and sports</option>
                <option selected>Puzzlers and party games</option>
                <option selected>Action-adventure</option>



            </select>
        </div>
        <div class="col-md-6">
            <label for="inputAuthor" class="form-label">ImageURL</label>
            <input type="String" class="form-control" v-model="games.imageURL">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Publisher</label>
            <input type="String" class="form-control" v-model="games.publisher">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Quantity</label>
            <input type="String" class="form-control" v-model="games.quantity">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Location</label>
            <input type="String" class="form-control" v-model="games.location">
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Description</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"
                v-model="games.description"></textarea>
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Remark</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3" v-model="games.remarks"></textarea>
        </div>
    </form>

    <div class="row">
        <div class="col">
            <button type="button" class="btn btn-primary" @click="update()">Add</button>
        </div>
        <div class="col text-end">
            <button type="button" class="btn btn-danger" @click="deletegame()">Delete</button>
        </div>
    </div>





</template>


<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'GameDetailView',
    components: {
    }, setup() {
        const games = ref({});
        const route = useRoute();



        onMounted(async () => {
            if (route.params.id) {
                var response = await fetch("/api/games/detail/" + route.params.id);

                if (response.ok) {
                    games.value = await response.json();
                } else {
                    alert(response.statusText);
                }
            }
        })

        const update = async function () {
            delete games.value._id;

            var response = await fetch("/api/games/detail/" + route.params.id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json'
                },

                // body: new URLSearchParams(new FormData(event.target))
                body: JSON.stringify(games.value)
            });

            if (response.ok) {

                var text = await response.text();
                alert(text);
                location.assign("/game")
            } else {
                alert(response.statusText)
            }

        }


        const deletegame = async function () {

            var r = confirm("Confirm Delete?");

            if (r) {

                var response = await fetch("/api/games/" + route.params.id, {
                    method: "delete",
                });

                if (response.ok) {
                    alert("game deleted");
                    location.assign("/game")
                } else {
                    alert(response.statusText)
                }
            } else {
                alert("cancelled");
            }
        }

        return {
            games,
            update,
            deletegame
        }
    }

}
</script>
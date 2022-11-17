<template>
    <nav aria-label="breadcrumb">
        <div class="row">
            <div class="col-11">
                <ol class="breadcrumb">
                    <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                    <router-link class="breadcrumb-item" to="/book"><a href="#">Gifts</a></router-link>
                    <li class="breadcrumb-item active" aria-current="page">Gifts Detail</li>
                </ol>
            </div>
        </div>
    </nav>


    <form class="row g-3">
        <div class="col-md-6">
            <label for="inputTitle" class="form-label">Title</label>
            <input type="String" class="form-control" v-model="gifts.title">
        </div>
        <div class="col-md-6">
            <label for="inputCategory" class="form-label">Category</label>
            <select v-model="gifts.category" class="form-select" aria-label="Default select example">
                <option selected>Cakes</option>
                <option selected>Flowers</option>
                <option selected>Personalized Gifts</option>
                <option selected>Fashion and Lifestyle Gifts</option>
                <option selected>Jewellery</option>
                <option selected>Toys & Games</option>
                <option selected>Gourmet</option>




            </select>
        </div>
        <div class="col-md-6">
            <label for="inputAuthor" class="form-label">ImageURL</label>
            <input type="String" class="form-control" v-model="gifts.imageURL">
        </div>
        <div class="col-md-3">
            <label for="inputPassword4" class="form-label">Amount</label>
            <input type="String" class="form-control" v-model="gifts.amount">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Unit price(HKD)</label>
            <input type="String" class="form-control" v-model="gifts.unit_price">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Donated By</label>
            <input type="String" class="form-control" v-model="gifts.donated_by">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Location</label>
            <input type="String" class="form-control" v-model="gifts.location">
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Description</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"
                v-model="gifts.description"></textarea>
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Remark</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3" v-model="gifts.remarks"></textarea>
        </div>
    </form>

    <div class="row">
        <div class="col">
            <button type="button" class="btn btn-primary" @click="update()">Add</button>
        </div>
        <div class="col text-end">
            <button type="button" class="btn btn-danger" @click="deletegift()">Delete</button>
        </div>
    </div>






</template>


<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'GiftDetailView',
    components: {
    }, setup() {
        const gifts = ref({});
        const route = useRoute();



        onMounted(async () => {
            if (route.params.id) {
                var response = await fetch("/api/gifts/detail/" + route.params.id);

                if (response.ok) {
                    gifts.value = await response.json();
                } else {
                    alert(response.statusText);
                }
            }
        })

        const update = async function () {
            delete gifts.value._id;

            var response = await fetch("/api/gifts/detail/" + route.params.id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json'
                },

                // body: new URLSearchParams(new FormData(event.target))
                body: JSON.stringify(gifts.value)
            });

            if (response.ok) {

                var text = await response.text();
                alert(text);
                location.assign("/gift")
            } else {
                alert(response.statusText)
            }

        }



        const deletegift = async function () {

            var r = confirm("Confirm Delete?");

            if (r) {

                var response = await fetch("/api/gifts/" + route.params.id, {
                    method: "delete",
                });

                if (response.ok) {
                    alert("gift deleted");
                    location.assign("/gift")
                } else {
                    alert(response.statusText)
                }
            } else {
                alert("cancelled");
            }
        }


        return {
            gifts,
            update,
            deletegift
        }
    }

}
</script>
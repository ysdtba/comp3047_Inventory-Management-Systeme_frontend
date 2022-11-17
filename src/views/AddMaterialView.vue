<template>
    <nav aria-label="breadcrumb">
        <div class="row">
            <div class="col-11">
                <ol class="breadcrumb">
                    <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                    <router-link class="breadcrumb-item" to="/book"><a href="#">Materials</a></router-link>
                    <li class="breadcrumb-item active" aria-current="page">Materials Detail</li>
                </ol>
            </div>
        </div>
    </nav>


    <form class="row g-3">
        <div class="col-md-6">
            <label for="inputTitle" class="form-label">Title</label>
            <input type="String" class="form-control" v-model="materials.Title">
        </div>
        <div class="col-md-6">
            <label for="inputCategory" class="form-label">Category</label>
            <select v-model="materials.Category" class="form-select" aria-label="Default select example">
                <option selected>Fibers</option>
                <option selected>Paper</option>
                <option selected>Natural Textiles</option>
                <option selected>Plastic</option>
                <option selected>Wood</option>
                <option selected>Leather</option>




            </select>
        </div>
        <div class="col-md-6">
            <label for="inputAuthor" class="form-label">ImageURL</label>
            <input type="String" class="form-control" v-model="materials.imageURL">
        </div>
        <div class="col-md-3">
            <label for="inputPassword4" class="form-label">Quantity</label>
            <input type="String" class="form-control" v-model="materials.quantity">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Location</label>
            <input type="String" class="form-control" v-model="materials.location">
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Description</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"
                v-model="materials.description"></textarea>
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Remark</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"
                v-model="materials.remarks"></textarea>
        </div>
    </form>

    <div class="row">
        <div class="col">
            <button type="button" class="btn btn-primary" @click="add()">Add</button>
        </div>
    </div>






</template>


<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'AddMaterialView',
    components: {
    }, setup() {
        const materials = ref({type:"material"});
        const route = useRoute();



        onMounted(async () => {
            if (route.params.id) {
                var response = await fetch("/api/materials/detail/" + route.params.id);

                if (response.ok) {
                    materials.value = await response.json();
                } else {
                    alert(response.statusText);
                }
            }
        })

        const add = async function () {
            delete materials.value._id;

            var response = await fetch("/api/add", {
                method: "post",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json'
                },

                // body: new URLSearchParams(new FormData(event.target))
                body: JSON.stringify(materials.value)
            });

            if (response.ok) {

                var text = await response.text();
                alert(text);
                location.assign("/material")
            } else {
                alert(response.statusText)
            }

        }


    


        return {
            materials,
            add
        }
    }

}
</script>
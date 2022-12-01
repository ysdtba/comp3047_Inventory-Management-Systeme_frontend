<template>
    <nav aria-label="breadcrumb">
        <div class="row">
            <div class="col-11">
                <ol class="breadcrumb">
                    <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                    <router-link class="breadcrumb-item" to="/user"><a href="#">Users</a></router-link>
                    <li class="breadcrumb-item active" aria-current="page">User Detail</li>
                </ol>
            </div>
        </div>
    </nav>


    <form class="row g-3 mb-3">
        <div class="col-md-6">
            <label for="inputEmail" class="form-label">Email</label>
            <input type="String" class="form-control" v-model="users.email" placeholder="email">
        </div>
        <div class="col-md-6">
            <label for="inputFullname" class="form-label">Full Name</label>
            <input type="String"  class="form-control" v-model="users.name" placeholder="full name">
        </div>
        <div class="col-md-4">
            <label for="inputPassword" class="form-label">Password</label>
            <input type="String"  class="form-control" v-model="users.password" placeholder="password">
        </div>
        <div class="col-md-4">
            <label for="inputType" class="form-label">Type</label>
            <select v-model="users.type" class="form-select" aria-label="Default select example" placeholder="open this select menu" >
                <option selected>Admin</option>
                <option selected>Normal</option>
            </select>
        </div>
        <div class="col-md-4">
            <label for="inputPhone" class="form-label">Phone</label>
            <input type="String"  class="form-control" v-model="users.phone" placeholder="phone">
        </div>
    </form> 

    <div class="row">
        <div class="col">
            <button type="button" class="btn btn-primary" @click="update()">Save</button>
        </div>
        <div class="col text-end">
            <button type="button" class="btn btn-danger" @click="deleteuser()">Delete</button>
        </div>
    </div>
   





</template>


<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'UserUpdateView',
    components: {
    }, setup() {
        const users = ref({});
        const route = useRoute();



        onMounted(async () => {
            if (route.params.id) {
                var response = await fetch("/api/users/update/" + route.params.id);

                if (response.ok) {
                    users.value = await response.json();
                } else {
                    alert(response.statusText);
                }
            }
        })

        const update = async function () {
            delete users.value._id;

            var response = await fetch("/api/users/update/" + route.params.id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json'
                },

                // body: new URLSearchParams(new FormData(event.target))
                body: JSON.stringify(users.value)
            });

            if (response.ok) {

                var text = await response.text();
                alert(text);
                location.assign("/user")
            } else {
                alert(response.statusText)
            }

        }


        const deleteuser = async function () {

            var r = confirm("Confirm Delete?");

            if (r) {

                var response = await fetch("/api/users/" + route.params.id, {
                    method: "delete",
                });

                if (response.ok) {
                    alert("user deleted");
                    location.assign("/user")
                } else {
                    alert(response.statusText)
                }
            } else {
                alert("cancelled");
            }
        }

        return {
            users,
            update,
            deleteuser
        }
    }

}
</script>
<template>


    <div class="col-md-12 ">
        <label for="inputEmial" class="fw-bold">Email address</label>
        <input type="String" class="form-control" v-model="user.email">
    </div>
    <div class="col-md-12 mb-5">
        <label class="form-label">We'll never share your email with anyone else.</label>
    </div>
    <div class="col-md-12 mb-5">
        <label for="inputEmial" class="fw-bold">Password</label>
        <input type="String" class="form-control" v-model="user.password">
    </div>



    <!-- <router-link class="d-flex" role="search" to="/login"> -->
        <div class="col">
            <button type="submit" class="btn btn-primary" @click="login">Log in</button>
        </div>
    <!-- </router-link> -->
</template>






<script>
import { ref } from "vue";
import jwt_decode from "jwt-decode";

export default {
    name: 'LoginView',
    setup() {
        const user = ref({});

        const login = async function () {

            var response = await fetch("/api/login", {
                method: "post",
                headers: {
                    "content-type": "application/json"
                },
                body: JSON.stringify(user.value)
            });

            if (response.ok) {
                var data = await response.json();

                localStorage.setItem("user", data.token);

                var decoded = jwt_decode(data.token);
                alert(JSON.stringify(decoded));
                location.assign("/");
                // alert(JSON.stringify(data))
                // alert("login Successfully.")
            } else {
                alert(response.statusText)
            }
        }

        return {
            user, login
        }
    }
}
</script>
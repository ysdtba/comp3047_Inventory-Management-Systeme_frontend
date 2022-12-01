<template>

  <nav class="navbar navbar-expand-lg bg-light mb-5">
    <div class="container-fluid">
      <router-link class="navbar-brand" to="/">Inventory</router-link>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
          <li v-if="token" class="nav-item">
            <router-link class="nav-link active" aria-current="page" to="/book">Books</router-link>
          </li>
          <li v-if="token" class="nav-item">
            <router-link class="nav-link active" aria-current="page" to="/game">Games</router-link>
          </li>
          <li v-if="token" class="nav-item">
            <router-link class="nav-link active" aria-current="page" to="/gift">Gifts</router-link>
          </li>
          <li v-if="token" class="nav-item">
            <router-link class="nav-link active" aria-current="page" to="/material">Materials</router-link>
          </li>
          <li v-if="token && user.type == 'admin'" class="nav-item">
            <router-link class="nav-link active" aria-current="page" to="/material">Users</router-link>
          </li>
        </ul>
        <form v-if="token" class="d-flex" role="search" action="/search">
          <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search" name="search">
          <div class="col">
            <button class="btn btn-primary me-2">Search</button>
          </div>
        </form>
        <router-link v-if="!token" class="d-flex" role="search" to="/login" action="login">
          <div class="col">
            <button class="btn btn-primary me-2">Sign in</button>
          </div>
        </router-link>
        <div v-if="token" class="d-flex" role="search" to="/" action="logout">
          <div class="col">
            <button class="btn btn-outline-secondary" @click="logout()">Sign out</button>
          </div>
        </div>

      </div>
    </div>
  </nav>
  <div class="container text-start">
    <router-view />
  </div>
</template>

<script>
import { onMounted, ref } from "vue";
import jwt_decode from "jwt-decode";


export default {
  name: 'MaterialView',
  components: {

  }, setup() {

    const token = ref("");
    const user = ref({});

    const logout = async function () {

      localStorage.removeItem('user');
      // location.reload();
      location.assign("/");

    };

    onMounted(() => {
      token.value = localStorage.getItem("user");
      if (token.value) {
        var decoded = jwt_decode(token.value);
        user.value = decoded;
      }
    })

    return {
      token,
      user,
      logout
    }
  }
}

</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>

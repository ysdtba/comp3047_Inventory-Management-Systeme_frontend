<template>
    <nav aria-label="breadcrumb">
        <div class="row">
            <div class="col-11">
                <ol class="breadcrumb">
                    <router-link class="breadcrumb-item" to="/"><a href="#">Home</a></router-link>
                    <router-link class="breadcrumb-item" to="/book"><a href="#">Books</a></router-link>
                    <li class="breadcrumb-item active" aria-current="page">Books Detail</li>
                </ol>
            </div>
        </div>
    </nav>


    <form class="row g-3">
        <div class="col-md-6">
            <label for="inputTitle" class="form-label">Title</label>
            <input type="String" class="form-control" v-model="books.title">
        </div>
        <div class="col-md-6">
            <label for="inputCategory" class="form-label">Category</label>
            <select v-model="books.category" class="form-select" aria-label="Default select example">
                <option selected>Action and Adventure</option>
                <option selected>Classics</option>
                <option selected>Comic Book or Graphic Novel</option>
                <option selected>Detective and Mystery</option>
                <option selected>Fantasy</option>
                <option selected>Historical Fiction</option>
                <option selected>Horror</option>
                <option selected>Literary Fiction</option>



            </select>
        </div>
        <div class="col-md-6">
            <label for="inputAuthor" class="form-label">Author</label>
            <input type="String" class="form-control" v-model="books.author">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Publisher</label>
            <input type="String" class="form-control" v-model="books.publisher">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Year</label>
            <input type="String" class="form-control" v-model="books.year">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">Location</label>
            <input type="String" class="form-control" v-model="books.location">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">ISBN</label>
            <input type="String" class="form-control" v-model="books.ISBN">
        </div>
        <div class="col-md-6">
            <label for="inputPassword4" class="form-label">ImageURL</label>
            <input type="String" class="form-control" v-model="books.imageURL">
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Description</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"
                v-model="books.description"></textarea>
        </div>
        <div class="mb-3">
            <label for="exampleFormControlTextarea1" class="form-label">Remark</label>
            <textarea class="form-control" id="exampleFormControlTextarea1" rows="3" v-model="books.remarks"></textarea>
        </div>
    </form>

    <div class="row">
        <div class="col">
            <button type="button" class="btn btn-primary" @click="update()">Add</button>
        </div>
        <div class="col text-end">
            <button type="button" class="btn btn-danger" @click="deletebook()">Delete</button>
        </div>
    </div>
   





</template>


<script>
// @ is an alias to /src
// import HelloWorld from '@/components/HelloWorld.vue'
import { ref, onMounted } from "vue";
import { useRoute } from 'vue-router';

export default {
    name: 'BookDetailView',
    components: {
    }, setup() {
        const books = ref({});
        const route = useRoute();



        onMounted(async () => {
            if (route.params.id) {
                var response = await fetch("/api/books/detail/" + route.params.id);

                if (response.ok) {
                    books.value = await response.json();
                } else {
                    alert(response.statusText);
                }
            }
        })

        const update = async function () {
            delete books.value._id;

            var response = await fetch("/api/books/detail/" + route.params.id, {
                method: "put",
                headers: {
                    // 'Content-Type': 'application/x-www-form-urlencoded',
                    'Content-Type': 'application/json'
                },

                // body: new URLSearchParams(new FormData(event.target))
                body: JSON.stringify(books.value)
            });

            if (response.ok) {

                var text = await response.text();
                alert(text);
                location.assign("/book")
            } else {
                alert(response.statusText)
            }

        }


        const deletebook = async function () {

            var r = confirm("Confirm Delete?");

            if (r) {

                var response = await fetch("/api/books/" + route.params.id, {
                    method: "delete",
                });

                if (response.ok) {
                    alert("book deleted");
                    location.assign("/book")
                } else {
                    alert(response.statusText)
                }
            } else {
                alert("cancelled");
            }
        }


        return {
            books,
            update,
            deletebook
        }
    }

}
</script>
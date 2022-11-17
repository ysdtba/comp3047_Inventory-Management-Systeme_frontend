<template>

  <div class="row"></div>
  <p></p>

  <div class="row">
    <div class="col-6">
      <div class="card w-100" style="height: 350px;">
        <div class="card-body">
          <p></p>
          <h1 class="card-title">Inventory System</h1>
          <p></p>
          <p class="card-text">With supporting text below as a natural lead-in to additional content.</p>
        </div>
      </div>
    </div>

    <div class="col-6">
      <apexchart width="380" type="pie" :options="options" :series="series"></apexchart>
    </div>

  </div>



  <!-- <div class="card-group"> -->
  <div class="row"></div>
  <p></p>
  <p></p>


  <div class="row">
    <div class="col-3">
      <router-link class="card" to="/Book">
        <img src="https://images.unsplash.com/photo-1497633762265-9d179a990aa6?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1773&q=80"
          class="card-img-top" style="height:250px" alt="...">
        <div class="card-body">
          <h5 class="card-title">Books</h5>
        </div>
      </router-link>
    </div>

    <div class="col-3">
      <router-link class="card" to="/game">
        <img src="https://img.freepik.com/free-vector/joystick-game-sport-technology_138676-2045.jpg?w=2000"
          class="card-img-top" style="height:250px" alt="...">
        <div class="card-body">
          <h5 class="card-title">Games</h5>
        </div>
      </router-link>
    </div>



    <div class="col-3">
      <router-link class="card" to="/gift">
        <img src="https://cdn.pixabay.com/photo/2019/12/16/15/47/vector-4699584_1280.png" class="card-img-top"
          style="height:250px" alt="...">
        <div class="card-body">
          <h5 class="card-title">Gifts</h5>
        </div>
      </router-link>
    </div>

    <div class="col-3">
      <router-link class="card" to="material">
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTjvDc4D_sreMrDoarn54buXW25JchN9Z6tDg&usqp=CAU"
          class="card-img-top" style="height:250px" alt="...">
        <div class="card-body">
          <h5 class="card-title">Materials</h5>
        </div>
      </router-link>
    </div>

  </div>

  <!-- </div> -->
  <div class="row">
    <p></p>
  </div>

</template>



<script>

import { ref,onMounted} from "vue";

export default {
  name: 'HomeView',
  components: {
    // HelloWorld
  }, setup() {
    const options = ref({});
    const series = ref([44, 55, 41, 17, 15]);

    onMounted(async () => {

      var response = await fetch("/api/items/aggregate/groupby");

      if (response.ok) {
        var items = await response.json();

        series.value = items.map(a => a.count);
        options.value = { labels: items.map(a => a._id) };
      }
    });


    return {
      options, series
    }
  }

}
</script>

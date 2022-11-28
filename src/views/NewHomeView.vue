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
  
  
  
  
  
  
  
      
  
     
  
   
  
  
  </template>
  
  
  
  <script>
  
  import { ref,onMounted} from "vue";
  
  export default {
    name: 'NewHomeView',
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
  
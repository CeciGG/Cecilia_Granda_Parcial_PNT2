<template>
  <section class="card">
    <div class="card-header">
      <h2>Conversor de Temperatura</h2>
    </div>

    <div class="card-body">
        <label class="me-2" for="temperatura">Ingrese tempratura en °C</label>
        <input type="number" v-model="temperatura"><br>
        <hr>
        <p>Conv temperatura °F: <span :style="{color: getColor}">{{ calcularFarenheit() }}</span></p>  
        <p>Conv temperatura °K: <span :style="{color: getColor}">{{ calcularKelvin() }}</span></p>  
      <br>

    </div>
  </section>
</template>

<script>
export default {
  name: 'Conversor',
  data() {
    return {
      temperatura: 0,
      color:""
    }
  },

  methods: { 
    calcularFarenheit() {
      return (this.temperatura * 9/5) + 32 
    },
    calcularKelvin() {
      return this.temperatura + 273.15
    }
  },
  computed: {
    getColor() {
      if(this.temperatura <= 0){
        return "blue"
      }else if(this.temperatura < 15){
        return "magenta"
      }else{
        return "red"
      }
    }
  }
}
</script>

<style scoped>
.card-header {
  background-color: brown;
  color: white;
}

label {
  text-transform: capitalize;
  margin-top: 10px;
}

</style>

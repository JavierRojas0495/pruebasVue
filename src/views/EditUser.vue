<template>
  <div>
     <Header /> 
      <div class="container">
          <form class="row g-3 mt-4">

              <div class="col-12">
                <h2>Editar Usuario </h2>
              </div>

              <div class="col-md-6">
                <label for="inputFirstName" class="form-label">Nombre</label>
                <input type="text" class="form-control" id="inputFirstName" v-model="form.firstName">
              </div>
              <div class="col-md-6">
                <label for="inputLastName" class="form-label">Apellido</label>
                <input type="text" class="form-control" id="inputLastName" v-model="form.lastName">
              </div>

              <div class="col-md-6">
                <label for="inputEmail4" class="form-label">Correo</label>
                <input type="email" class="form-control" id="inputEmail4" v-model="form.email">
              </div>

              <div class="col-md-6">
                <label for="inputPhone" class="form-label">Telefono</label>
                <input type="text" class="form-control" id="inputPhone" v-model="form.phome">
              </div>

              <div class="col-md-4">
                <label for="inputAge" class="form-label">Edad</label>
                <input type="number" class="form-control" id="inputAge" v-model="form.age">
              </div>
              <div class="col-md-4">
                <label for="inputBirthDate" class="form-label">Fecha Nacimiento</label>
                <input type="date" class="form-control" id="inputBirthDate" v-model="form.birthDate">
              </div>
              <div class="col-md-4">
                <label for="inputUsername" class="form-label">Nombre de usuario</label>
                <input type="text" class="form-control" id="inputUsername" v-model="form.username">
              </div>  

              <div class="col-12">
                
                  <a type="button" class="btn btn-primary m-2" v-on:click="regresar()">Regresar</a>
                  <button type="submit" class="btn btn-success">Guardar Cambios</button>
                
                
              </div>

            </form>
      </div>
   <Footer />
  </div>
</template>

<script>

import Header from '@/components/MainHeader.vue';
import Footer from '@/components/MainFooter.vue';
import axios from 'axios';

export default {
  
  name: 'EditUserView',
  components: {
    Header,
    Footer
  },

  data() {
    return {
      usuarioid: null,
      form: {
        firstName: '',
        lastName: '',
        phome: '',
        email: '',
        age: null,
        birthDate: '',
        username: '',
      }
    };
  },

  methods: {
    regresar() {
      this.$router.push('/dashboard');
    }
  },

  mounted() {
    const token = localStorage.getItem('token');
    const userId = this.$route.params.id;

    if (!token) {
      this.$router.push('/');
      return;
    }

    
    //console.log('ID del usuario a editar:', userId);

    axios.get('https://dummyjson.com/users/' + userId)
    .then(response => {
      this.usuarioid = response.data;
      console.log('Datos del usuario autenticado desde el Edit:', this.usuarioid);
      this.form.firstName = this.usuarioid.firstName;
      this.form.lastName = this.usuarioid.lastName;
      this.form.phome = this.usuarioid.phone;
      this.form.email = this.usuarioid.email;
      this.form.age = this.usuarioid.age;
      this.form.birthDate = this.usuarioid.birthDate;
      this.form.username = this.usuarioid.username;
  })
    .catch(error => {
      console.error('Error al obtener usuarios:', error.response?.data);
      this.$router.push('/');
    });

    
  }

};
</script>

<style scoped>
</style>
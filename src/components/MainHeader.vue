<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark justify-content-between px-4">
    <a class="navbar-brand" href="#">NavBar</a>

    <div class="d-flex align-items-center">
      <span v-if="usuario" class="text-white me-2">
        {{ usuario.firstName }} {{ usuario.lastName }}
      </span>
    </div>
  </nav>
</template>


<script>
import axios from 'axios';

export default {
  name: 'MainHeader',
  data() {
    return {
      usuario: null
    };
  },
  mounted() {
    const token = localStorage.getItem('token');

    if (!token) {
      this.$router.push('/');
      return;
    }

    axios.get('https://dummyjson.com/user/me', {
      headers: {
        'Authorization': 'Bearer ' + token
      }
    })
    .then(response => {
      this.usuario = response.data;
      //console.log('Datos del usuario autenticado desde el Header:', response.data);
    })
    .catch(error => {
      console.error('Error al obtener usuario:', error.response?.data);
      this.$router.push('/');
    });
  }

};
</script>

<style scoped>
nav {
    padding: 10px;
    background-color: #050000;
}
</style>
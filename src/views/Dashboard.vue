<template>
    <div class="dashboard">
      <Header />

          <div class="container mt-4">
          <table class="table table table-hover">
            
            <thead>
              <tr>
                <th scope="col">#</th>
                <th scope="col">Nombre</th>
                <th scope="col">Apellido</th>
                <th scope="col">Correo</th>
                <th scope="col">Telefono</th>
              </tr>
            </thead>
            <tbody>
              <tr class="" v-for="usuario in usuarios" :key="usuario.id" v-on:click="editUser(usuario.id)">
                <th scope="row"> {{ usuario.id }} </th>
                <td>{{ usuario.firstName }}</td>
                <td>{{ usuario.lastName }}</td>
                <td>{{ usuario.email }}</td>
                <td>{{ usuario.phone }}</td>
              </tr>
            </tbody>
          </table>

          </div>

      <Footer />    
    </div>
</template>


<script>

import Header from '@/components/MainHeader.vue';
import Footer from '@/components/MainFooter.vue';
import axios from 'axios';

export default {

  name: 'DashboardView',
  components: {
    Header,
    Footer
  },

  data() {
    return {
      usuarios: null
    };
  },
  methods: {
    editUser(id) {
      console.log('Editar usuario con ID:', id);
      const token = localStorage.getItem('token');

    if (!token) {
      this.$router.push('/');
      return;
    }

    this.$router.push({ name: 'EditUser', params: { id: id } });

    }

  },
  mounted() {
    const token = localStorage.getItem('token');

    if (!token) {
      this.$router.push('/');
      return;
    }

    axios.get('https://dummyjson.com/users')
    .then(response => {
      this.usuarios = response.data.users;
      //console.log('Datos del usuario autenticado desde el Dashboard:', this.usuarios);
    })
    .catch(error => {
      console.error('Error al obtener usuarios:', error.response?.data);
      this.$router.push('/');
    });
  }
  
}

</script>

<style scoped>

  
    
</style>
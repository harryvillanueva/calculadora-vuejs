<script setup>
import { ref } from 'vue';
import axios from 'axios';


const num1 = ref(null);
const num2 = ref(null);
const resultado = ref(null);
const operacionActual = ref('');
const error = ref('');
const URL_BASE = 'http://localhost:8080';


const realizarOperacion = async (operacion) => {
    
    resultado.value = null;
    error.value = '';
    operacionActual.value = operacion;

    
    const endpoint = `${URL_BASE}/${operacion}`;
    
    
    const datos = {
        operando1: num1.value,
        operando2: num2.value
    };

    try {
        
        const response = await axios.post(endpoint, datos);
        
        
        if (response.data && typeof response.data.resultado === 'number') {
            resultado.value = response.data.resultado;
        } else if (typeof response.data === 'number') {
             
            resultado.value = response.data;
        } else {
            error.value = 'Respuesta del servidor no válida o incompleta.';
        }

    } catch (err) {
        
        console.error("Error al realizar la operación:", err);
        
        if (err.response) {
            
            error.value = `Error ${err.response.status}: ${err.response.data.message || err.response.data || 'El servidor devolvió un error.'}`;
        } else if (err.request) {
            
            error.value = 'Error de red. ¿El servidor Spring Boot está encendido y CORS está bien configurado?';
        } else {
            
            error.value = 'Ocurrió un error al enviar la petición.';
        }
    }
};
</script>

<template>
  <div class="calculadora-container">
    <h1>Calculadora vue.js + Spring boot</h1>
    

    <div class="input-group">
      <label for="num1">Número 1:</label>
      <input type="number" id="num1" v-model.number="num1" placeholder="Primer número">
    </div>

    <div class="input-group">
      <label for="num2">Número 2:</label>
      <input type="number" id="num2" v-model.number="num2" placeholder="Segundo número">
    </div>

    <div class="button-group">
      <button @click="realizarOperacion('sumar')">
        Sumar ➕
      </button>
      <button @click="realizarOperacion('restar')">
        Restar ➖
      </button>
      <button @click="realizarOperacion('multiplicar')">
        Multiplicar ✖️
      </button>
      <button @click="realizarOperacion('dividir')">
        Dividir ➗
      </button>
    </div>

    <div v-if="resultado !== null" class="resultado-box success">
      Resultado de **{{ operacionActual }}**:
      <span class="resultado-valor">{{ resultado }}</span>
    </div>

    <div v-if="error" class="resultado-box error">
      **Error en la Petición:** {{ error }}
    </div>
  </div>
</template>

<style scoped>
.calculadora-container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}
.input-group, .button-group {
  margin-bottom: 20px;
}
.input-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
.input-group input {
  width: 100%;
  padding: 10px;
  box-sizing: border-box;
  border: 1px solid #ddd;
  border-radius: 4px;
}
.button-group button {
  padding: 10px 15px;
  margin-right: 10px;
  cursor: pointer;
  background-color: #007bff; 
  color: white;
  border: none;
  border-radius: 4px;
  transition: background-color 0.3s;
}
.button-group button:hover {
  background-color: #0056b3;
}
.resultado-box {
  padding: 15px;
  border-radius: 4px;
  margin-top: 15px;
  font-weight: bold;
}
.success {
  background-color: #e6ffe6;
  border: 1px solid #4CAF50;
  color: #333;
}
.error {
  background-color: #ffe6e6;
  border: 1px solid #f44336;
  color: #f44336;
}
.resultado-valor {
    font-size: 1.5em;
    color: #4CAF50;
    margin-left: 10px;
    font-weight: bold;
}

</style>
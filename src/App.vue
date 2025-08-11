<script setup>
import { ref, computed } from 'vue';

const num1 = ref(0);
const num2 = ref(0);
const operacao = ref('soma');
const resultado = ref(0);

const simboloOperacao = computed(() => {
  switch(operacao.value) {
    case 'soma': return '+';
    case 'subtracao': return '-';
    case 'multiplicacao': return '×';
    case 'divisao': return '÷';
    default: return '';
  }
});

const calcular = () => {
  const a = num1.value;
  const b = num2.value;
  
  if (typeof a !== 'number' || typeof b !== 'number') {
    resultado.value = 'Entrada inválida';
    return;
  }
  
  switch(operacao.value) {
    case 'soma':
      resultado.value = a + b;
      break;
    case 'subtracao':
      resultado.value = a - b;
      break;
    case 'multiplicacao':
      resultado.value = a * b;
      break;
    case 'divisao':
      resultado.value = b !== 0 ? a / b : 'Erro: divisão por zero';
      break;
    default:
      resultado.value = 0;
  }
};
</script>

<template>
  <div class="container">
    <header class="p-5 mb-4 mt-4 bg-light rounded-3">
      <h1>Calculadora Aritmética</h1>
      <p>Faça seus cálculos de adição, subtração, multiplicação e divisão!</p>
    </header>
    <form @submit.prevent="calcular" class="mb-3 bg-dark text-light p-3 rounded-3">
      <div class="row">
        <div class="col">
          <div class="d-flex align-items-center justify-content-center gap-2">
            <input v-model.number="num1" class="form-control rounded-3" type="number" placeholder="Digite seu número">
            <span class="fs-3">{{ simboloOperacao }}</span>
            <input v-model.number="num2" class="form-control rounded-3" type="number" placeholder="Digite seu número">
          </div>
          <div class="mt-3 d-flex flex-column align-items-center gap-2">
            <select v-model="operacao" class="form-control w-auto">
              <option value="soma">Somar (+)</option>
              <option value="subtracao">Subtrair (-)</option>
              <option value="multiplicacao">Multiplicar (×)</option>
              <option value="divisao">Dividir (÷)</option>
            </select>
            <button class="btn btn-primary mt-2" type="submit">Calcular</button>
          </div>
          <div class="mt-3 text-center fs-4">
            Resultado: <span class="fw-bold">{{ resultado }}</span>
          </div>
        </div>
      </div>
    </form> 
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
}

input[type="number"] {
  text-align: center;
}

.form-control {
  width: 120px;
}
</style>
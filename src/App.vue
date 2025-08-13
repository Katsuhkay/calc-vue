<script setup>
import { ref, computed, watch } from 'vue';

// Variáveis reativas
const num1 = ref(0);
const num2 = ref(0);
const operacao = ref('soma');

// Propriedade computada para o símbolo da operação
const simboloOperacao = computed(() => {
  switch(operacao.value) {
    case 'soma': return '+';
    case 'subtracao': return '-';
    case 'multiplicacao': return '×';
    case 'divisao': return '÷';
    default: return '';
  }
});

// Propriedade computada para o cálculo automático
const resultado = computed(() => {
  const a = num1.value;
  const b = num2.value;
  
  // Verifica se os valores são números válidos
  if (typeof a !== 'number' || typeof b !== 'number') {
    return 'Entrada inválida';
  }
  
  // Executa a operação selecionada
  switch(operacao.value) {
    case 'soma': return a + b;
    case 'subtracao': return a - b;
    case 'multiplicacao': return a * b;
    case 'divisao': return b !== 0 ? a / b : 'Erro: divisão por zero';
    default: return 0;
  }
});
</script>

<template>
  <div class="container">
    <header class="p-5 mb-4 mt-4 bg-light rounded-3">
      <h1>Calculadora Aritmética Automática</h1>
      <p>O resultado é calculado instantaneamente!</p>
    </header>
    <div class="mb-3 bg-dark text-light p-3 rounded-3">
      <div class="row">
        <div class="col">
          <div class="d-flex align-items-center justify-content-center gap-2">
            <input 
              v-model.number="num1" 
              class="form-control rounded-3" 
              type="number" 
              placeholder="Primeiro número"
            >
            <span class="fs-3">{{ simboloOperacao }}</span>
            <input 
              v-model.number="num2" 
              class="form-control rounded-3" 
              type="number" 
              placeholder="Segundo número"
            >
          </div>
          <div class="mt-3 d-flex flex-column align-items-center gap-2">
            <select v-model="operacao" class="form-control w-auto">
              <option value="soma">Somar (+)</option>
              <option value="subtracao">Subtrair (-)</option>
              <option value="multiplicacao">Multiplicar (×)</option>
              <option value="divisao">Dividir (÷)</option>
            </select>
          </div>
          <div class="mt-3 text-center fs-4">
            Resultado: <span class="fw-bold">{{ resultado }}</span>
          </div>
        </div>
      </div>
    </div> 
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
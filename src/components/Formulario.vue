<script setup>
const props = defineProps([
    'numero1', 
    'numero2', 
    'operacao', 
    'alterarNumero1', 
    'alterarNumero2', 
    'alterarOperacao',
    'limparCampos',
]);
</script>

<template>
    <div class="row g-3">
        <div class="col-md-4">
            <input 
                :value="props.numero1" 
                @input="props.alterarNumero1" 
                type="number" 
                class="form-control" 
                placeholder="Número 1" 
                required 
            />
        </div>
        <div class="col-md-4">
            <select 
                :value="props.operacao" 
                @change="(e) => { props.alterarOperacao(e); props.limparCampos(); }"
                class="form-select"
            >
                <option value="adicao">Adição (+)</option>
                <option value="subtracao">Subtração (-)</option>
                <option value="multiplicacao">Multiplicação (*)</option>
                <option value="divisao">Divisão (/)</option>
            </select>
        </div>
        <div class="col-md-4">
            <input 
                :value="props.numero2" 
                @input="props.alterarNumero2" 
                type="number" 
                class="form-control" 
                placeholder="Número 2" 
                required 
            />
        </div>
    </div>
</template>
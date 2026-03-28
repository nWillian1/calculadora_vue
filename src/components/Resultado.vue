<script setup>
    const props = defineProps(['resultado', 'salvarNoHistorico']);
</script>


<template>
    <div class="mt-4 p-3 bg-primary text-white rounded text-center">
    <h2 class="m-0">Resultado: {{ props.resultado }}</h2>
    <button @click="props.salvarNoHistorico" class="btn btn-sm btn-outline-light mt-2">
    <span class="opacity-75"></span> Salvar Operação no Histórico
</button>
</div>
</template>
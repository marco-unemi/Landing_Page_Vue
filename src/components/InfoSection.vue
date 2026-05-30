<script setup>
const services = [
	{
		title: "Vivienda a medida",
		text: "Proyectamos casas pensadas para la rutina, la luz natural y el crecimiento real de cada familia.",
	},
	{
		title: "Remodelación integral",
		text: "Reordenamos espacios existentes para mejorar circulación, materiales, almacenamiento y confort.",
	},
	{
		title: "Dirección de obra",
		text: "Acompañamos la ejecución con criterios técnicos, control de avances y decisiones claras en obra.",
	},
];

const steps = [
	"Levantamos necesidades, medidas y condiciones del lugar.",
	"Desarrollamos el anteproyecto con planos, materialidad y presupuesto guía.",
	"Coordinamos ajustes, documentación técnica y seguimiento de obra.",
];
</script>

<template>
	<section class="section" id="servicios" aria-labelledby="services-title">
		<div class="container">
			<div class="section-heading">
				<p class="eyebrow">Especialidades</p>
				<h2 id="services-title">Diseño arquitectónico con criterio técnico y humano</h2>
			</div>

			<div class="service-grid">
				<article v-for="service in services" :key="service.title" class="service-card">
					<h3>{{ service.title }}</h3>
					<p>{{ service.text }}</p>
				</article>
			</div>
		</div>
	</section>

	<section class="section process-band" id="proceso" aria-labelledby="process-title">
		<div class="container process-grid">
			<div>
				<p class="eyebrow">Proceso</p>
				<h2 id="process-title">Un proceso ordenado desde la idea hasta la obra</h2>
			</div>

			<ol class="process-list">
				<li v-for="step in steps" :key="step">{{ step }}</li>
			</ol>
		</div>
	</section>
</template>

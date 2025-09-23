<script lang="ts" setup>
useSeoMeta({
	title: 'Kishindo',
	description: 'Centro de desarrollo integral: Karate, Kendo, Reiki y Flores de Bach.'

})
const disciplines = [
	{
		name: 'Karate',
		bgColor: 'bg-blue',
		description: 'Esta es una descripción de prueba que explica brevemente que puede encontrar el usuario en la práctica de esta disciplina'
	},
	{
		name: 'Kendo',
		bgColor: 'bg-dark',
		description: 'Esta es una descripción de prueba que explica brevemente que puede encontrar el usuario en la práctica de esta disciplina'
	},
	{
		name: 'Reiki',
		bgColor: 'bg-pink',
		description: 'Esta es una descripción de prueba que explica brevemente que puede encontrar el usuario en la práctica de esta disciplina'
	}
]
</script>

<template>
	<div class="relative font-asimovian">
		<!-- Main -->

		<div class="relative h-100dvh pt-50px">
			<!-- Header -->
			<div class="fixed top-0 z-2 h-30px w-full flex items-center justify-between bg-dark/80">
				<div class="h-20px w-150px rounded bg-white/25 p-1" />
				<div class="h-20px w-150px rounded bg-white/25 p-1" />
			</div>
			<div class="relative z-1 h-full flex flex-col justify-between p-5">
				<!-- Logotype -->
				<div class="h-20vh flex items-center justify-start gap-x-6 py-5">
					<img src="~/assets/logos/kishindo.avif" alt="Logo Kishindo" class="h-full">
					<hgroup class="h-auto text-center text-white text-shadow-xl">
						<h1 class="text-8vw">
							KISHINDO
						</h1>
						<p class="text-4vw">
							Centro de desarrollo integral
						</p>
					</hgroup>
				</div>

				<div class="h-auto rounded-1 p-5 text-white backdrop-blur-1px">
					<p class="text-center">
						<span class="text-18px text-shadow-xl">Desarrolla tu mente, cuerpo y espíritu.</span> <br><br> <i>Descubre tus límites en un espacio seguro guiado
							por maestros que le han dedicado su vida a las artes marciales y la medicina alternativa.</i>
					</p>
				</div>
				<!-- Index -->
				<div class="pb-5">
					<div class="grid grid-cols-3 text-center text-white">
						<template v-for="discipline in disciplines" :key="`title-${discipline.name}`">
							<div class="flex flex-col items-center gap-y-2">
								<div class="h-80px w-80px rounded-full bg-dark" />
								<h2>
									{{ discipline.name }}
								</h2>
							</div>
						</template>
					</div>
				</div>
			</div>

			<img src="~/assets/img/bg_01.avif" alt="Acantilado en playa de Okinawa" class="absolute top-0 h-full lt-lg:(object-cover object-top)">
		</div>

		<main>
			<div>
				<template v-for="discipline in disciplines" :key="`main-${discipline.name}`">
					<section class="h-500px" :class="[discipline.bgColor]">
						<h2 :id="discipline.name">
							{{ discipline.name }}
						</h2>
					</section>
				</template>
			</div>
		</main>
		<footer class="h-300px bg-dark">
			<!-- Logos and contact -->
			<div />

			<!-- Map and link -->
		</footer>
	</div>
	</footer>
	</div>
</template>

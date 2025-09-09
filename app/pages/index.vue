<script lang="ts" setup>
useSeoMeta({
	title: 'Kishindo',
	description: 'Centro de desarrollo integral: Karate, Kendo, Reiki y Flores de Bach.'

})
const disciplines = [
	{
		name: 'Karate',
		description: ''
	}
]
</script>

<template>
	<div class="relative">
		<!-- Main -->

		<div class="p relative h-100dvh">
			<div class="absolute top-0 h-full flex flex-col justify-between p-5">
				<!-- Header -->
				<div class="w-full flex justify-between">
					<div class="h-20px w-150px rounded bg-white/25 p-1" />
					<div class="h-20px w-150px rounded bg-white/25 p-1" />
				</div>
				<div class="my-auto text-white">
					<img src="~/assets/logos/kishindo.avif" alt="Logo Kishindo" class="mx-auto w-50%">
				</div>
				<div class="pb-5">
					<div class="font-asimovian mb-5 text-center text-white text-shadow-xl">
						<h1 class="text-42px">
							KISHINDO
						</h1>
						<p>Centro de desarrollo integral</p>
					</div>
					<div class="grid grid-cols-3 text-center text-white">
						<div class="flex flex-col items-center">
							<div class="h-80px w-80px rounded-full bg-dark" />
							<h2 class="mt-2">
								Karate
							</h2>
						</div>
						<div class="flex flex-col items-center">
							<div class="h-80px w-80px rounded-full bg-dark" />
							<h2 class="mt-2">
								Kendo
							</h2>
						</div>
						<div class="flex flex-col items-center">
							<div class="h-80px w-80px rounded-full bg-dark" />
							<h2 class="mt-2">
								Reiki
							</h2>
						</div>
					</div>
				</div>
			</div>
			<img src="~/assets/img/bg_01.avif" alt="Acantilado en playa de Okinawa" class="h-full lt-lg:(object-cover object-top)">
		</div>
		<div class="h-500px w-full" />
	</div>
</template>

<script lang="ts">
	import { onMount } from 'svelte';
	import Slide1 from '$lib/components/slides/Slide1.svelte';
	import Slide2 from '$lib/components/slides/Slide2.svelte';
	import Slide3 from '$lib/components/slides/Slide3.svelte';
	import Slide4 from '$lib/components/slides/Slide4.svelte';
	import Slide5 from '$lib/components/slides/Slide5.svelte';

	let currentSlide = $state(0);
	const totalSlides = 5;
	let showControls = $state(true);
	let hideTimeout: number;

	function nextSlide() {
		if (currentSlide < totalSlides - 1) currentSlide++;
	}

	function prevSlide() {
		if (currentSlide > 0) currentSlide--;
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'ArrowRight' || event.key === 'ArrowDown' || event.key === ' ') {
			nextSlide();
		} else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
			prevSlide();
		}
	}

	function resetHideTimeout() {
		if (!showControls) showControls = true;
		clearTimeout(hideTimeout);
		hideTimeout = window.setTimeout(() => {
			showControls = false;
		}, 3000);
	}

	onMount(() => {
		window.addEventListener('keydown', handleKeydown);
		window.addEventListener('mousemove', resetHideTimeout);
		// Initially hide cursor after a short delay
		hideTimeout = window.setTimeout(() => {
			showControls = false;
		}, 3000);

		return () => {
			window.removeEventListener('keydown', handleKeydown);
			window.removeEventListener('mousemove', resetHideTimeout);
			clearTimeout(hideTimeout);
		};
	});
</script>

<svelte:head>
	<title>든든 (Dundeun) | LikeLion Ideathon Presentation</title>
</svelte:head>

<main class="min-h-screen bg-zinc-950 selection:bg-orange-500/30 {showControls ? '' : 'no-cursor'}">
	<Slide1 active={currentSlide === 0} />
	<Slide2 active={currentSlide === 1} />
	<Slide3 active={currentSlide === 2} />
	<Slide4 active={currentSlide === 3} />
	<Slide5 active={currentSlide === 4} />

	<!-- Navigation Controls (Fades out when inactive) -->
	<div
		class="fixed right-8 bottom-8 z-50 flex items-center gap-4 transition-opacity duration-700 {showControls
			? 'opacity-100'
			: 'opacity-0'}"
	>
		<div
			class="mr-4 flex items-center gap-2 rounded-full border border-white/5 bg-zinc-900/30 px-4 py-2 font-mono text-xs text-zinc-500 backdrop-blur-md"
		>
			<span class="font-bold text-blue-400">{currentSlide + 1}</span>
			<span class="opacity-30">/</span>
			<span>{totalSlides}</span>
		</div>

		<button
			onclick={prevSlide}
			disabled={currentSlide === 0}
			class="rounded-full border border-white/5 bg-zinc-900/30 p-2 text-zinc-400 backdrop-blur-md transition-all hover:text-white disabled:opacity-0"
			aria-label="Previous slide"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="20"
				height="20"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"><path d="m15 18-6-6 6-6" /></svg
			>
		</button>

		<button
			onclick={nextSlide}
			disabled={currentSlide === totalSlides - 1}
			class="rounded-full border border-white/5 bg-zinc-900/30 p-2 text-zinc-400 backdrop-blur-md transition-all hover:text-white disabled:opacity-0"
			aria-label="Next slide"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="20"
				height="20"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"><path d="m9 18 6-6-6-6" /></svg
			>
		</button>
	</div>

	<!-- Progress Bar -->
	<div class="fixed top-0 right-0 left-0 z-50 h-0.5 bg-zinc-900/50">
		<div
			class="h-full bg-orange-600/50 transition-all duration-700 ease-in-out"
			style="width: {((currentSlide + 1) / totalSlides) * 100}%"
		></div>
	</div>
</main>

<style>
	:global(body) {
		background-color: #09090b;
		margin: 0;
		overflow: hidden;
	}

	.no-cursor {
		cursor: none;
	}

	.no-cursor * {
		cursor: none !important;
	}
</style>

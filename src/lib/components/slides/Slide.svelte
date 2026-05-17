<script lang="ts">
	import { fade, fly } from 'svelte/transition';

	let { children, active = false } = $props();
</script>

{#if active}
	<div
		class="fixed inset-0 flex flex-col items-center justify-center overflow-hidden bg-[#09090b] p-12 text-white"
		in:fade={{ duration: 600 }}
		out:fade={{ duration: 400 }}
	>
		<!-- Global LikeLion Background Pattern -->
		<div
			class="absolute inset-0 -z-20 opacity-[0.03]"
			style="background-image: linear-gradient(#f97316 1px, transparent 1px), linear-gradient(90deg, #f97316 1px, transparent 1px); background-size: 80px 80px;"
		></div>

		<!-- Subtle Animated Background Blobs -->
		<div class="absolute inset-0 -z-15 overflow-hidden">
			<div
				class="animate-blob absolute -top-24 -left-24 h-96 w-96 rounded-full bg-orange-600/10 blur-[100px] transition-all"
			></div>
			<div
				class="animate-blob animation-delay-2000 absolute -bottom-24 -right-24 h-[500px] w-[500px] rounded-full bg-amber-600/10 blur-[120px] transition-all"
			></div>
			<div
				class="animate-blob animation-delay-4000 absolute top-1/2 left-1/3 h-64 w-64 rounded-full bg-orange-500/5 blur-[80px] transition-all"
			></div>
		</div>

		<div
			class="absolute inset-0 -z-10 bg-gradient-to-tr from-orange-500/[0.03] via-transparent to-transparent"
		></div>

		<div class="relative flex h-full w-full max-w-6xl flex-col items-center justify-center">
			{@render children()}
		</div>

		<!-- Consistent Brand Header -->
		<div class="absolute top-10 left-10 flex items-center gap-4 opacity-30">
			<div class="h-1 w-16 rounded-full bg-orange-500"></div>
			<span class="text-[11px] font-black tracking-[0.5em] text-orange-500 uppercase"
				>LikeLion 14th</span
			>
		</div>

		<div class="absolute top-10 right-10 flex items-center gap-3 opacity-30">
			<span class="font-mono text-[11px] tracking-tighter text-zinc-500">YIT | Team. 몬난이들</span>
		</div>
	</div>
{/if}

<style>
	:global(.animate-blob) {
		animation: blob 7s infinite;
	}
	:global(.animation-delay-2000) {
		animation-delay: 2s;
	}
	:global(.animation-delay-4000) {
		animation-delay: 4s;
	}

	@keyframes blob {
		0% {
			transform: translate(0px, 0px) scale(1);
		}
		33% {
			transform: translate(30px, -50px) scale(1.1);
		}
		66% {
			transform: translate(-20px, 20px) scale(0.9);
		}
		100% {
			transform: translate(0px, 0px) scale(1);
		}
	}
</style>

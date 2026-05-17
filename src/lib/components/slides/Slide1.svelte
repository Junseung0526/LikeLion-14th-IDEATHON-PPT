<script lang="ts">
	import Slide from './Slide.svelte';
	import { fly, fade } from 'svelte/transition';

	let { active = false } = $props();
</script>

<Slide {active}>
	<div class="relative z-10 flex w-full flex-col items-center space-y-12 text-center">
		<div in:fly={{ y: 20, duration: 800, delay: 200 }} class="space-y-6">
			<div
				class="inline-flex items-center gap-3 rounded-full border border-orange-500/20 bg-orange-500/10 px-6 py-1.5 text-[10px] font-bold tracking-widest text-orange-400 uppercase shadow-[0_0_20px_rgba(249,115,22,0.1)]"
			>
				LikeLion Ideathon 2026
			</div>
			<h1
				class="bg-gradient-to-b from-white via-white to-zinc-600 bg-clip-text pb-2 text-7xl font-black tracking-tighter text-transparent md:text-8xl"
			>
				Dundeun
			</h1>
		</div>

		<div
			in:fly={{ y: 15, duration: 800, delay: 500 }}
			class="w-full max-w-2xl border-t border-white/10 pt-10"
		>
			<p class="text-xl leading-snug font-light tracking-tight text-zinc-400 md:text-3xl">
				"기술의 진보가 누군가에겐 <br />
				<span class="font-medium text-white">거대한 벽이 되는 모순</span>을 해결합니다"
			</p>
			<p class="mt-4 text-lg font-bold tracking-wide text-orange-500/90 italic">
				곁에서 챙겨주는 가장 따뜻한 AI 복지 비서
			</p>
		</div>

		<!-- Dynamic Lion Spirit SVG (Reduced scale) -->
		<div in:fade={{ duration: 1500, delay: 800 }} class="relative h-24 w-full max-w-lg">
			<svg viewBox="0 0 400 100" class="h-full w-full overflow-visible opacity-60">
				<defs>
					<linearGradient id="lionGrad" x1="0%" y1="0%" x2="100%" y2="0%">
						<stop offset="0%" style="stop-color:#f97316;stop-opacity:0" />
						<stop offset="50%" style="stop-color:#f97316;stop-opacity:1" />
						<stop offset="100%" style="stop-color:#f97316;stop-opacity:0" />
					</linearGradient>
				</defs>
				<path fill="none" stroke="url(#lionGrad)" stroke-width="2" class="animate-wave">
					<animate
						attributeName="d"
						dur="8s"
						repeatCount="indefinite"
						values="
                            M0,50 Q50,20 100,50 T200,50 T300,50 T400,50;
                            M0,50 Q50,80 100,50 T200,50 T300,50 T400,50;
                            M0,50 Q50,20 100,50 T200,50 T300,50 T400,50
                        "
					/>
				</path>
				<g transform="translate(200, 50)">
					<circle r="3" fill="#f97316" class="animate-pulse shadow-[0_0_20px_rgba(249,115,22,1)]" />
					<circle r="8" fill="none" stroke="#f97316" stroke-width="0.5">
						<animate attributeName="r" from="4" to="40" dur="5s" repeatCount="indefinite" />
						<animate attributeName="opacity" from="0.6" to="0" dur="5s" repeatCount="indefinite" />
					</circle>
				</g>
			</svg>
		</div>
	</div>
</Slide>

<style>
	.animate-wave {
		stroke-dasharray: 1000;
		stroke-dashoffset: 1000;
		animation: dash 15s linear infinite;
	}
	@keyframes dash {
		to {
			stroke-dashoffset: 0;
		}
	}
</style>

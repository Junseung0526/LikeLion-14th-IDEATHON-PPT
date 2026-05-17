<script lang="ts">
	import Slide from './Slide.svelte';
	import { fly, fade } from 'svelte/transition';

	let { active = false } = $props();
</script>

<Slide {active}>
	<div class="grid w-full max-w-5xl items-center gap-16 lg:grid-cols-2">
		<div in:fly={{ x: -30, duration: 800 }} class="space-y-10">
			<div class="space-y-4">
				<div class="inline-flex items-center gap-2 text-orange-500">
					<div class="h-1.5 w-1.5 animate-pulse rounded-full bg-orange-500"></div>
					<span class="text-[10px] font-black tracking-[0.3em] text-orange-500/80 uppercase"
						>The Pain Point</span
					>
				</div>
				<h1 class="text-4xl leading-tight font-black tracking-tight text-white md:text-5xl">
					정보가 권력이 되고, <br />
					<span class="text-zinc-600">절차가 장벽이 된 현실</span>
				</h1>
			</div>

			<div class="grid gap-5">
				<div
					class="group relative overflow-hidden rounded-2xl border border-white/5 bg-white/[0.01] p-8 transition-all hover:border-orange-500/10 hover:bg-white/[0.03]"
				>
					<div class="flex items-start gap-6">
						<div
							class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-zinc-900 text-xl text-orange-500/80 shadow-inner"
						>
							🧩
						</div>
						<div class="space-y-1.5">
							<h3 class="text-lg font-bold text-zinc-200 italic">미로 같은 신청 단계</h3>
							<p class="text-sm leading-relaxed font-light text-zinc-500">
								본인 인증부터 수십 개의 체크박스까지, <br />
								디지털 네이티브조차 헷갈리는 복잡한 UX
							</p>
						</div>
					</div>
				</div>

				<div
					class="group relative overflow-hidden rounded-2xl border border-white/5 bg-white/[0.01] p-8 transition-all hover:border-orange-500/10 hover:bg-white/[0.03]"
				>
					<div class="flex items-start gap-6">
						<div
							class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-zinc-900 text-xl text-zinc-500 shadow-inner"
						>
							📄
						</div>
						<div class="space-y-1.5">
							<h3 class="text-lg font-bold text-zinc-200 italic">무너진 신청률</h3>
							<p class="text-sm leading-relaxed font-light text-zinc-500">
								조회 후 실제 신청까지 도달하는 비율 단 <span class="font-black text-orange-500"
									>10%</span
								> <br />
								나머지 90%는 복잡함 앞에서 복지를 포기합니다.
							</p>
						</div>
					</div>
				</div>
			</div>
		</div>

		<div class="relative flex justify-center" in:fade={{ duration: 1000, delay: 400 }}>
			<div class="relative h-[450px] w-full max-w-[450px] md:h-[500px] md:max-w-[500px]">
				<!-- Simplified Minimal Broken Flow SVG -->
				<svg viewBox="0 0 200 200" class="h-full w-full opacity-60">
					<defs>
						<linearGradient id="lineGrad" x1="0%" y1="0%" x2="100%" y2="0%">
							<stop offset="0%" stop-color="#f97316" stop-opacity="0" />
							<stop offset="50%" stop-color="#f97316" stop-opacity="1" />
							<stop offset="100%" stop-color="#f97316" stop-opacity="0" />
						</linearGradient>
					</defs>

					<!-- Central Broken Line -->
					<g class="translate-y-[-10px]">
						<path
							d="M20,100 L80,100"
							stroke="#f97316"
							stroke-width="2"
							stroke-linecap="round"
							class="animate-pulse"
						/>
						<path
							d="M120,100 L180,100"
							stroke="#3f3f46"
							stroke-width="2"
							stroke-linecap="round"
							stroke-dasharray="4 4"
						/>
						<!-- Gap Marker -->
						<circle cx="100" cy="100" r="15" fill="none" stroke="#ef4444" stroke-width="0.5" stroke-dasharray="2 2" class="animate-spin-slow" />
						<text x="100" y="105" text-anchor="middle" fill="#ef4444" font-size="12" font-weight="bold" class="animate-pulse">!</text>
					</g>

					<!-- Supporting Decorative Lines -->
					<path d="M40,140 L160,140" stroke="white" stroke-width="0.2" opacity="0.2" />
					<path d="M40,150 L140,150" stroke="white" stroke-width="0.2" opacity="0.1" />
				</svg>

				<div class="absolute inset-0 flex flex-col items-center justify-center">
					<div
						class="rounded-3xl border border-orange-500/10 bg-zinc-950/40 p-12 shadow-2xl backdrop-blur-xl transition-all hover:border-orange-500/30"
					>
						<div class="text-center">
							<div class="text-6xl leading-none font-black text-white">90%</div>
							<div class="mt-2 font-mono text-[10px] tracking-[0.4em] text-orange-500/60 uppercase">
								Abandonment
							</div>
						</div>
					</div>
					<div class="mt-8 text-center opacity-40">
						<p class="font-mono text-[9px] tracking-widest text-zinc-500 uppercase">
							Source: 2024 Social Welfare Digital Gap Report
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</Slide>

<style>
	@keyframes barrier {
		0%,
		100% {
			transform: translate(0, 0);
		}
		50% {
			transform: translate(5px, -5px);
		}
	}
	:global(.animate-spin-slow) {
		animation: spin 15s linear infinite;
	}
</style>

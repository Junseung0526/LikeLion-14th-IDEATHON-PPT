<script lang="ts">
	import Slide from './Slide.svelte';
	import { fly, fade } from 'svelte/transition';

	let { active = false } = $props();

	const steps = [
		{ title: 'Voice UI (STT)', desc: '사투리, 떨리는 음성까지 정확하게 파악', icon: '🎤' },
		{ title: 'RAG 기반 팩트 매칭', desc: '할루시네이션 방지 LLM 기반 법규 대조', icon: '🔍' },
		{ title: '공공 마이데이터 연동', desc: 'API 연동을 통한 서류 자동 조회 및 생성', icon: '📄' },
		{ title: '원클릭 자동 신청', desc: '서류 파싱 및 자동 행정 처리 자동화', icon: '🛡️' }
	];
</script>

<Slide {active}>
	<div class="w-full max-w-5xl space-y-16">
		<div class="text-center" in:fade={{ duration: 800 }}>
			<h2 class="mb-4 text-sm font-bold tracking-[0.4em] text-orange-500/80 uppercase">
				Architecture
			</h2>
			<h1 class="text-4xl font-black tracking-tight text-white italic md:text-5xl">
				거짓말하지 않는 <span class="text-orange-500">기술의 신뢰</span>
			</h1>
		</div>

		<div class="relative">
			<div
				class="absolute top-1/2 right-0 left-0 hidden -translate-y-1/2 px-16 opacity-20 lg:block"
			>
				<svg viewBox="0 0 800 100" class="h-32 w-full overflow-visible">
					<defs>
						<linearGradient id="flowGrad" x1="0%" y1="0%" x2="100%" y2="0%">
							<stop offset="0%" stop-color="#f97316" stop-opacity="0" />
							<stop offset="50%" stop-color="#f97316" stop-opacity="1" />
							<stop offset="100%" stop-color="#f97316" stop-opacity="0" />
						</linearGradient>
					</defs>
					<path
						d="M0,50 C200,50 200,20 400,20 C600,20 600,80 800,80"
						fill="none"
						stroke="white"
						stroke-width="0.5"
						stroke-dasharray="4 4"
					/>
					<circle r="3" fill="url(#flowGrad)">
						<animateMotion
							dur="4s"
							repeatCount="indefinite"
							path="M0,50 C200,50 200,20 400,20 C600,20 600,80 800,80"
						/>
					</circle>
				</svg>
			</div>

			<div class="relative z-10 grid gap-6 md:grid-cols-2 lg:grid-cols-4">
				{#each steps as step, i}
					<div
						class="group relative overflow-hidden rounded-[2rem] border border-white/5 bg-zinc-900/40 p-8 transition-all hover:border-orange-500/30 hover:bg-zinc-900/70"
						in:fly={{ y: 20, duration: 800, delay: i * 150 }}
					>
						<div
							class="absolute -top-4 -right-4 text-7xl opacity-[0.02] transition-transform group-hover:scale-110 group-hover:opacity-[0.05]"
						>
							{step.icon}
						</div>
						<div class="relative space-y-6">
							<div
								class="flex h-14 w-14 items-center justify-center rounded-[1rem] bg-orange-500/10 text-2xl shadow-inner transition-colors group-hover:bg-orange-500/20"
							>
								{step.icon}
							</div>
							<div class="space-y-3">
								<h3 class="text-lg font-bold tracking-tight text-zinc-100">{step.title}</h3>
								<p class="text-xs leading-relaxed font-light text-zinc-500">{step.desc}</p>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>

		<div
			in:fade={{ duration: 800, delay: 800 }}
			class="flex flex-wrap justify-center gap-12 border-t border-white/5 pt-10"
		>
			<div class="group flex items-center gap-3">
				<div
					class="h-1 w-1 animate-pulse rounded-full bg-orange-500 shadow-[0_0_10px_rgba(249,115,22,0.6)]"
				></div>
				<span class="font-mono text-[9px] font-black tracking-[0.3em] text-zinc-600 uppercase"
					>Hallucination Free</span
				>
			</div>
			<div class="group flex items-center gap-3">
				<div
					class="h-1 w-1 animate-pulse rounded-full bg-orange-500 shadow-[0_0_10px_rgba(249,115,22,0.6)]"
				></div>
				<span class="font-mono text-[9px] font-black tracking-[0.3em] text-zinc-600 uppercase"
					>Gov MyData Sync</span
				>
			</div>
		</div>
	</div>
</Slide>

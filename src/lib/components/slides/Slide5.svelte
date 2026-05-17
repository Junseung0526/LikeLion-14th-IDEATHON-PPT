<script lang="ts">
	import Slide from './Slide.svelte';
	import { fly, fade } from 'svelte/transition';

	let { active = false } = $props();
</script>

<Slide {active}>
	<!-- Background Decoration -->
	<div class="absolute inset-0 -z-10 overflow-hidden">
		<div
			class="absolute top-1/2 left-1/2 h-[60%] w-[60%] -translate-x-1/2 -translate-y-1/2 animate-pulse rounded-full bg-orange-600/[0.03] blur-[150px]"
		></div>
	</div>

	<div class="mx-auto max-w-4xl space-y-12 text-center">
		<div in:fade={{ duration: 1500 }}>
			<h1 class="mb-6 text-4xl leading-tight font-black tracking-tight text-white md:text-6xl">
				기술의 속도보다,<br />
				<span
					class="bg-gradient-to-r from-orange-400 to-amber-500 bg-clip-text px-2 text-4xl font-bold text-transparent md:text-6xl"
					>복지의 방향</span
				>을 맞추는 AI
			</h1>
		</div>

		<div in:fly={{ y: 20, duration: 1000, delay: 600 }} class="space-y-8">
			<div class="mx-auto max-w-2xl space-y-5">
				<p class="text-lg leading-relaxed font-light text-zinc-400 md:text-xl">
					"기술이 발전해서 세상이 좋아졌다는데, <br />
					왜 누군가는 정부가 주는 당연한 권리조차 <br />
					몰라서 누리지 못하고 있을까요?"
				</p>
				<p class="text-xl font-bold text-white md:text-2xl">
					우리는 <span class="text-orange-500">기술의 소외를 막는 AI</span>를 만듭니다.
				</p>
			</div>

			<div class="mt-16 grid gap-10 border-t border-white/5 pt-12 md:grid-cols-2">
				<div class="space-y-3 text-left opacity-60">
					<p class="font-mono text-[9px] tracking-[0.3em] text-zinc-500 uppercase">
						Team Information
					</p>
					<div class="space-y-0.5">
						<p class="text-[11px] font-medium text-zinc-400">
							멋쟁이사자처럼 14기 | 연암공과대학교 YIT
						</p>
						<p class="text-xl font-black tracking-tighter text-orange-500 uppercase">
							Team. 몬난이들
						</p>
					</div>
					<p class="text-[10px] text-zinc-600 italic">2026 LikeLion Ideathon | Dundeun</p>
				</div>

				<div class="space-y-3 text-right opacity-60">
					<p class="font-mono text-[9px] tracking-[0.3em] text-zinc-500 uppercase">
						Project Copyright
					</p>
					<div class="space-y-0.5">
						<h2
							class="bg-gradient-to-r from-orange-500 to-amber-400 bg-clip-text text-lg font-black text-transparent"
						>
							Dundeun (든든)
						</h2>
						<p class="font-mono text-[9px] text-zinc-700">
							© 2026 Team Monnanideul. All rights reserved.
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</Slide>

<style>
	@keyframes shimmer {
		0% {
			background-position: 0% center;
		}
		100% {
			background-position: 200% center;
		}
	}
</style>

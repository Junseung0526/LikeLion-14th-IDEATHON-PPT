<script lang="ts">
	import Slide from './Slide.svelte';
	import { fly, fade, scale } from 'svelte/transition';

	let { active = false } = $props();

	let step = $state(0); // 0: Idle, 1: Listening, 2: Matching, 3: Completed

	function startSimulation() {
		step = 1;
		setTimeout(() => (step = 2), 3000);
		setTimeout(() => (step = 3), 6000);
		setTimeout(() => (step = 0), 10000);
	}

	$effect(() => {
		if (active && step === 0) {
			const timer = setTimeout(startSimulation, 2000);
			return () => clearTimeout(timer);
		}
	});
</script>

<Slide {active}>
	<div class="grid w-full max-w-5xl items-center gap-16 lg:grid-cols-2">
		<div class="space-y-16 py-8" in:fly={{ x: -30, duration: 800 }}>
			<div class="space-y-6">
				<div class="inline-flex items-center gap-2 text-orange-500/80">
					<div class="h-1.5 w-1.5 animate-pulse rounded-full bg-orange-500"></div>
					<span class="text-[10px] font-black tracking-[0.3em] uppercase">The Solution</span>
				</div>
				<h1 class="text-5xl leading-[1.1] font-black tracking-tight text-white md:text-6xl">
					당신의 목소리가 <br />
					<span class="text-orange-500 italic">열쇠가 되는 순간</span>
				</h1>
			</div>

			<div class="space-y-10">
				<div
					class="relative overflow-hidden rounded-[2.5rem] border border-white/10 bg-gradient-to-br from-orange-500/10 to-amber-500/10 p-10 shadow-xl backdrop-blur-sm"
				>
					<div class="mb-6 flex items-center gap-3">
						<div
							class="flex h-10 w-10 items-center justify-center rounded-full bg-orange-500 text-lg shadow-lg"
						>
							👵
						</div>
						<div class="flex flex-col">
							<span class="text-[10px] font-black tracking-widest text-zinc-400 uppercase"
								>User's Request</span
							>
							<span class="text-[8px] font-mono text-zinc-600">Audio Input Stream: Active</span>
						</div>
					</div>
					<p class="text-3xl leading-relaxed font-light text-zinc-200 italic">
						"나 입원했는데, <br /> 받을 수 있는 돈 있어?"
					</p>
					<div class="absolute -right-4 -bottom-4 opacity-[0.05]">
						<svg
							xmlns="http://www.w3.org/2000/svg"
							width="160"
							height="160"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="1"
							><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z" /><path
								d="M19 10v2a7 7 0 0 1-14 0v-2"
							/><line x1="12" x2="12" y1="19" y2="22" /></svg
						>
					</div>
				</div>
				<div class="space-y-4">
					<p class="text-xl leading-relaxed font-light text-zinc-400">
						카카오톡 음성 메시지처럼 말하면 끝. <br />
						자동 매칭부터 신청 대행까지, <br />
						<span class="font-bold text-white italic">든든 (Dundeun)하게</span> 챙겨드립니다.
					</p>
					<div class="flex items-center gap-4 opacity-40">
						<div class="flex -space-x-2">
							<div class="h-6 w-6 rounded-full border-2 border-zinc-950 bg-zinc-800"></div>
							<div class="h-6 w-6 rounded-full border-2 border-zinc-950 bg-zinc-700"></div>
							<div class="h-6 w-6 rounded-full border-2 border-zinc-950 bg-zinc-600"></div>
						</div>
						<span class="text-[10px] font-medium text-zinc-500">8.2k+ users already supported</span>
					</div>
				</div>
			</div>
		</div>

		<div class="flex justify-center" in:scale={{ duration: 1200, start: 0.95, delay: 400 }}>
			<div class="relative">
				<div class="absolute inset-0 animate-pulse bg-orange-500/15 blur-[100px]"></div>

				<div
					class="relative h-[540px] w-[280px] overflow-hidden rounded-[3.5rem] border-[10px] border-zinc-800 bg-zinc-950 p-6 shadow-2xl ring-1 ring-white/10"
				>
					<div
						class="absolute top-0 left-1/2 h-6 w-32 -translate-x-1/2 rounded-b-[1.25rem] bg-zinc-800"
					></div>

					<div class="mt-8 flex h-full flex-col">
						<div class="mb-4 flex items-center justify-between">
							<div class="text-xl font-black tracking-tighter text-orange-500 italic">Dundeun</div>
							<div
								class="flex h-7 w-7 items-center justify-center rounded-full bg-zinc-800 text-[10px]"
							>
								👤
							</div>
						</div>

						<div class="relative flex flex-1 flex-col overflow-hidden">
							{#if step === 1}
								<div in:fade class="flex flex-1 flex-col items-center justify-center space-y-6">
									<div
										class="animate-pulse font-mono text-[9px] font-black tracking-[0.3em] text-zinc-500 uppercase"
									>
										Listening...
									</div>
									<div class="flex h-12 items-end gap-1.5">
										{#each [3, 8, 15, 12, 6, 10, 18, 14, 8, 5] as h}
											<div
												class="w-1.5 rounded-full bg-orange-500 shadow-[0_0_10px_rgba(249,115,22,0.4)]"
												style="height: {h *
													2}px; animation: wave-grow 0.5s ease-in-out infinite alternate"
											></div>
										{/each}
									</div>
									<p class="text-center text-[13px] leading-relaxed font-medium text-zinc-300 italic">
										"나 입원했는데 <br /> 받을 수 있는 돈 있어?"
									</p>
								</div>
							{:else if step === 2}
								<div in:fade class="flex-1 space-y-6 pt-10">
									<div class="space-y-3">
										<div class="h-2 w-1/3 animate-pulse rounded-full bg-zinc-800"></div>
										<div class="h-2 w-2/3 animate-pulse rounded-full bg-zinc-800"></div>
									</div>

									<div
										class="space-y-5 rounded-[1.5rem] border border-orange-500/30 bg-orange-500/5 p-5 shadow-inner"
									>
										<div class="flex items-center justify-between">
											<span class="text-[10px] font-black tracking-widest text-orange-400 uppercase"
												>Fact Checking</span
											>
											<span class="animate-pulse font-mono text-[9px] text-orange-500"
												>98% Match</span
											>
										</div>
										<div class="h-1 w-full overflow-hidden rounded-full bg-zinc-800">
											<div class="h-full w-2/3 animate-[progress_2s_infinite] bg-orange-500"></div>
										</div>
										<p class="text-[10px] font-medium text-zinc-400 italic">
											공공 마이데이터 실시간 연동 중...
										</p>
										<div class="mt-2 flex items-center gap-1.5 opacity-30">
											<div class="h-1 w-1 rounded-full bg-blue-400"></div>
											<span class="font-mono text-[7px] text-zinc-500 uppercase"
												>Connected: Gov.MyData.API_v2</span
											>
										</div>
									</div>
								</div>
							{:else if step === 3}
								<div in:fly={{ y: 15 }} class="flex flex-1 flex-col space-y-4 text-center">
									<div
										class="mx-auto mb-1 flex h-14 w-14 items-center justify-center rounded-full border border-green-500/30 bg-green-500/20 shadow-[0_0_20px_rgba(34,197,94,0.15)]"
									>
										<svg
											xmlns="http://www.w3.org/2000/svg"
											width="28"
											height="28"
											viewBox="0 0 24 24"
											fill="none"
											stroke="#22c55e"
											stroke-width="3"
											stroke-linecap="round"
											stroke-linejoin="round"><polyline points="20 6 9 17 4 12" /></svg
										>
									</div>
									<h3 class="text-base font-black text-white">맞춤 혜택 발견!</h3>

									<div
										class="rounded-[1.5rem] border border-white/5 bg-zinc-900 p-4 text-left shadow-xl"
									>
										<div class="mb-1 text-[8px] font-black tracking-widest text-zinc-600 uppercase">
											지원 대상
										</div>
										<p class="mb-2 text-sm leading-tight font-black text-white">
											긴급복지 의료지원비
										</p>
										<div class="flex items-center justify-between border-t border-white/5 pt-2">
											<span class="text-[9px] font-bold text-zinc-500">예상 지원금</span>
											<span class="text-base font-black tracking-tight text-orange-500"
												>최대 300만원</span
											>
										</div>
									</div>

									<button
										class="w-full rounded-xl bg-orange-600 py-3 text-xs font-black tracking-[0.2em] text-white uppercase shadow-xl transition-transform active:scale-95"
										>원클릭 신청하기</button
									>
								</div>
							{:else}
								<div in:fade class="flex flex-1 flex-col items-center justify-center space-y-6">
									<div
										class="relative flex h-24 w-24 items-center justify-center rounded-full border border-white/5 bg-zinc-900/50"
									>
										<div
											class="absolute inset-0 animate-ping rounded-full border border-orange-500/10"
										></div>
										<svg
											xmlns="http://www.w3.org/2000/svg"
											width="40"
											height="40"
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="1"
											stroke-linecap="round"
											stroke-linejoin="round"
											class="text-zinc-700 opacity-50"
											><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z" /><path
												d="M19 10v2a7 7 0 0 1-14 0v-2"
											/><line x1="12" x2="12" y1="19" y2="22" /></svg
										>
									</div>
									<p
										class="font-mono text-[9px] font-black tracking-[0.4em] text-zinc-600 uppercase"
									>
										Tap to start
									</p>
								</div>
							{/if}
						</div>

						<div class="mt-auto flex flex-col items-center py-6">
							<button
								onclick={startSimulation}
								aria-label="Start Voice Assistant"
								class="flex h-16 w-16 items-center justify-center rounded-full border-[4px] border-white/10 bg-orange-500 shadow-xl transition-all hover:scale-105 active:scale-95 {step ===
								1
									? 'animate-pulse'
									: ''}"
							>
								<svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="30"
									viewBox="0 0 24 24"
									fill="none"
									stroke="white"
									stroke-width="2.5"
									><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z" /><path
										d="M19 10v2a7 7 0 0 1-14 0v-2"
									/><line x1="12" x2="12" y1="19" y2="22" /></svg
								>
							</button>
						</div>
					</div>

				</div>
			</div>
		</div>
	</div>
</Slide>

<style>
	@keyframes wave-grow {
		from {
			height: 10px;
			opacity: 0.5;
		}
		to {
			height: 50px;
			opacity: 1;
		}
	}
	@keyframes progress {
		0% {
			transform: translateX(-100%);
		}
		100% {
			transform: translateX(250%);
		}
	}
</style>

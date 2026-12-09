<script lang="ts">
	import { ArrowRight, CircleCheck } from '@lucide/svelte';
	import { fly } from 'svelte/transition';

	let animationState = $state(false);

	$effect(() => {
		animationState = true;
	});
</script>

<div
	class="hide-scrollbar flex h-full flex-1 items-start justify-center overflow-y-auto bg-cover bg-center bg-no-repeat text-center text-neutral-600 md:items-center md:justify-center md:pb-0"
>
	{#if animationState}
		<div
			in:fly={{ y: 20, duration: 800 }}
			id="myDiv"
			class="flex h-max w-full shrink-0 flex-col items-center justify-start p-5 md:w-140 md:justify-center lg:items-center"
		>
			<!-- logo  -->
			<div class="mb-5 flex h-auto w-full flex-col text-center">
				<div>
					<div class="text-2xl font-semibold text-slate-950 dark:text-zinc-200">@apranthilaka</div>
				</div>
				<div class="text-lg text-slate-950 italic dark:text-orange-600">
					Product Designer & Developer [UI/UX]
				</div>
			</div>
			<!-- logo  -->

			<!-- Intro  -->
			<div class="mb-8 w-full">
				<div class=" text-lg text-slate-950 dark:text-zinc-300">
					Hey, I'm Aravinda. I design and develop digital products people actually enjoy using.
					Currently available for remote full-time roles and contract collaborations with companies
					and startups.
				</div>
			</div>
			<!-- Intro  -->

			<!-- projects  -->
			<!-- <div class=" flex w-full flex-col items-start justify-start">
				{#each quickWins as win (win.projectName)}
					<div
						class="flex h-10 w-full flex-row items-center justify-between border-b border-slate-300 dark:border-b-zinc-900 dark:text-zinc-400"
					>
						<div class="flex flex-row items-center gap-2 text-sm">
							<div>
								{win.projectName}
							</div>
							{#if win.isProjectComplete}
								<span class="mt-1 text-green-700 dark:text-green-500">
									<CircleCheck size="14" />
								</span>
							{/if}
						</div>
						<div class="flex flex-row items-center gap-1">
							<a
								class="text-sm underline hover:font-medium hover:text-neutral-950 dark:text-orange-500 dark:hover:text-orange-500"
								target="_blank"
								href={win.figmaLink}
							>
								View Design
							</a>
						</div>
					</div>
				{/each}
			</div> -->
			<!-- projects  -->

			<!-- main links  -->
			<div
				class=" grid h-auto w-full grid-cols-[repeat(auto-fit,minmax(150px,1fr))] gap-2 md:grid-cols-[repeat(auto-fit,minmax(150px,1fr))]"
			>
				<a
					href="https://dribbble.com/aravinda"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center rounded-lg border border-slate-400 px-3 py-2 text-slate-950 hover:border-zinc-600 hover:font-semibold dark:border-zinc-600 dark:text-zinc-200 dark:hover:border-zinc-400 hover:dark:text-zinc-200"
				>
					Dribbble
				</a>
				<!-- <a
					href="https://x.com/apranthilaka"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center border border-neutral-300 px-3 py-2 text-sm hover:text-neutral-900 dark:border-zinc-800 dark:text-zinc-400 hover:dark:text-zinc-200"
				>
					Twitter/X
				</a> -->

				<a
					href="https://www.linkedin.com/in/aravindaprabath/"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center rounded-lg border border-slate-400 px-3 py-2 text-slate-950 hover:border-zinc-600 hover:font-semibold dark:border-zinc-600 dark:text-zinc-200 dark:hover:border-zinc-400 hover:dark:text-zinc-200"
				>
					LinkedIn
				</a>

				<!-- <a
					href="https://wa.me/94777499801"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center border border-neutral-200 px-3 py-2 text-sm hover:text-neutral-900 dark:border-zinc-800 dark:text-zinc-400 hover:dark:text-zinc-200"
				>
					Whatsapp
				</a> -->

				<!-- <a
					href="https://t.me/apranthilaka"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center border border-neutral-200 px-3 py-2 text-sm hover:text-neutral-900 dark:border-zinc-800 dark:text-zinc-400 hover:dark:text-zinc-200"
				>
					Telegram
				</a> -->
				<a
					href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center rounded-lg border border-slate-400 px-3 py-2 text-slate-950 hover:border-zinc-600 hover:font-semibold dark:border-zinc-600 dark:text-zinc-200 dark:hover:border-zinc-400 hover:dark:text-zinc-200"
				>
					Get in contact
				</a>

				<!-- <a
					href="https://components.apranthilaka.workers.dev/"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit w-full items-center justify-center border border-neutral-300 px-3 py-2 text-sm hover:text-neutral-900 dark:border-zinc-800 dark:text-zinc-400 hover:dark:text-zinc-200"
				>
					DevLab
				</a> -->

				<!-- <a
          href="https://github.com/apranthilaka"
          target="_blank"
          rel="noopener noreferrer"
          class="border border-white/30 rounded-sm hover:bg-black/10 hover:text-neutral-50 flex justify-center items-center h-fit px-3 py-2 w-full"
        >
          Github
        </a> -->
			</div>
			<!-- main links   -->

			<div class="mt-5 underline">
				<a target="_blank" href="https://casestudies.apranthilaka.workers.dev/">
					2027 Case Studies [Work In Progress]
				</a>
			</div>
		</div>
	{/if}
</div>

<style>
	/* .disableFigmaLink {
		cursor: not-allowed;
	}
	.disableDevLink {
		cursor: not-allowed;
	} */

	.hide-scrollbar {
		scrollbar-width: none; /* Firefox */
		-ms-overflow-style: none; /* old Edge/IE */
	}
	.hide-scrollbar::-webkit-scrollbar {
		display: none; /* Chrome, Safari, mobile browsers */
	}
</style>

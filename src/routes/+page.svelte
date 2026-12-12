<script lang="ts">
	import { fly } from 'svelte/transition';

	let animationState = $state(false);

	$effect(() => {
		animationState = true;
	});
</script>

<div
	class="hide-scrollbar flex h-full flex-1 items-start justify-center overflow-y-auto bg-cover bg-center bg-no-repeat text-center md:items-center md:justify-center md:pb-0"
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
					<div class="font-timelesssans text-xl font-semibold">Hey, I'm Aravinda</div>
				</div>
				<div class="  dark:text-orange-600">Product Designer & Developer [UI/UX]</div>
			</div>
			<!-- logo  -->

			<!-- Intro  -->
			<div class="mb-8 w-full">
				<div class="">
					I design and develop digital products people actually enjoy using. Currently available for
					remote full-time roles and contract collaborations with companies and startups.
				</div>
			</div>
			<!-- Intro  -->

			<!-- main links  -->
			<div
				class=" grid h-auto w-full grid-cols-[repeat(auto-fit,minmax(300px,1fr))] gap-3 md:grid-cols-[repeat(auto-fit,minmax(150px,1fr))]"
			>
				<a
					href="https://dribbble.com/aravinda"
					target="_blank"
					rel="noopener noreferrer"
					class="flex h-fit min-h-[36px] w-full items-center justify-center rounded-md border border-neutral-400 px-3 text-sm hover:border-neutral-600 hover:font-semibold dark:border-neutral-600 dark:hover:border-neutral-400 hover:dark:text-zinc-200"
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
					class="flex h-fit min-h-[36px] w-full items-center justify-center rounded-md border border-neutral-400 px-3 text-sm hover:border-neutral-600 hover:font-semibold dark:border-neutral-600 dark:hover:border-neutral-400 hover:dark:text-zinc-200"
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
					class="flex h-fit min-h-[36px] w-full items-center justify-center rounded-md border border-neutral-400 px-3 text-sm hover:border-neutral-600 hover:font-semibold dark:border-neutral-600 dark:hover:border-neutral-400 hover:dark:text-zinc-200"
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

			<div
				class=" mt-3 flex h-fit min-h-[36px] w-full items-center justify-center rounded-md border border-neutral-400 px-3 text-sm hover:border-neutral-600 hover:font-semibold dark:border-neutral-600 dark:hover:border-neutral-400 hover:dark:text-zinc-200"
			>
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

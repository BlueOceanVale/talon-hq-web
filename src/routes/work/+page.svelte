<script lang="ts">
	import Nav from '$lib/Nav.svelte';
	import bg from '$lib/assets/newuntitled.webp';
	import hbg from '$lib/assets/newuntitled_half_opacity.webp';

	const ProjectItems = [
		{
			name: 'Stratum',
			description:
				'Stratum is a business collaboration platform that helps startups and small businesses manage projects, teams, clients, and workflows from a single intuitive dashboard.',
			href: 'https://github.com/BlueOceanVale/Stratum',
			livelink: 'https://stratum-io.vercel.app'
		},
		{
			name: 'Barrel',
			description:
				'Barrel is a developer-focused file processing API for quickly transforming files through simple HTTP endpoints.',
			href: 'https://github.com/BlueOceanVale/Barrel'
		},
		{
			name: 'Moss&Crumb',
			description:
				'Interactive frontend showcase built with Svelte, TypeScript and Tailwind CSS to demonstrate component architecture, responsive layouts, and API-driven state.',
			href: 'https://github.com/BlueOceanVale/moss-and-crumb',
			livelink: 'https://blueoceanvale.github.io/moss-and-crumb'
		}
	];
</script>

<main class="flex min-h-screen flex-col bg-blue-50 bg-cover bg-center selection:bg-[#fed7aa]">
	<Nav />
	<div class="mx-15 my-5 rounded-2xl bg-cover px-5 py-5">
		<h2 class="text-[32px] font-extrabold tracking-wide text-blue-950">PROJECTS</h2>
	</div>

	<div class="mx-15 my-5 flex flex-col gap-5">
		{#each ProjectItems as project}
			<div
				class="flex min-h-40 w-full flex-col gap-4 rounded-2xl border border-transparent bg-white bg-cover px-5 py-4 shadow-sm transition-all"
			>
				<p class="font-semibold text-blue-950">{project.name}</p>
				<p class="text-slate-700">{project.description}</p>

				<div class="mt-auto flex flex-row gap-5">
					{#if project.livelink}
						<a
							href={project.livelink}
							class="rounded-2xl border border-slate-300 bg-white px-5 py-2 shadow-[2px_2px_4px_rgba(0,0,0,0.08)] transition-transform duration-300 ease-in-out hover:scale-105"
						>
							Live Demo
						</a>
					{/if}
					<a
						href={project.href}
						class="rounded-2xl bg-cyan-600 px-5 py-2 text-white transition-transform hover:scale-105"
					>
						Github
					</a>
				</div>
			</div>
		{/each}
	</div>
</main>

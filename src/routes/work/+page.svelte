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

<main
	class="flex min-h-screen flex-col bg-white bg-cover bg-center selection:bg-[#fed7aa]"
	style="background-image: url('{bg}');"
>
	<Nav />
	<div
		class="mx-15 my-5 rounded-2xl border border-slate-400 px-10 py-5 shadow-[2px_2px_6px_rgba(0,0,0,0.08)]"
		style="background-image: url('{bg}');"
	>
		<h2 class="text-[32px] font-extrabold tracking-wide text-blue-950">PROJECTS</h2>
	</div>

	<div class="mx-15 my-5 flex flex-col gap-5">
		{#each ProjectItems as project}
			<div
				class="flex h-40 w-full flex-col gap-4 rounded-2xl border border-slate-400 bg-cover px-5 py-2"
				style="background-image: url('{hbg}');"
			>
				<p class="font-semibold">{project.name}</p>
				<p>{project.description}</p>

				<div class="mt-3 flex flex-row gap-5">
					<a href={project.href} class="rounded-2xl bg-white px-5 py-2 hover:scale-105"> Github </a>
					{#if project.livelink}
						<a href={project.livelink} class="rounded-2xl bg-cyan-600 px-5 py-2 hover:scale-105">
							Live Demo
						</a>
					{/if}
				</div>
			</div>
		{/each}
	</div>
</main>

<script lang="ts">
	import Nav from '$lib/Nav.svelte';
	import bg from '$lib/assets/newuntitled.webp';
	import hbg from '$lib/assets/newuntitled_half_opacity.webp';

	const ProjectItems = [
		{ name: 'Stratum', description: '', href: '' },
		{ name: 'Barrel', description: '', href: '' },
		{ name: 'Moss&Crumb', description: '', href: '' }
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
				class="flex h-40 w-full rounded-2xl border border-slate-400 bg-cover px-5 py-2"
				style="background-image: url('{hbg}');"
			>
				<p class="font-semibold">{project.name}</p>
			</div>
		{/each}
	</div>
</main>

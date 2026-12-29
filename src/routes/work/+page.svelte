<script lang="ts">
	import Nav from '$lib/Nav.svelte';
	import bg from '$lib/assets/newuntitled.webp';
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
</main>

<script lang="ts">
	import Nav from '$lib/Nav.svelte';
	import bg from '$lib/assets/newuntitled.webp';
</script>

<main
	class="flex min-h-screen flex-col bg-white bg-cover bg-center selection:bg-[#fed7aa]"
	style="background-image: url('{bg}');"
>
	<Nav />
	<div class="flex items-center justify-center py-15">
		<h2 class="text-4xl font-bold">My Work</h2>
	</div>
	<div>
		<h3 class="px-15">Projects</h3>
	</div>
</main>

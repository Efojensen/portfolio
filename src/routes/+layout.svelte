<script lang="ts">
	import "../app.css";
	import favicon from '$lib/assets/favicon.svg';
	import Header from "../components/Header.svelte";
	import Footer from "../components/Footer.svelte";

	let y = $state(0) ;
	let innerWidth = $state(0)
	let innerHeight = $state(0)

	function goTop() {
		document.body.scrollIntoView()
	}

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class='relative flex flex-col max-w-[87.5rem] mx-auto w-full text-sm sm:text-base min-h-screen'>
	<div class={`fixed bottom-0 w-full duration-200 flex p-10 z-[10] ${y > 0 ? 'opacity-full pointer-events-auto' : 'pointer-events-none opacity-0'}`}>
		<!-- svelte-ignore a11y_consider_explicit_label -->
		<button>
			<i class="fa-solid fa-arrow-up"></i>
		</button>
	</div>
	<Header/>
	{@render children()}
	<Footer/>
</div>

<svelte:window bind:scrollY={y} bind:innerHeight bind:innerWidth/>
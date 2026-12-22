<script>
	import { page } from '$app/state'
	import Nav from '../components/Nav.svelte'
	import Footer from '../components/Footer.svelte'
	import Signup from '../components/Signup.svelte'

	let { children } = $props();

	// First part of the path, e.g. "about"; undefined on the home page
	let segment = $derived(page.url.pathname.split('/')[1] || undefined);
</script>

<style>
		main {
			margin-top: 50px;
		}
</style>

<Nav {segment}/>

<main class="container">
	<div class="row">
		<article class="two-thirds column">
			{@render children()}
		</article>

		<Signup/>
	</div>
</main>

<Footer {segment}/>

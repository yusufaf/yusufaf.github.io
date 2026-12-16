<script lang="ts">
	import { resolve } from '$app/paths';
	import Seo from '$lib/components/Seo.svelte';
	import { NAME } from '$lib/content/site';
</script>

<Seo
	title="Privacy | {NAME}"
	description="What this site and my personal tools collect, and what they don't."
/>

<main>
	<a class="back" href={resolve('/')}>Back to the print</a>
	<h1>Privacy</h1>
	<p class="updated">Last updated December 15, 2026</p>

	<h2>This site</h2>
	<p>
		yusufaf.dev counts visits with Umami, which I host myself. It sets no cookies and doesn't
		identify you. It records the page, the referrer, your browser, operating system, device, screen
		size, and language. Your IP address is used to work out a rough location (country and city) and
		an anonymous visit ID, then thrown away. That data stays on my Umami server and isn't sold or
		shared.
	</p>

	<h2>My Google sign-in tools</h2>
	<p>
		I run a few small tools for my own use that sign in with Google, such as one that reads Search
		Console data for my own websites. Only I use them. They ask for read-only access, keep what they
		read on my own computer, and never send Google data to anyone else.
	</p>
	<p>
		Their use of information received from Google APIs follows the
		<a href="https://developers.google.com/terms/api-services-user-data-policy"
			>Google API Services User Data Policy</a
		>, including the Limited Use requirements. You can remove their access at any time from
		<a href="https://myaccount.google.com/permissions">your Google Account permissions</a>.
	</p>

	<h2>Contact</h2>
	<p>Questions go to <a href="mailto:hi@yusufaf.dev">hi@yusufaf.dev</a>.</p>
</main>

<style>
	main {
		max-width: var(--measure);
		margin: 0 auto;
		box-sizing: border-box;
		padding: 56px var(--gutter) 96px;
	}

	.back {
		font-weight: 600;
		display: inline-block;
		padding: 8px 0;
	}

	h1 {
		margin: 24px 0 4px;
		font-size: clamp(36px, 6vw, 64px);
		font-weight: 800;
		font-stretch: 125%;
		line-height: 1;
	}

	.updated {
		margin: 0 0 32px;
		color: var(--mist);
		font-size: 14px;
	}

	h2 {
		margin: 40px 0 8px;
		font-size: 22px;
		font-weight: 700;
	}

	p {
		margin: 0 0 16px;
		line-height: 1.6;
	}
</style>

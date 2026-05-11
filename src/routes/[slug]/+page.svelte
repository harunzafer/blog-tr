<!-- src/routes/[slug]/+page.svelte -->
<script>
	import { onMount } from 'svelte';
	import FastSvelteAd from '$lib/components/FastSvelteAd.svelte';
	export let data;

	let contentEl;

	onMount(() => {
		const blocks = Array.from(
			contentEl.querySelectorAll(':scope > p, :scope > h2, :scope > h3, :scope > h4, :scope > ul, :scope > ol, :scope > pre, :scope > blockquote')
		);
		const insertAfterIndex = Math.floor(blocks.length * 0.35);
		const anchor = blocks[insertAfterIndex];
		if (anchor) {
			const placeholder = document.createElement('div');
			anchor.after(placeholder);
			new FastSvelteAd({ target: placeholder });
		}
	});
</script>

<article class="mb-4">
  <div class="post-header"><h1>{data.title}</h1>

  </div>

	<div bind:this={contentEl}>
		<svelte:component this={data.content} />
	</div>

  <p>{data.dateStr} tarihinde yayınlandı.</p>
</article>

<FastSvelteAd />

<script>
	import { goto } from '$app/navigation';
    import { page } from '$app/state';
    import TranslationMapper from '$lib/resources/localization/translation/mapper';
    import { DropdownItem } from 'PenguinMod-SvelteUI';
    import { Dropdown } from 'PenguinMod-SvelteUI';
    import { onMount } from 'svelte';

    let query = $derived(page.url.searchParams.get("q") ?? "");
	let focused = $state(false);

	let show_dropdown = $derived(focused && query.trim().length > 0);

	function search() {
		if (!query.trim()) return;

		goto(`/search?q=${encodeURIComponent(query)}`);
	}
</script>

<div
	class="search"
	onfocusin={() => focused = true}
	onfocusout={(e) => {
		if (!e.currentTarget.contains(e.relatedTarget)) {
			focused = false;
		}
	}}
>
	<form onsubmit={(e) => {
		e.preventDefault();
		search();
	}}>
		<input
			class="search-bar"
			type="search"
			placeholder={TranslationMapper.mapCurrent("navigation.search", "Search...")}
			bind:value={query}
			style="anchor-name: --pm-dropdown-search-bar"
		/>
	</form>

    <Dropdown open={show_dropdown} anchor="--pm-dropdown-search-bar">
        <DropdownItem onclick={search}>
            <!-- TODO: translate -->
            search 4 projects
        </DropdownItem>
        <DropdownItem>
            <!-- TODO: implement and translate -->
            search 4 users
        </DropdownItem>
    </Dropdown>
</div>

<form onsubmit={(e) => {
	e.preventDefault();
	search();
}}>

</form>

<style>
	.search {
		position: relative;
		margin-left: .25rem;
		margin-right: .25rem;
		padding: 0 .25rem;
		border: 0px;
		border-radius: 4px;
		outline: 0px;
		color: #ffffff;
		background-color: #00000026;
	}

	:global(body.app-theme-dark) .search {
		background-color: #ffffff10;
	}

	.search-bar {
		cursor: text;
		width: 16rem;
		height: 30px;
		background: transparent;
		border: 0;
		color: #ffffff;
		outline: 0;
	}

	::placeholder {
		color: white;
		opacity: 0.75;
	}
	:-ms-input-placeholder {
		color: white;
		opacity: 0.75;
	}
</style>

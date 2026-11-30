<script>
	import Navlogo from "./icons/Navlogo.svelte";
	import SsblogoFull from "./icons/SsblogoFull.svelte";
	import Ldir from "./icons/Ldir.svelte";
	import Atil from "./icons/Atil.svelte";
	import KSDigitalLogo from "./icons/KSDigitalLogo.svelte";
	import NovariLogo from "./icons/NovariLogo.svelte";
</script>

<div class="section">
	<div class="text">Nais brukes av utviklingsteam hos</div>
	<div class="users">
		<Navlogo />
		<SsblogoFull />
		<Ldir />
		<Atil />
		<KSDigitalLogo />
		<NovariLogo />
	</div>
	<div class="text">
		<a class="mail" href="mailto:nais@nav.no">Snakk med oss</a>
		om Nais kan passe hos dere
	</div>
	<div class="uu">
		<a href="https://uustatus.no/nb/erklaringer/publisert/f048df55-0ea0-43d4-b884-6a6be23f098f">
			Tilgjengelighetserklæring
		</a>
	</div>
</div>

<style>
	.text {
		text-wrap: balance;
	}
	.section {
		font-size: 18px;
		text-align: center;
		display: grid;
		gap: 1.5rem;
		margin: auto;
		position: relative;
	}
	.section::after {
		position: absolute;
		content: "";
		height: 300px;
		width: 500px;
		left: 40%;
		top: 0;
		border-radius: 100%;
		filter: blur(100px);
		z-index: -1;
	}
	.section::after {
		background: linear-gradient(
			to right,
			color-mix(in srgb, var(--color-spectrum-4) 11%, transparent),
			color-mix(in srgb, var(--color-spectrum-5) 11%, transparent)
		);
	}
	.users {
		font-size: 3rem;
		display: flex;
		flex-wrap: wrap;
		column-gap: 2rem;
		row-gap: 1rem;
		align-items: center;
		justify-content: center;
	}
	.mail {
		color: var(--color-primary);
		font-weight: bold;
	}
	.uu {
		font-size: 0.9rem;
		opacity: 0.55;
	}
	.uu a {
		color: inherit;
		text-decoration: none;
	}
</style>

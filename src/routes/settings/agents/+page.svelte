<script lang="ts">
	// Mock de credenciales y llaves de API
	const apiKeys = [
		{
			name: 'PRD-EAST-KEYS',
			token: 'zn_prd_847294829384',
			created: '2026-05-12',
			status: 'active'
		},
		{
			name: 'STG-GATEWAY-KEYS',
			token: 'zn_stg_102938475610',
			created: '2026-07-01',
			status: 'active'
		}
	];

	let selectedKey = apiKeys[0].token;
	let copied = false;

	function copyCommand() {
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}
</script>

<svelte:head>
	<title>Configuration | Zenith OS</title>
</svelte:head>

<!-- Breadcrumbs -->
<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="#" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="#" class="hover:text-blue-400 transition-colors">management</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">configuration</li>
	</ol>
</nav>

<div class="mb-8">
	<h2 class="text-3xl font-light text-white tracking-tight">System Configuration</h2>
	<p class="text-sm text-zinc-500 mt-2 font-mono">
		Provision new nodes and manage infrastructure access tokens.
	</p>
</div>

<div class="grid grid-cols-3 gap-8">
	<!-- Columna Izquierda: Instrucciones de Provisión (2 tercios) -->
	<div class="col-span-2 space-y-6">
		<div class="p-6 bg-[#0a0a0c] border border-white/5 rounded-md shadow-2xl">
			<h3 class="text-sm font-bold tracking-wider text-zinc-200 uppercase mb-4">
				Provision New Node
			</h3>
			<p class="text-xs text-zinc-400 mb-6 leading-relaxed">
				To link a new bare-metal server or VM to Zenith OS, execute the following bootstrap script.
				This will pull the compiled Bun binary, grant execution permissions, and register it as a
				system service.
			</p>

			<!-- Caja de Comando Tipo Terminal -->
			<div
				class="bg-black border border-white/10 rounded p-4 font-mono text-xs text-zinc-300 relative group mb-6"
			>
				<div class="absolute top-3 right-3 opacity-0 group-hover:opacity-100 transition-opacity">
					<button
						on:click={copyCommand}
						class="bg-zinc-900 border border-white/10 hover:border-zinc-500 text-zinc-400 hover:text-white px-2 py-1 rounded text-[10px] uppercase tracking-wider transition-all"
					>
						{copied ? 'Copied' : 'Copy'}
					</button>
				</div>
				<span class="text-blue-500">curl</span> -sSL https://api.zenith.sh/v1/install.sh |
				<span class="text-blue-500">sh</span>
				-s -- --token={selectedKey}
			</div>

			<div class="border-t border-white/5 pt-4">
				<h4 class="text-xs font-semibold text-zinc-400 uppercase mb-2">Requirements</h4>
				<ul class="list-disc pl-5 text-xs text-zinc-500 space-y-1 font-mono">
					<li>Linux x86_64 architecture</li>
					<li>Systemd daemon manager enabled</li>
					<li>Outbound port 8081 open for WebSockets</li>
				</ul>
			</div>
		</div>
	</div>

	<!-- Columna Derecha: API Tokens (1 tercio) -->
	<div class="space-y-6">
		<div class="p-6 bg-[#0a0a0c] border border-white/5 rounded-md shadow-2xl">
			<div class="flex justify-between items-center mb-4">
				<h3 class="text-sm font-bold tracking-wider text-zinc-200 uppercase">Access Tokens</h3>
				<button class="text-[10px] text-blue-400 hover:text-blue-300 font-mono font-bold uppercase"
					>[+ GENERATE]</button
				>
			</div>

			<div class="space-y-3">
				{#each apiKeys as key}
					<div
						class="p-3 bg-black/40 border border-white/5 rounded flex justify-between items-center"
					>
						<div>
							<p class="text-xs font-mono font-medium text-zinc-300">{key.name}</p>
							<p class="text-[10px] font-mono text-zinc-600 mt-1">
								{key.token.slice(0, 6)}...{key.token.slice(-4)}
							</p>
						</div>
						<div class="flex items-center gap-2">
							<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
							<span class="text-[10px] font-mono text-zinc-500 uppercase">Active</span>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</div>
</div>

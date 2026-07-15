<script lang="ts">
	const mockServer = {
		name: 'PRD-CLUSTER-ALPHA',
		status: 'healthy',
		environment: 'production',
		ip: '10.0.4.155',
		processes: [
			{
				id: 0,
				name: 'core-accounting-svc',
				status: 'online',
				cpu: 2.5,
				memory: 125.4,
				uptime: '5d 14h 22m'
			},
			{
				id: 1,
				name: 'jwt-auth-gateway',
				status: 'online',
				cpu: 0.1,
				memory: 85.2,
				uptime: '12d 2h 05m'
			},
			{
				id: 2,
				name: 'worker-queue-01',
				status: 'stopped',
				cpu: 0.0,
				memory: 0.0,
				uptime: '00:00:00'
			},
			{
				id: 3,
				name: 'stripe-webhook-lz',
				status: 'error',
				cpu: 99.9,
				memory: 512.0,
				uptime: '0d 0h 01m'
			}
		]
	};
</script>

<svelte:head>
	<title>Nodes | Zenith OS</title>
</svelte:head>

<!-- Breadcrumbs estilo consola -->
<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="#" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="#" class="hover:text-blue-400 transition-colors">infrastructure</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="#" class="hover:text-blue-400 transition-colors">nodes</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">{mockServer.name}</li>
	</ol>
</nav>

<!-- Cabecera -->
<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Node Telemetry</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			ID: {mockServer.name} | Establishing direct socket connection...
		</p>
	</div>

	<div class="flex gap-3">
		<button
			class="bg-[#0a0a0c] border border-white/10 text-zinc-300 text-xs font-mono px-4 py-2 rounded hover:bg-white/5 hover:border-white/20 transition-all shadow-[inset_0_1px_0_0_rgba(255,255,255,0.05)]"
		>
			[F] FILTER
		</button>
		<button
			class="bg-white text-black font-semibold text-xs px-5 py-2 rounded hover:bg-zinc-200 transition-all shadow-[0_0_20px_rgba(255,255,255,0.2)]"
		>
			+ DEPLOY INSTANCE
		</button>
	</div>
</div>

<!-- Tarjeta Principal (Panel de Control) -->
<div class="mb-8 p-1 bg-gradient-to-b from-white/10 to-transparent rounded-lg">
	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 backdrop-blur-xl shadow-2xl">
		<div class="flex justify-between items-start mb-8">
			<div>
				<div class="flex items-center gap-3 mb-2">
					<!-- LED Parpadeante Superior -->
					<div class="relative flex h-2 w-2">
						<span
							class="animate-ping absolute inline-flex h-full w-full rounded-full bg-blue-400 opacity-75"
						></span>
						<span
							class="relative inline-flex rounded-full h-2 w-2 bg-blue-500 shadow-[0_0_10px_rgba(59,130,246,1)]"
						></span>
					</div>
					<h3 class="text-xl font-bold text-white font-mono tracking-tight">{mockServer.name}</h3>
				</div>
				<div class="flex items-center gap-3 font-mono text-xs">
					<span class="text-blue-400 bg-blue-500/10 px-2 py-0.5 rounded border border-blue-500/20"
						>{mockServer.environment}</span
					>
					<span class="text-zinc-500">IP: {mockServer.ip}</span>
				</div>
			</div>

			<!-- Mini Gráfico Falso o Badge -->
			<div
				class="h-10 w-24 border border-emerald-500/20 bg-emerald-500/5 rounded flex items-center justify-center"
			>
				<span class="text-emerald-400 font-mono text-[10px] tracking-widest uppercase"
					>Syncing...</span
				>
			</div>
		</div>

		<div class="grid grid-cols-4 gap-4">
			<div
				class="bg-black/50 p-4 rounded border border-white/5 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.02)]"
			>
				<p class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-2">
					Active Processes
				</p>
				<p class="text-3xl font-light text-white font-mono">{mockServer.processes.length}</p>
			</div>
			<div
				class="bg-black/50 p-4 rounded border border-white/5 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.02)]"
			>
				<p class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-2">
					System Status
				</p>
				<p class="text-3xl font-light text-emerald-400 capitalize">{mockServer.status}</p>
			</div>
			<div
				class="bg-black/50 p-4 rounded border border-white/5 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.02)]"
			>
				<p class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-2">
					Total CPU Load
				</p>
				<p class="text-3xl font-light text-white font-mono">
					14.2<span class="text-sm text-zinc-500 ml-1">%</span>
				</p>
			</div>
			<div
				class="bg-black/50 p-4 rounded border border-white/5 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.02)]"
			>
				<p class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-2">
					Memory Usage
				</p>
				<p class="text-3xl font-light text-white font-mono">
					1.2<span class="text-sm text-zinc-500 ml-1">GB</span>
				</p>
			</div>
		</div>
	</div>
</div>

<!-- Tabla de Procesos Cruda y Técnica -->
<h3 class="text-[10px] font-bold tracking-[0.2em] text-zinc-500 uppercase mb-3 ml-1">
	Process Matrix
</h3>
<div class="bg-[#0a0a0c] rounded border border-white/10 overflow-hidden shadow-2xl">
	<table class="w-full text-left text-sm whitespace-nowrap">
		<thead>
			<tr
				class="bg-black/50 text-zinc-500 text-[10px] font-mono tracking-widest uppercase border-b border-white/10"
			>
				<th class="px-6 py-4 font-normal">Daemon</th>
				<th class="px-6 py-4 font-normal">State</th>
				<th class="px-6 py-4 font-normal text-right">CPU</th>
				<th class="px-6 py-4 font-normal text-right">RAM</th>
				<th class="px-6 py-4 font-normal">Uptime</th>
				<th class="px-6 py-4 font-normal text-right">Execute</th>
			</tr>
		</thead>
		<tbody class="font-mono text-xs">
			{#each mockServer.processes as process}
				<tr
					class="hover:bg-white/[0.03] transition-colors border-b border-white/5 last:border-0 group"
				>
					<td class="px-6 py-4">
						<div class="flex items-center gap-3">
							<span class="text-zinc-600">[{process.id}]</span>
							<span class="font-medium text-zinc-300 group-hover:text-white transition-colors"
								>{process.name}</span
							>
						</div>
					</td>
					<td class="px-6 py-4">
						<div class="flex items-center gap-2">
							{#if process.status === 'online'}
								<div
									class="w-1.5 h-1.5 rounded-full bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.8)]"
								></div>
								<span class="text-emerald-400">ONLINE</span>
							{:else if process.status === 'error'}
								<div
									class="w-1.5 h-1.5 rounded-full bg-red-500 shadow-[0_0_8px_rgba(239,68,68,0.8)]"
								></div>
								<span class="text-red-400">ERROR</span>
							{:else}
								<div class="w-1.5 h-1.5 rounded-full bg-zinc-600"></div>
								<span class="text-zinc-500 uppercase">{process.status}</span>
							{/if}
						</div>
					</td>
					<td class="px-6 py-4 text-right text-zinc-400">
						{process.cpu.toFixed(1).padStart(4, '0')}%
					</td>
					<td class="px-6 py-4 text-right text-zinc-400">
						{process.memory.toFixed(1)} MB
					</td>
					<td class="px-6 py-4 text-zinc-500">{process.uptime}</td>
					<td class="px-6 py-4 text-right">
						<div
							class="flex justify-end gap-2 opacity-0 group-hover:opacity-100 transition-opacity"
						>
							<button
								class="px-3 py-1 text-[10px] text-zinc-400 border border-zinc-700 hover:border-zinc-400 hover:text-white rounded bg-black transition-all"
								>RESTART</button
							>
							<button
								class="px-3 py-1 text-[10px] text-red-500/70 border border-red-900/50 hover:bg-red-500/10 hover:text-red-400 rounded bg-black transition-all"
								>KILL</button
							>
						</div>
					</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

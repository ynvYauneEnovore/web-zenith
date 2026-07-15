<script lang="ts">
	// Simulación de flujo de logs crudos
	const mockLogs = [
		{
			timestamp: '2026-07-15 00:52:11',
			service: 'core-accounting-svc',
			type: 'INFO',
			message: 'Database connection pools established. Active connections: 8'
		},
		{
			timestamp: '2026-07-15 00:52:12',
			service: 'jwt-auth-gateway',
			type: 'INFO',
			message: 'Server listening and serving HTTP on :3000'
		},
		{
			timestamp: '2026-07-15 00:52:14',
			service: 'stripe-webhook-lz',
			type: 'WARN',
			message: 'Deprecated API version detected in incoming payload headers'
		},
		{
			timestamp: '2026-07-15 00:52:15',
			service: 'stripe-webhook-lz',
			type: 'ERROR',
			message: 'Signature verification failed. Rejected request from IP 182.12.3.9'
		},
		{
			timestamp: '2026-07-15 00:52:18',
			service: 'core-accounting-svc',
			type: 'INFO',
			message: 'Garbage collection completed. Freed memory size: 12MB'
		}
	];
</script>

<svelte:head>
	<title>Log Stream | Zenith OS</title>
</svelte:head>

<!-- Breadcrumbs -->
<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="#" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="#" class="hover:text-blue-400 transition-colors">observability</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">log-explorer</li>
	</ol>
</nav>

<!-- Header de la Consola -->
<div class="mb-6 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Unified Log Explorer</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Telemetry aggregation from active system processes.
		</p>
	</div>

	<!-- Selectores de filtrado técnico -->
	<div class="flex gap-2">
		<select
			class="bg-[#0a0a0c] border border-white/10 text-zinc-400 text-xs font-mono px-3 py-1.5 rounded focus:outline-none focus:border-blue-500"
		>
			<option>NODE: PRD-CLUSTER-01</option>
		</select>
		<select
			class="bg-[#0a0a0c] border border-white/10 text-zinc-400 text-xs font-mono px-3 py-1.5 rounded focus:outline-none focus:border-blue-500"
		>
			<option>PROCESS: ALL_DAEMONS</option>
		</select>
	</div>
</div>

<!-- Estructura de Terminal -->
<div
	class="border border-white/10 rounded-lg overflow-hidden shadow-2xl flex flex-col h-[550px] bg-black"
>
	<!-- Barra superior de la terminal -->
	<div class="h-10 bg-[#0a0a0c] border-b border-white/10 px-4 flex justify-between items-center">
		<div class="flex items-center gap-1.5">
			<div class="w-1.5 h-1.5 rounded-full bg-red-500/50"></div>
			<div class="w-1.5 h-1.5 rounded-full bg-yellow-500/50"></div>
			<div class="w-1.5 h-1.5 rounded-full bg-green-500/50"></div>
			<span class="text-[10px] font-mono text-zinc-500 ml-3 uppercase tracking-wider"
				>sh --stdin_log_stream</span
			>
		</div>
		<div class="text-[10px] font-mono text-blue-500 tracking-wider">LIVE_CONNECTED</div>
	</div>

	<!-- Contenedor del flujo de texto -->
	<div class="flex-1 p-6 overflow-y-auto font-mono text-xs space-y-2.5 scrollbar-thin select-text">
		{#each mockLogs as log}
			<div class="flex items-start gap-4 hover:bg-white/[0.02] py-1 px-2 rounded transition-all">
				<!-- Timestamp -->
				<span class="text-zinc-600 select-none">{log.timestamp}</span>

				<!-- Identificador de Proceso -->
				<span class="text-zinc-400 font-bold">[{log.service}]</span>

				<!-- Nivel de Log -->
				{#if log.type === 'INFO'}
					<span class="text-blue-500 font-bold bg-blue-500/10 px-1.5 py-0.2 rounded text-[10px]"
						>INFO</span
					>
				{:else if log.type === 'WARN'}
					<span class="text-yellow-500 font-bold bg-yellow-500/10 px-1.5 py-0.2 rounded text-[10px]"
						>WARN</span
					>
				{:else}
					<span class="text-red-500 font-bold bg-red-500/10 px-1.5 py-0.2 rounded text-[10px]"
						>ERROR</span
					>
				{/if}

				<!-- Mensaje -->
				<span class="text-zinc-300 flex-1">{log.message}</span>
			</div>
		{/each}
	</div>
</div>

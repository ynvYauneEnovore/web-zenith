<script lang="ts">
	const mockApp = {
		id: 'core-accounting-svc',
		status: 'online',
		path: '/var/www/accounting/dist/main.js',
		uptime: '5d 14h 22m',
		restarts: 12,
		env: [
			{ key: 'NODE_ENV', value: 'production' },
			{ key: 'DB_HOST', value: '10.0.5.99' },
			{ key: 'PORT', value: '3000' }
		]
	};
</script>

<svelte:head>
	<title>Process Detail | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/" class="hover:text-blue-400 transition-colors">processes</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">{mockApp.id}</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Process Radiography</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			PM2 instance details, environment bindings & execution context.
		</p>
	</div>
</div>

<div class="grid grid-cols-2 gap-8 mb-8">
	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-6">Execution Context</h3>
		
		<div class="space-y-4 font-mono text-xs">
			<div class="flex flex-col gap-1">
				<span class="text-zinc-600">Executable Path</span>
				<span class="text-zinc-300 bg-white/5 p-2 rounded">{mockApp.path}</span>
			</div>
			<div class="flex flex-col gap-1">
				<span class="text-zinc-600">Uptime</span>
				<span class="text-blue-400">{mockApp.uptime}</span>
			</div>
			<div class="flex flex-col gap-1">
				<span class="text-zinc-600">Total Restarts</span>
				<span class="text-red-400">{mockApp.restarts}</span>
			</div>
		</div>
	</div>

	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-6">Environment (.env)</h3>
		
		<div class="bg-black/50 rounded border border-white/10 overflow-hidden">
			<table class="w-full text-left text-sm whitespace-nowrap">
				<tbody class="font-mono text-xs">
					{#each mockApp.env as envVar}
						<tr class="border-b border-white/5 last:border-0 hover:bg-white/[0.02]">
							<td class="px-4 py-3 text-zinc-400 font-bold w-1/3">{envVar.key}</td>
							<td class="px-4 py-3 text-emerald-400">{envVar.value}</td>
						</tr>
					{/each}
				</tbody>
			</table>
		</div>
	</div>
</div>

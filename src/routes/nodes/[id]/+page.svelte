<script lang="ts">
	const mockNode = {
		id: 'PRD-CLUSTER-ALPHA',
		status: 'healthy',
		ip: '10.0.4.155',
		cpu_history: [20, 22, 25, 23, 21, 30, 45, 60, 55, 40, 25, 22, 21, 20],
		ram_history: [40, 40, 41, 41, 42, 43, 44, 45, 44, 43, 42, 41, 41, 40],
		net_history: [5, 10, 8, 15, 20, 10, 5, 5, 8, 12, 10, 8, 5, 5]
	};
</script>

<svelte:head>
	<title>Node Inspector | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/nodes" class="hover:text-blue-400 transition-colors">nodes</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">{mockNode.id}</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Node Inspector</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Hardware telemetry & live resource consumption.
		</p>
	</div>
</div>

<div class="grid grid-cols-3 gap-6 mb-8">
	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-4">CPU Usage</h3>
		<div class="h-32 flex items-end gap-1">
			{#each mockNode.cpu_history as val}
				<div class="w-full bg-blue-500/20 hover:bg-blue-500/40 transition-colors rounded-t" style="height: {val}%"></div>
			{/each}
		</div>
		<div class="mt-4 text-2xl font-light text-white font-mono">
			{mockNode.cpu_history[mockNode.cpu_history.length - 1]}<span class="text-sm text-zinc-500 ml-1">%</span>
		</div>
	</div>

	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-4">Memory Allocation</h3>
		<div class="h-32 flex items-end gap-1">
			{#each mockNode.ram_history as val}
				<div class="w-full bg-emerald-500/20 hover:bg-emerald-500/40 transition-colors rounded-t" style="height: {val}%"></div>
			{/each}
		</div>
		<div class="mt-4 text-2xl font-light text-white font-mono">
			{mockNode.ram_history[mockNode.ram_history.length - 1]}<span class="text-sm text-zinc-500 ml-1">%</span>
		</div>
	</div>

	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-[10px] text-zinc-500 uppercase tracking-widest font-bold mb-4">Network I/O</h3>
		<div class="h-32 flex items-end gap-1">
			{#each mockNode.net_history as val}
				<div class="w-full bg-purple-500/20 hover:bg-purple-500/40 transition-colors rounded-t" style="height: {val * 3}%"></div>
			{/each}
		</div>
		<div class="mt-4 text-2xl font-light text-white font-mono">
			{mockNode.net_history[mockNode.net_history.length - 1]}<span class="text-sm text-zinc-500 ml-1">MB/s</span>
		</div>
	</div>
</div>

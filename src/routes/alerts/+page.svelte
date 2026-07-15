<script lang="ts">
	const rules = [
		{ id: 1, name: 'High CPU Alert', condition: 'CPU > 90% for 5m', action: 'Slack + Restart', target: 'PRD-ALPHA', status: 'active' },
		{ id: 2, name: 'Memory Leak Detection', condition: 'RAM > 95%', action: 'Email', target: 'ALL_NODES', status: 'active' },
		{ id: 3, name: 'Process Offline', condition: 'Status == offline', action: 'PagerDuty', target: 'jwt-auth-gateway', status: 'disabled' }
	];
</script>

<svelte:head>
	<title>Alerts & Rules | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/alerts" class="hover:text-blue-400 transition-colors">operations</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">alerts</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Rules Engine</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Business logic for automated incident response and notification.
		</p>
	</div>
	<button class="bg-white text-black font-semibold text-xs px-5 py-2 rounded hover:bg-zinc-200 transition-all shadow-[0_0_20px_rgba(255,255,255,0.2)]">
		+ CREATE RULE
	</button>
</div>

<div class="bg-[#0a0a0c] rounded border border-white/10 overflow-hidden shadow-2xl">
	<table class="w-full text-left text-sm whitespace-nowrap">
		<thead>
			<tr class="bg-black/50 text-zinc-500 text-[10px] font-mono tracking-widest uppercase border-b border-white/10">
				<th class="px-6 py-4 font-normal">Rule Name</th>
				<th class="px-6 py-4 font-normal">Target</th>
				<th class="px-6 py-4 font-normal">Condition</th>
				<th class="px-6 py-4 font-normal">Action</th>
				<th class="px-6 py-4 font-normal">Status</th>
			</tr>
		</thead>
		<tbody class="font-mono text-xs">
			{#each rules as rule}
				<tr class="hover:bg-white/[0.03] transition-colors border-b border-white/5 last:border-0 group">
					<td class="px-6 py-4 text-zinc-300 font-medium">{rule.name}</td>
					<td class="px-6 py-4 text-blue-400">{rule.target}</td>
					<td class="px-6 py-4 text-red-400 bg-red-400/5 px-2 font-bold">{rule.condition}</td>
					<td class="px-6 py-4 text-emerald-400">{rule.action}</td>
					<td class="px-6 py-4">
						{#if rule.status === 'active'}
							<span class="px-2 py-1 bg-emerald-500/10 text-emerald-500 rounded text-[10px] uppercase">Active</span>
						{:else}
							<span class="px-2 py-1 bg-zinc-500/10 text-zinc-500 rounded text-[10px] uppercase">Disabled</span>
						{/if}
					</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

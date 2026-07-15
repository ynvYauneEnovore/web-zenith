<script lang="ts">
	const deployments = [
		{ id: 'dep_102', app: 'jwt-auth-gateway', version: 'v2.1.0', time: '10 mins ago', status: 'success', trigger: 'GitHub Actions' },
		{ id: 'dep_101', app: 'core-accounting-svc', version: 'v1.14.2', time: '2 hours ago', status: 'success', trigger: 'Manual - AD' },
		{ id: 'dep_100', app: 'stripe-webhook-lz', version: 'v1.0.5', time: '5 hours ago', status: 'failed', trigger: 'GitLab CI' }
	];
</script>

<svelte:head>
	<title>Deployments | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/deployments" class="hover:text-blue-400 transition-colors">operations</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">deployments</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Deployment History</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Audit log of application updates and release statuses.
		</p>
	</div>
</div>

<div class="bg-[#0a0a0c] rounded border border-white/10 overflow-hidden shadow-2xl">
	<table class="w-full text-left text-sm whitespace-nowrap">
		<thead>
			<tr class="bg-black/50 text-zinc-500 text-[10px] font-mono tracking-widest uppercase border-b border-white/10">
				<th class="px-6 py-4 font-normal">Deploy ID</th>
				<th class="px-6 py-4 font-normal">Application</th>
				<th class="px-6 py-4 font-normal">Version</th>
				<th class="px-6 py-4 font-normal">Trigger</th>
				<th class="px-6 py-4 font-normal">Time</th>
				<th class="px-6 py-4 font-normal">Status</th>
			</tr>
		</thead>
		<tbody class="font-mono text-xs">
			{#each deployments as deploy}
				<tr class="hover:bg-white/[0.03] transition-colors border-b border-white/5 last:border-0 group">
					<td class="px-6 py-4 text-zinc-500">{deploy.id}</td>
					<td class="px-6 py-4 text-zinc-300 font-medium">{deploy.app}</td>
					<td class="px-6 py-4 text-blue-400 bg-blue-400/5 px-2 font-bold">{deploy.version}</td>
					<td class="px-6 py-4 text-zinc-400">{deploy.trigger}</td>
					<td class="px-6 py-4 text-zinc-500">{deploy.time}</td>
					<td class="px-6 py-4">
						{#if deploy.status === 'success'}
							<span class="px-2 py-1 bg-emerald-500/10 text-emerald-500 rounded text-[10px] uppercase">Success</span>
						{:else}
							<span class="px-2 py-1 bg-red-500/10 text-red-500 rounded text-[10px] uppercase">Failed</span>
						{/if}
					</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

<script lang="ts">
	const users = [
		{ name: 'Admin', email: 'admin@zenith.sh', role: 'Super Admin', status: 'active', lastLogin: '10 mins ago' },
		{ name: 'Developer', email: 'dev@zenith.sh', role: 'Read Only', status: 'active', lastLogin: '2 days ago' }
	];
</script>

<svelte:head>
	<title>Team & IAM | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/settings" class="hover:text-blue-400 transition-colors">management</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">team-iam</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Identity & Access</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Keycloak integrated authentication and role management.
		</p>
	</div>
	<button class="bg-white text-black font-semibold text-xs px-5 py-2 rounded hover:bg-zinc-200 transition-all shadow-[0_0_20px_rgba(255,255,255,0.2)]">
		+ INVITE USER
	</button>
</div>

<div class="bg-[#0a0a0c] rounded border border-white/10 overflow-hidden shadow-2xl">
	<table class="w-full text-left text-sm whitespace-nowrap">
		<thead>
			<tr class="bg-black/50 text-zinc-500 text-[10px] font-mono tracking-widest uppercase border-b border-white/10">
				<th class="px-6 py-4 font-normal">User</th>
				<th class="px-6 py-4 font-normal">Email</th>
				<th class="px-6 py-4 font-normal">Role</th>
				<th class="px-6 py-4 font-normal">Status</th>
				<th class="px-6 py-4 font-normal">Last Login</th>
			</tr>
		</thead>
		<tbody class="font-mono text-xs">
			{#each users as user}
				<tr class="hover:bg-white/[0.03] transition-colors border-b border-white/5 last:border-0 group">
					<td class="px-6 py-4 text-zinc-300 font-medium">{user.name}</td>
					<td class="px-6 py-4 text-zinc-400">{user.email}</td>
					<td class="px-6 py-4">
						{#if user.role === 'Super Admin'}
							<span class="px-2 py-1 bg-purple-500/10 text-purple-400 rounded border border-purple-500/20">{user.role}</span>
						{:else}
							<span class="px-2 py-1 bg-zinc-500/10 text-zinc-400 rounded border border-zinc-500/20">{user.role}</span>
						{/if}
					</td>
					<td class="px-6 py-4">
						<span class="px-2 py-1 bg-emerald-500/10 text-emerald-500 rounded text-[10px] uppercase">{user.status}</span>
					</td>
					<td class="px-6 py-4 text-zinc-500">{user.lastLogin}</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

<h3 class="text-[10px] font-bold tracking-[0.2em] text-zinc-500 uppercase mt-10 mb-3 ml-1">
	Audit Log
</h3>
<div class="bg-[#0a0a0c] p-4 rounded border border-white/10 overflow-hidden shadow-2xl font-mono text-xs text-zinc-400 space-y-2">
	<div class="flex gap-4">
		<span class="text-zinc-600">2026-07-15 01:00:23</span>
		<span class="text-blue-400">Admin</span>
		<span>Restarted process <span class="text-white">core-accounting-svc</span></span>
	</div>
	<div class="flex gap-4">
		<span class="text-zinc-600">2026-07-15 00:45:10</span>
		<span class="text-blue-400">System</span>
		<span>Invited user <span class="text-white">dev@zenith.sh</span></span>
	</div>
</div>

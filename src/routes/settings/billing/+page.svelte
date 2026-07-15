<script lang="ts">
</script>

<svelte:head>
	<title>Billing | Zenith OS</title>
</svelte:head>

<nav class="flex text-[10px] uppercase tracking-widest text-zinc-500 font-mono mb-6">
	<ol class="flex items-center space-x-2">
		<li><a href="/" class="hover:text-blue-400 transition-colors">~</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li><a href="/settings" class="hover:text-blue-400 transition-colors">management</a></li>
		<li><span class="text-zinc-700">/</span></li>
		<li class="text-white bg-white/5 px-2 py-0.5 rounded">billing</li>
	</ol>
</nav>

<div class="mb-8 flex justify-between items-end">
	<div>
		<h2 class="text-3xl font-light text-white tracking-tight">Billing & Quotas</h2>
		<p class="text-sm text-zinc-500 mt-2 font-mono">
			Subscription details, usage limits, and Stripe integration.
		</p>
	</div>
	<button class="bg-blue-600 hover:bg-blue-500 text-white font-semibold text-xs px-5 py-2 rounded transition-all shadow-[0_0_20px_rgba(37,99,235,0.2)]">
		MANAGE IN STRIPE
	</button>
</div>

<div class="grid grid-cols-2 gap-8">
	<div class="bg-[#0a0a0c] p-8 rounded-md border border-blue-500/30 shadow-[0_0_30px_rgba(59,130,246,0.1)]">
		<div class="flex justify-between items-start mb-6">
			<div>
				<h3 class="text-xl font-bold text-white tracking-tight">Enterprise Tier</h3>
				<p class="text-xs text-zinc-400 mt-1 font-mono">Billed annually</p>
			</div>
			<div class="text-2xl font-light text-white font-mono">$499<span class="text-sm text-zinc-500">/mo</span></div>
		</div>

		<div class="space-y-4 mb-8 font-mono text-xs">
			<div class="flex justify-between">
				<span class="text-zinc-500">Next Invoice</span>
				<span class="text-zinc-300">Dec 1, 2026</span>
			</div>
			<div class="flex justify-between">
				<span class="text-zinc-500">Payment Method</span>
				<span class="text-zinc-300 flex items-center gap-2">
					<span class="bg-white/10 px-1 py-0.5 rounded text-[10px]">VISA</span>
					**** 4242
				</span>
			</div>
		</div>
	</div>

	<div class="bg-[#0a0a0c] p-6 rounded-md border border-white/5 shadow-2xl">
		<h3 class="text-sm font-bold tracking-wider text-zinc-200 uppercase mb-6">
			Usage Limits
		</h3>

		<div class="space-y-6">
			<div>
				<div class="flex justify-between text-xs font-mono mb-2">
					<span class="text-zinc-400">Nodes Configured</span>
					<span class="text-white">12 / 20</span>
				</div>
				<div class="h-1 w-full bg-white/10 rounded overflow-hidden">
					<div class="h-full bg-blue-500 w-[60%]"></div>
				</div>
			</div>

			<div>
				<div class="flex justify-between text-xs font-mono mb-2">
					<span class="text-zinc-400">Log Retention</span>
					<span class="text-white">30 Days (Unlimited)</span>
				</div>
				<div class="h-1 w-full bg-white/10 rounded overflow-hidden">
					<div class="h-full bg-emerald-500 w-full"></div>
				</div>
			</div>
			
			<div>
				<div class="flex justify-between text-xs font-mono mb-2">
					<span class="text-zinc-400">Team Members</span>
					<span class="text-white">2 / 10</span>
				</div>
				<div class="h-1 w-full bg-white/10 rounded overflow-hidden">
					<div class="h-full bg-blue-500 w-[20%]"></div>
				</div>
			</div>
		</div>
	</div>
</div>

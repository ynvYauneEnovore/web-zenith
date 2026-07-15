<script lang="ts">
	import './layout.css';
</script>

<!-- Fondo principal negro puro con cuadrícula técnica (Tech Grid) -->
<div
	class="flex h-screen bg-[#030303] text-zinc-300 font-sans antialiased overflow-hidden relative"
>
	<!-- Patrón de Cuadrícula Futurista -->
	<div
		class="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.03)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.03)_1px,transparent_1px)] bg-[size:32px_32px] pointer-events-none"
	></div>

	<!-- Menú Lateral (Sidebar) -->
	<aside
		class="w-64 bg-[#0a0a0c]/80 backdrop-blur-xl border-r border-white/10 flex flex-col z-20 relative shadow-[20px_0_40px_rgba(0,0,0,0.5)]"
	>
		<!-- Logo -->
		<div class="h-16 flex items-center px-6 border-b border-white/10">
			<div class="w-2 h-2 bg-blue-500 shadow-[0_0_10px_rgba(59,130,246,0.8)] mr-3"></div>
			<h1 class="text-xs font-bold tracking-[0.2em] text-white">
				ZENITH<span class="text-blue-500 font-light">_OS</span>
			</h1>
		</div>
		<nav class="flex-1 px-4 py-6 space-y-1.5">
			<div class="px-2 mb-3 text-[9px] font-bold tracking-[0.3em] text-zinc-500 uppercase">
				Core Systems
			</div>

			<a
				href="/"
				class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all"
			>
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"
					><path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6z"
					></path></svg
				>
				Overview
			</a>

			<a
				href="/logs"
				class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all"
			>
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"
					><path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"
					></path></svg
				>
				Log Explorer
			</a>

			<div class="px-2 mt-8 mb-3 text-[9px] font-bold tracking-[0.3em] text-zinc-500 uppercase">
				Operations
			</div>
			<a href="/alerts" class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all">
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
				Alerts & Rules
			</a>
			<a href="/deployments" class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all">
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
				Deployments
			</a>

			<div class="px-2 mt-8 mb-3 text-[9px] font-bold tracking-[0.3em] text-zinc-500 uppercase">
				Management
			</div>
			<a href="/settings/agents" class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all">
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065z"></path></svg>
				Agent Config
			</a>
			<a href="/settings/team" class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all">
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>
				Team & IAM
			</a>
			<a href="/settings/billing" class="group flex items-center px-3 py-2.5 text-zinc-400 hover:bg-white/5 hover:text-white rounded-md text-sm font-medium border-l-2 border-transparent transition-all">
				<svg class="w-4 h-4 mr-3 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z"></path></svg>
				Billing
			</a>
		</nav>
	</aside>

	<!-- Contenedor Derecho -->
	<div class="flex-1 flex flex-col min-w-0 relative z-10">
		<!-- Header Superior (Efecto Vidrio) -->
		<header
			class="h-16 bg-[#030303]/60 backdrop-blur-md border-b border-white/10 flex items-center justify-between px-8 z-10"
		>
			<div class="flex-1 flex items-center">
				<!-- Buscador Comando -->
				<button
					class="group flex items-center text-sm text-zinc-500 bg-[#0a0a0c] border border-white/10 rounded px-3 py-2 hover:border-blue-500/50 hover:bg-white/5 transition-all w-72 justify-between shadow-[inset_0_1px_0_0_rgba(255,255,255,0.05)]"
				>
					<span class="flex items-center text-zinc-400 font-mono text-xs"
						><span class="text-blue-500 mr-2">></span> system.search()</span
					>
					<kbd
						class="font-mono text-[9px] bg-white/10 px-1.5 py-0.5 rounded text-zinc-300 group-hover:bg-blue-500/20 group-hover:text-blue-400 transition-colors"
						>CTRL K</kbd
					>
				</button>
			</div>

			<div class="flex items-center gap-6">
				<!-- Ping Status -->
				<div class="flex items-center gap-2 font-mono text-[10px] text-zinc-500">
					HUB_LATENCY: <span class="text-emerald-400">12ms</span>
				</div>

				<div class="w-px h-4 bg-white/10"></div>

				<button class="relative text-zinc-400 hover:text-white transition-colors">
					<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"
						><path
							stroke-linecap="round"
							stroke-linejoin="round"
							stroke-width="2"
							d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"
						></path></svg
					>
					<span
						class="absolute top-0 right-0 w-2 h-2 bg-blue-500 rounded-full border-2 border-[#030303] shadow-[0_0_8px_rgba(59,130,246,0.8)]"
					></span>
				</button>

				<!-- Avatar Hexagonal o Cuadrado -->
				<div
					class="w-8 h-8 rounded-md bg-[#1a1a24] flex items-center justify-center text-xs font-bold text-white border border-white/10 cursor-pointer hover:border-blue-500/50 transition-all shadow-[inset_0_1px_0_0_rgba(255,255,255,0.1)]"
				>
					AD
				</div>
			</div>
		</header>

		<!-- Área Principal -->
		<main class="flex-1 overflow-y-auto relative flex flex-col">
			<!-- Resplandor superior sutil -->
			<div
				class="absolute top-0 left-1/4 w-1/2 h-32 bg-blue-500/10 blur-[100px] pointer-events-none"
			></div>

			<div class="relative z-10 max-w-[1400px] mx-auto w-full p-8 flex-1">
				<slot />
			</div>

			<footer
				class="border-t border-white/10 py-4 px-8 mt-auto flex justify-between items-center text-[10px] uppercase tracking-wider text-zinc-600 font-mono bg-[#030303]/80 backdrop-blur-md"
			>
				<div class="flex items-center gap-2">
					<!-- LED respirando -->
					<div class="relative flex h-1.5 w-1.5">
						<span
							class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"
						></span>
						<span class="relative inline-flex rounded-full h-1.5 w-1.5 bg-emerald-500"></span>
					</div>
					Systems Operational
				</div>
				<div class="flex gap-6">
					<a href="#" class="hover:text-zinc-300 transition-colors">API Docs</a>
					<a href="#" class="hover:text-zinc-300 transition-colors">Syslog</a>
					<span class="text-blue-500/50">BUILD 2.0.4-ENTERPRISE</span>
				</div>
			</footer>
		</main>
	</div>
</div>

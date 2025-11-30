<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FEDF-PS06: Capital Fund Investment Insights</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8;
            /* Subtle background pattern */
            background-image: url('data:image/svg+xml,%3Csvg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg"%3E%3Cg fill="none" fill-rule="evenodd"%3E%3Cg fill="%239bb8d6" fill-opacity="0.1"%3E%3Cpath d="M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z"/%3E%3C/g%3E%3C/g%3E%3C/svg%3E');
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-thumb { background: #90b3ff; border-radius: 10px; }
        ::-webkit-scrollbar-track { background: #e0e7ff; }
        
        .text-gradient {
            background: linear-gradient(90deg, #1d4ed8, #059669);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .text-logo-gradient {
            background: linear-gradient(90deg, #1d4ed8, #4f46e5);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .card-hover:hover {
            transform: translateY(-4px) scale(1.01);
            box-shadow: 0 15px 30px -5px rgba(29, 78, 216, 0.25), 0 8px 12px -6px rgba(29, 78, 216, 0.15);
            transition: all 0.3s ease-in-out;
        }
        .active-tab {
            border-color: #1d4ed8;
            color: #1d4ed8;
            font-weight: 600;
            background-color: #eef2ff;
        }
        .modal-backdrop {
            background-color: rgba(0, 0, 0, 0.7);
            z-index: 50;
        }
        .modal-content {
            z-index: 60;
            animation: fadeIn 0.3s ease-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95) translateY(-20px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        .hero-bg {
            background-image: linear-gradient(to right, rgba(255,255,255,0.95), rgba(255,255,255,0.85)), url('https://images.unsplash.com/photo-1621243805935-4ff7127e2832?q=80&w=2940&auto=format&fit=crop&ixlib=rb-4.0.3');
            background-size: cover;
            background-position: center;
        }
        /* Fade transition for view switching */
        .view-transition {
            transition: opacity 0.5s ease-in-out;
        }
    </style>
</head>
<body class="min-h-screen antialiased text-gray-800">

    <!-- ======================= -->
    <!-- VIEW 1: LOGIN PAGE      -->
    <!-- ======================= -->
    <div id="login-view" class="min-h-screen flex items-center justify-center p-4 view-transition">
        <div class="bg-white w-full max-w-md p-8 rounded-2xl shadow-2xl border border-gray-100">
            <div class="text-center mb-8">
                <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-indigo-50 mb-4">
                    <svg class="w-8 h-8 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                </div>
                <h1 class="text-3xl font-extrabold text-gray-900 tracking-tight">Capital <span class="text-logo-gradient">Fund</span></h1>
                <p class="text-gray-500 mt-2 text-sm">Secure Investment Intelligence Platform</p>
            </div>

            <form id="login-form" class="space-y-6">
                <div>
                    <label for="username" class="block text-sm font-medium text-gray-700">Username</label>
                    <input type="text" id="username" class="mt-1 block w-full px-4 py-3 bg-gray-50 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 transition" placeholder="Enter username" required>
                </div>
                <div>
                    <label for="password" class="block text-sm font-medium text-gray-700">Password</label>
                    <input type="password" id="password" class="mt-1 block w-full px-4 py-3 bg-gray-50 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 transition" placeholder="Enter password" required>
                </div>
                
                <div id="login-error" class="hidden text-sm text-red-600 bg-red-50 p-3 rounded-lg border border-red-100 flex items-center">
                    <svg class="w-4 h-4 mr-2 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    <span id="login-error-text">Invalid credentials.</span>
                </div>

                <button type="submit" id="login-btn" class="w-full flex justify-center py-3 px-4 border border-transparent rounded-lg shadow-sm text-sm font-semibold text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 transition-all transform hover:scale-[1.02]">
                    Sign In
                </button>
            </form>

            <div class="mt-6 text-center">
                <p class="text-xs text-gray-400">Demo Access: <strong>dhanush</strong> / <strong>123</strong> (Offline Supported)</p>
                <div class="mt-4 relative">
                    <div class="absolute inset-0 flex items-center">
                        <div class="w-full border-t border-gray-200"></div>
                    </div>
                    <div class="relative flex justify-center text-sm">
                        <span class="px-2 bg-white text-gray-500">Or</span>
                    </div>
                </div>
                <button onclick="handleGuestLogin()" class="mt-4 w-full flex justify-center py-2 px-4 border border-gray-300 rounded-lg shadow-sm text-sm font-medium text-gray-700 bg-white hover:bg-gray-50 transition">
                    Continue as Guest (Requires Network)
                </button>
            </div>
        </div>
    </div>

    <!-- ======================= -->
    <!-- VIEW 2: DASHBOARD APP   -->
    <!-- ======================= -->
    <div id="dashboard-view" class="hidden opacity-0 view-transition">
        
        <!-- Header & Navigation -->
        <header class="bg-white shadow-lg sticky top-0 z-10">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
                <div class="flex items-center space-x-4">
                    <div class="flex items-center space-x-2">
                        <svg class="w-8 h-8 text-indigo-700" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                        <h1 class="text-2xl font-extrabold text-gray-800"><span class="text-logo-gradient">Capital Fund</span></h1>
                    </div>
                    <div id="auth-status" class="text-xs text-gray-500 hidden sm:block">
                        <p>Status: <span id="user-status" class="font-semibold text-green-600">Active</span></p>
                        <p class="truncate max-w-[100px]">ID: <span id="user-id" class="font-mono text-xs">...</span></p>
                    </div>
                </div>
                <nav class="hidden md:flex space-x-6 text-sm font-medium">
                    <a href="#overview" class="text-gray-600 hover:text-indigo-600 transition duration-150 py-2">Overview</a>
                    <a href="#explorer" class="text-gray-600 hover:text-indigo-600 transition duration-150 py-2">Fund Explorer</a>
                    <a href="#roles" class="text-indigo-600 border-b-2 border-indigo-600 hover:border-indigo-700 transition duration-150 py-2">My Dashboard</a>
                </nav>
                <button onclick="signOutUser()" class="bg-red-50 text-red-600 border border-red-100 px-4 py-2 rounded-lg text-sm font-semibold hover:bg-red-100 transition duration-300">
                    Sign Out
                </button>
            </div>
        </header>

        <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">

            <!-- Hero Section -->
            <section id="overview" class="text-center py-20 bg-white rounded-xl shadow-xl mb-12 hero-bg">
                <p class="text-sm font-semibold uppercase text-indigo-600 mb-2 tracking-wide">Investment Perception & Selection</p>
                <h2 class="text-5xl lg:text-6xl font-extrabold tracking-tight mb-4 leading-snug">
                    Navigate Mutual Funds with <span class="text-gradient">Clarity and Confidence</span>
                </h2>
                <p class="text-xl text-gray-700 max-w-3xl mx-auto mb-10 leading-relaxed">
                    Understand the structure, assess the risks, and pinpoint the factors that drive smart investment decisions.
                </p>
                <a href="#explorer" class="inline-flex items-center justify-center px-8 py-4 border border-transparent text-lg font-medium rounded-full shadow-xl text-white bg-green-600 hover:bg-green-700 transition duration-300 transform hover:scale-105">
                    Start Exploring Funds
                    <svg class="ml-2 w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
                </a>
            </section>

            <!-- Fund Fundamentals -->
            <section id="education" class="py-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-8 pb-4 border-b-2 border-indigo-200">Mutual Fund Fundamentals</h3>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="bg-white p-6 rounded-xl shadow-lg transition duration-300 card-hover border-t-4 border-indigo-500">
                        <h4 class="text-xl font-semibold mb-3 text-indigo-800 flex items-center">Fund Structure</h4>
                        <p class="text-gray-600 text-sm leading-relaxed">Mutual funds pool money to purchase securities. Key structures include Open-Ended and Closed-Ended funds.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg transition duration-300 card-hover border-t-4 border-red-500">
                        <h4 class="text-xl font-semibold mb-3 text-red-800 flex items-center">Risk Assessment</h4>
                        <p class="text-gray-600 text-sm leading-relaxed">Evaluate market volatility, interest rate risk, and credit risk using tools like Beta and Standard Deviation.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg transition duration-300 card-hover border-t-4 border-green-500">
                        <h4 class="text-xl font-semibold mb-3 text-green-800 flex items-center">Selection Factors</h4>
                        <p class="text-gray-600 text-sm leading-relaxed">Selection depends on time horizon, financial goals, and risk tolerance. Analyze manager track records.</p>
                    </div>
                </div>
            </section>

            <!-- Fund Explorer -->
            <section id="explorer" class="py-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-8 pb-4 border-b-2 border-indigo-200">Fund Explorer & Comparison</h3>
                <div class="bg-white p-6 rounded-xl shadow-xl overflow-x-auto">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Fund Name</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Type</th>
                                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">NAV</th>
                                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">1Y Return</th>
                                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">Risk</th>
                                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">Action</th>
                            </tr>
                        </thead>
                        <tbody class="bg-white divide-y divide-gray-200">
                            <!-- Existing Fund 1 -->
                            <tr class="hover:bg-indigo-50/50" data-name="Global Tech Equity Fund" data-type="Equity - Large Cap" data-nav="$45.12" data-return="+18.45%" data-risk="High" data-description="Sector-focused fund investing in innovative technology companies like AI and Cloud Computing giants.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Global Tech Equity Fund</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Equity - Large Cap</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$45.12</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+18.45%</td>
                                <td class="px-6 py-4 text-sm text-right text-red-600">High</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>
                            
                            <!-- Existing Fund 2 -->
                            <tr class="hover:bg-indigo-50/50" data-name="Conservative Balanced Portfolio" data-type="Hybrid - Conservative" data-nav="$18.90" data-return="+6.70%" data-risk="Low" data-description="Low-volatility fund aiming for capital preservation with a 70/30 split between Debt and Equity.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Conservative Balanced Portfolio</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Hybrid - Conservative</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$18.90</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+6.70%</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600">Low</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 3: Index Fund -->
                            <tr class="hover:bg-indigo-50/50" data-name="S&P 500 Index Tracker" data-type="Index Fund" data-nav="$312.45" data-return="+12.30%" data-risk="Medium" data-description="Passively managed fund mirroring the S&P 500 index. Provides broad exposure to large-cap US companies.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">S&P 500 Index Tracker</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Index Fund</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$312.45</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+12.30%</td>
                                <td class="px-6 py-4 text-sm text-right text-yellow-600">Medium</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 4: Debt Fund -->
                            <tr class="hover:bg-indigo-50/50" data-name="Prime Corporate Bond Fund" data-type="Debt - Corporate" data-nav="$10.50" data-return="+5.25%" data-risk="Low" data-description="Invests in high-rated corporate bonds with stable interest payouts. Suitable for risk-averse investors seeking regular income.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Prime Corporate Bond Fund</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Debt - Corporate</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$10.50</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+5.25%</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600">Low</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 5: International -->
                            <tr class="hover:bg-indigo-50/50" data-name="Emerging Markets Opportunities" data-type="Equity - International" data-nav="$22.80" data-return="+15.60%" data-risk="Very High" data-description="Focuses on high-growth potential companies in developing economies like India, Brazil, and China. High risk, high reward.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Emerging Markets Opportunities</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Equity - International</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$22.80</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+15.60%</td>
                                <td class="px-6 py-4 text-sm text-right text-red-600">Very High</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 6: ESG Sectoral -->
                            <tr class="hover:bg-indigo-50/50" data-name="Sustainable Green Energy Fund" data-type="Equity - Sectoral (ESG)" data-nav="$35.15" data-return="+9.80%" data-risk="High" data-description="Invests exclusively in renewable energy, electric vehicles, and clean tech companies compliant with ESG standards.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Sustainable Green Energy Fund</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Equity - Sectoral (ESG)</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$35.15</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+9.80%</td>
                                <td class="px-6 py-4 text-sm text-right text-orange-500">High</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 7: Liquid Fund -->
                            <tr class="hover:bg-indigo-50/50" data-name="Overnight Liquid Cash Fund" data-type="Debt - Liquid" data-nav="$1002.10" data-return="+3.85%" data-risk="Very Low" data-description="Designed for extremely short-term parking of surplus cash. Invests in overnight securities with negligible risk.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Overnight Liquid Cash Fund</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Debt - Liquid</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$1002.10</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600 font-bold">+3.85%</td>
                                <td class="px-6 py-4 text-sm text-right text-green-600">Very Low</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                            <!-- New Fund 8: Mid Cap -->
                            <tr class="hover:bg-indigo-50/50" data-name="Alpha Mid-Cap Growth" data-type="Equity - Mid Cap" data-nav="$56.70" data-return="-2.40%" data-risk="High" data-description="Targeting medium-sized companies with potential to become tomorrow's market leaders. Currently facing short-term volatility.">
                                <td class="px-6 py-4 text-sm font-medium text-indigo-600">Alpha Mid-Cap Growth</td>
                                <td class="px-6 py-4 text-sm text-gray-500">Equity - Mid Cap</td>
                                <td class="px-6 py-4 text-sm text-right text-gray-900">$56.70</td>
                                <td class="px-6 py-4 text-sm text-right text-red-500 font-bold">-2.40%</td>
                                <td class="px-6 py-4 text-sm text-right text-orange-500">High</td>
                                <td class="px-6 py-4 text-right"><button onclick="showFundDetails(this)" class="text-indigo-600 hover:underline text-xs font-bold">Details</button></td>
                            </tr>

                        </tbody>
                    </table>
                </div>
            </section>

            <!-- Role Dashboard -->
            <section id="roles" class="py-12">
                <h3 class="text-3xl font-bold text-gray-800 mb-8 pb-4 border-b-2 border-indigo-200">Role-Based Dashboard</h3>
                <div class="flex border-b border-gray-200 mb-6 overflow-x-auto bg-white rounded-t-xl shadow-sm">
                    <button data-role="investor" class="tab-button flex-1 py-3 px-6 text-sm font-medium text-gray-600 border-b-2 border-transparent hover:border-indigo-300 transition active-tab">Investor</button>
                    <button data-role="advisor" class="tab-button flex-1 py-3 px-6 text-sm font-medium text-gray-600 border-b-2 border-transparent hover:border-indigo-300 transition">Advisor</button>
                    <button data-role="analyst" class="tab-button flex-1 py-3 px-6 text-sm font-medium text-gray-600 border-b-2 border-transparent hover:border-indigo-300 transition">Analyst</button>
                    <button data-role="admin" class="tab-button flex-1 py-3 px-6 text-sm font-medium text-gray-600 border-b-2 border-transparent hover:border-indigo-300 transition">Admin</button>
                </div>
                
                <div id="investor-content" class="tab-content bg-white p-8 rounded-b-xl shadow-xl">
                    <h4 class="text-2xl font-bold text-indigo-700 mb-2">Investor Dashboard</h4>
                    <p class="text-gray-600 mb-4">View your personal portfolio performance and track real-time NAV updates.</p>
                    <a href="#" class="inline-block bg-indigo-600 text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-indigo-700">View Portfolio</a>
                </div>
                <div id="advisor-content" class="tab-content bg-white p-8 rounded-b-xl shadow-xl hidden">
                    <h4 class="text-2xl font-bold text-green-700 mb-2">Advisor Portal</h4>
                    <p class="text-gray-600 mb-4">Manage client portfolios and generate suitability reports.</p>
                    <a href="#" class="inline-block bg-green-600 text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-green-700">Manage Clients</a>
                </div>
                <div id="analyst-content" class="tab-content bg-white p-8 rounded-b-xl shadow-xl hidden">
                    <h4 class="text-2xl font-bold text-yellow-700 mb-2">Data Console</h4>
                    <p class="text-gray-600 mb-4">Analyze market trends and export raw performance data.</p>
                    <a href="#" class="inline-block bg-yellow-600 text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-yellow-700">Run Analysis</a>
                </div>
                <div id="admin-content" class="tab-content bg-white p-8 rounded-b-xl shadow-xl hidden">
                    <h4 class="text-2xl font-bold text-red-700 mb-2">System Admin</h4>
                    <p class="text-gray-600 mb-4">User management and system configuration.</p>
                    <a href="#" class="inline-block bg-red-600 text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-red-700">Settings</a>
                </div>
            </section>

        </main>
    </div>

    <!-- Fund Details Modal -->
    <div id="fund-details-modal" class="hidden fixed inset-0 modal-backdrop flex items-center justify-center p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-lg modal-content" onclick="event.stopPropagation()">
            <div class="p-6">
                <h3 class="text-2xl font-bold text-gray-800 mb-1" id="detail-fund-name">Fund Name</h3>
                <span id="detail-fund-type" class="text-xs font-semibold px-2 py-1 bg-indigo-100 text-indigo-700 rounded-full">Type</span>
                <p id="detail-fund-description" class="text-gray-600 mt-4 text-sm bg-gray-50 p-3 rounded-lg"></p>
                <div class="grid grid-cols-2 gap-4 mt-4 text-sm">
                    <div><span class="text-gray-500">NAV:</span> <span id="detail-fund-nav" class="font-bold text-gray-900"></span></div>
                    <div><span class="text-gray-500">Return:</span> <span id="detail-fund-return" class="font-bold text-green-600"></span></div>
                    <div><span class="text-gray-500">Risk:</span> <span id="detail-fund-risk" class="font-bold text-red-600"></span></div>
                </div>
                <div class="mt-6 flex justify-end">
                    <button onclick="closeFundDetailsModal()" class="px-4 py-2 bg-gray-200 rounded-lg text-sm font-semibold hover:bg-gray-300 mr-2">Close</button>
                    <!-- Added ID here -->
                    <button id="invest-now-btn" class="px-4 py-2 bg-indigo-600 text-white rounded-lg text-sm font-semibold hover:bg-indigo-700">Invest Now</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Payment Portal Modal -->
    <div id="payment-modal" class="hidden fixed inset-0 modal-backdrop flex items-center justify-center p-4 z-[60]">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-md modal-content transform transition-all" onclick="event.stopPropagation()">
            <div class="bg-indigo-600 p-6 rounded-t-xl">
                <h3 class="text-2xl font-bold text-white mb-1">Secure Payment</h3>
                <p class="text-indigo-200 text-sm">Investing in <span id="pay-fund-name" class="font-semibold text-white">Fund Name</span></p>
            </div>
            
            <div class="p-6">
                <form id="payment-form">
                    
                    <!-- STEP 1: Details and OTP Initiation -->
                    <div id="payment-step-1-inputs" class="space-y-4">
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-gray-700 mb-1">Investment Amount (USD)</label>
                            <div class="relative rounded-md shadow-sm">
                                <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                                    <span class="text-gray-500 sm:text-sm">$</span>
                                </div>
                                <input type="number" id="investment-amount" required min="100" class="focus:ring-indigo-500 focus:border-indigo-500 block w-full pl-7 pr-12 sm:text-sm border-gray-300 rounded-md py-2 border" placeholder="100.00">
                            </div>
                        </div>

                        <div class="mb-6">
                            <label class="block text-sm font-medium text-gray-700 mb-2">Payment Method</label>
                            <div class="space-y-2">
                                <label class="flex items-center p-3 border border-gray-200 rounded-lg cursor-pointer hover:bg-gray-50">
                                    <input type="radio" name="payment-method" value="upi" class="h-4 w-4 text-indigo-600 focus:ring-indigo-500 border-gray-300" checked onchange="toggleUpiField(true)">
                                    <span class="ml-3 text-sm font-medium text-gray-900">UPI / Digital Wallet (OTP required)</span>
                                </label>
                                <label class="flex items-center p-3 border border-gray-200 rounded-lg cursor-pointer hover:bg-gray-50">
                                    <input type="radio" name="payment-method" value="card" class="h-4 w-4 text-indigo-600 focus:ring-indigo-500 border-gray-300" onchange="toggleUpiField(false)">
                                    <span class="ml-3 text-sm font-medium text-gray-900">Credit / Debit Card (No OTP)</span>
                                </label>
                                <label class="flex items-center p-3 border border-gray-200 rounded-lg cursor-pointer hover:bg-gray-50">
                                    <input type="radio" name="payment-method" value="netbanking" class="h-4 w-4 text-indigo-600 focus:ring-indigo-500 border-gray-300" onchange="toggleUpiField(false)">
                                    <span class="ml-3 text-sm font-medium text-gray-900">Net Banking (No OTP)</span>
                                </label>
                            </div>
                        </div>

                        <!-- UPI ID Input Field (Conditionally shown) -->
                        <div id="upi-input-container">
                            <label for="upi-id" class="block text-sm font-medium text-gray-700">UPI ID</label>
                            <input type="text" id="upi-id" class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-indigo-500 focus:border-indigo-500 transition" placeholder="example@bankname" required>
                            <p class="text-xs text-gray-500 mt-1">Required for UPI transactions.</p>
                        </div>
                        
                        <!-- Email for OTP -->
                        <div id="email-otp-container" class="mt-4">
                            <label for="user-email" class="block text-sm font-medium text-gray-700">Email for OTP / Receipt</label>
                            <input type="email" id="user-email" class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-indigo-500 focus:border-indigo-500 transition" value="demo@investor.com" required>
                            <p id="email-help-text" class="text-xs text-gray-500 mt-1">A receipt will be sent here. For UPI, the OTP is simulated on-screen.</p>
                        </div>
                    </div>

                    <!-- STEP 2: OTP Verification -->
                    <div id="payment-step-2-otp" class="hidden space-y-4">
                        <!-- Simulation Disclaimer -->
                        <div id="otp-simulation-disclaimer" class="p-4 text-sm bg-blue-100 text-blue-700 rounded-lg border border-blue-300 flex items-start">
                            <svg class="w-5 h-5 mr-2 mt-0.5 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd"></path></svg>
                            <div>
                                <span class="font-semibold">SIMULATION ALERT:</span> Since this is a demo environment, no email is sent. The required OTP is <span id="displayed-otp" class="font-extrabold text-blue-900 bg-blue-200 px-1 rounded"></span>. Please enter this code.
                            </div>
                        </div>

                        <div id="otp-status-message" class="p-3 text-sm bg-yellow-50 text-yellow-700 rounded-lg border border-yellow-200">
                            A 4-digit OTP has been generated for: <span id="otp-sent-to-email" class="font-semibold"></span>.
                        </div>
                        
                        <div>
                            <label for="otp-code" class="block text-sm font-medium text-gray-700">Enter OTP</label>
                            <input type="text" id="otp-code" maxlength="4" class="mt-1 block w-full px-4 py-2 text-center text-xl font-mono border border-gray-300 rounded-md focus:ring-indigo-500 focus:border-indigo-500 transition" placeholder="----" required>
                            <p id="otp-error" class="text-sm text-red-600 mt-2 hidden">Invalid OTP. Please check the code above.</p>
                        </div>
                        <div class="flex justify-between">
                            <button type="button" onclick="resendOtp()" class="text-sm text-indigo-600 hover:text-indigo-800 transition">Regenerate OTP</button>
                            <p class="text-xs text-gray-500">OTP is valid for 60s (Simulated)</p>
                        </div>
                    </div>

                    <div class="mt-6 flex justify-end space-x-3">
                        <button type="button" onclick="closePaymentModal()" id="cancel-pay-btn" class="px-4 py-2 border border-gray-300 rounded-lg text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none">Cancel</button>
                        <button type="submit" id="confirm-pay-btn" class="px-6 py-2 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500">
                            Send OTP / Confirm Payment
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- Firebase Logic -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged, signOut, setPersistence, browserSessionPersistence } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global environment variables (must be present even if empty/defaulted)
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        // --- OFFLINE/LOCAL AUTH CONSTANTS ---
        const LOCAL_DEMO_USER_KEY = 'cf_demo_user';
        const LOCAL_DEMO_USER_ID = 'OFFLINE-DEMO-2025';
        
        let app, auth;
        let currentSelectedFundName = "";
        let generatedOTP = ""; // Global variable to hold the simulated OTP

        // --- View Switching Logic ---
        const showLoginView = () => {
            document.getElementById('dashboard-view').classList.add('hidden', 'opacity-0');
            document.getElementById('login-view').classList.remove('hidden');
        };

        const showDashboardView = (user) => {
            document.getElementById('login-view').classList.add('hidden');
            const dash = document.getElementById('dashboard-view');
            dash.classList.remove('hidden');
            setTimeout(() => dash.classList.remove('opacity-0'), 50); // Fade in
            
            // Display User ID (first 6 chars for brevity unless it's the full offline ID)
            const displayId = user.uid === LOCAL_DEMO_USER_ID ? user.uid : user.uid.substring(0, 6) + '...';
            document.getElementById('user-id').textContent = displayId;
            
            // Set status based on the user object
            document.getElementById('user-status').textContent = user.statusOverride || (user.isAnonymous ? 'Guest (Online)' : 'Authenticated (Online)');
            
            // Adjust status color
            const statusEl = document.getElementById('user-status');
            statusEl.classList.remove('text-green-600', 'text-indigo-600', 'text-yellow-600');
            if (user.statusOverride && user.statusOverride.includes('Offline')) {
                statusEl.classList.add('text-yellow-600');
            } else if (user.isAnonymous) {
                 statusEl.classList.add('text-green-600');
            } else {
                 statusEl.classList.add('text-indigo-600');
            }
        };

        // Check if a local (offline) session exists
        const checkLocalAuth = () => {
            if (sessionStorage.getItem(LOCAL_DEMO_USER_KEY) === 'true') {
                console.log("Found local demo user session. Switching to dashboard.");
                // Manually show dashboard as a local session
                showDashboardView({ 
                    uid: LOCAL_DEMO_USER_ID, 
                    isAnonymous: true, 
                    statusOverride: 'Offline Demo' 
                });
                return true;
            }
            return false;
        };

        // --- Auth Handling ---
        const initApp = async () => {
            // 1. Check for existing local session first
            if (checkLocalAuth()) return;

            // 2. Proceed with Firebase initialization
            if (Object.keys(firebaseConfig).length === 0) {
                console.error("No Firebase Config. App can only run with local demo user.");
                // We don't initialize Firebase if config is missing, rely entirely on local storage/demo
                return;
            }
            
            try {
                app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                // Setting persistence ensures the session remains if the page is refreshed
                await setPersistence(auth, browserSessionPersistence); 

                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        console.log("User logged in via Firebase:", user.uid);
                        // If Firebase logs in, clear the local flag just in case, and show dashboard
                        sessionStorage.removeItem(LOCAL_DEMO_USER_KEY);
                        showDashboardView(user);
                    } else {
                        console.log("User logged out from Firebase. Checking local session.");
                        if (!checkLocalAuth()) {
                            showLoginView();
                        }
                    }
                });

                // Attempt to use custom token for initial login if available
                if (!auth.currentUser && initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                }
            } catch (e) {
                console.error("Firebase Initialization failed. Cannot proceed with online authentication:", e);
                // If init fails, the login view will remain, and the user must use the offline demo mode.
            }
        };

        // --- Login Page Form Logic ---
        const loginForm = document.getElementById('login-form');
        const loginError = document.getElementById('login-error');
        const loginBtn = document.getElementById('login-btn');

        loginForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            const u = document.getElementById('username').value;
            const p = document.getElementById('password').value;
            
            loginError.classList.add('hidden');
            loginBtn.textContent = "Processing...";
            loginBtn.disabled = true;

            if ((u === 'dhanush' && p === '123') || (u === 'admin' && p === 'admin')) {
                // --- OFFLINE SIMULATION SUCCESS FOR DEMO USER ---
                sessionStorage.setItem(LOCAL_DEMO_USER_KEY, 'true');
                showDashboardView({ 
                    uid: LOCAL_DEMO_USER_ID, 
                    isAnonymous: true, 
                    statusOverride: 'Offline Demo' 
                });
                // Reset button appearance
                loginBtn.textContent = "Sign In";
                loginBtn.disabled = false;
                return; 
            } else {
                // Standard Invalid Credential Delay
                setTimeout(() => {
                    loginError.classList.remove('hidden');
                    document.getElementById('login-error-text').textContent = "Invalid username or password.";
                    loginBtn.textContent = "Sign In";
                    loginBtn.disabled = false;
                }, 800); 
            }
        });

        window.handleGuestLogin = async () => {
            const btn = document.querySelector('button[onclick="handleGuestLogin()"]');
            btn.textContent = "Connecting...";
            try {
                if (!auth) throw new Error("Firebase Auth not initialized.");
                await signInAnonymously(auth);
            } catch (e) {
                // Fallback for network issues or Firebase initialization failure
                console.error("Guest login failed (Network/Init issue):", e.message); 
                
                // Switch to offline demo mode as a fallback
                sessionStorage.setItem(LOCAL_DEMO_USER_KEY, 'true');
                showDashboardView({ 
                    uid: LOCAL_DEMO_USER_ID, 
                    isAnonymous: true, 
                    statusOverride: 'Offline Demo (Fallback)' 
                });
            }
            btn.textContent = "Continue as Guest (Requires Network)";
        };

        window.signOutUser = async () => {
            // 1. Clear local session flag
            sessionStorage.removeItem(LOCAL_DEMO_USER_KEY);
            
            // 2. Attempt Firebase sign out only if initialized and user is active
            if (auth && auth.currentUser) {
                await signOut(auth).catch(e => {
                    console.error("Firebase Sign Out Failed:", e);
                });
            } else {
                // If we were only a local demo user, manually show login view
                showLoginView();
            }
        };

        // --- On Load Logic ---
        window.onload = () => {
            initApp();
            
            const tabs = document.querySelectorAll('.tab-button');
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    tabs.forEach(t => t.classList.remove('active-tab'));
                    document.querySelectorAll('.tab-content').forEach(c => c.classList.add('hidden'));
                    
                    tab.classList.add('active-tab');
                    const role = tab.getAttribute('data-role');
                    document.getElementById(role + '-content').classList.remove('hidden');
                });
            });
            // Initial toggle for UPI field
            toggleUpiField(true);
        };

        // --- Fund Details & Payment Logic (Unchanged from previous revision, only included for completeness) ---
        
        window.showFundDetails = (btn) => {
            const row = btn.closest('tr');
            const name = row.dataset.name;
            currentSelectedFundName = name; 

            document.getElementById('detail-fund-name').textContent = name;
            document.getElementById('detail-fund-type').textContent = row.dataset.type;
            document.getElementById('detail-fund-nav').textContent = row.dataset.nav;
            document.getElementById('detail-fund-return').textContent = row.dataset.return;
            
            const returnVal = row.dataset.return;
            const returnEl = document.getElementById('detail-fund-return');
            if (returnVal.includes('-')) {
                returnEl.classList.remove('text-green-600');
                returnEl.classList.add('text-red-500');
            } else {
                returnEl.classList.remove('text-red-500');
                returnEl.classList.add('text-green-600');
            }

            document.getElementById('detail-fund-risk').textContent = row.dataset.risk;
            document.getElementById('detail-fund-description').textContent = row.dataset.description;
            
            const investBtn = document.getElementById('invest-now-btn');
            investBtn.onclick = () => {
                window.closeFundDetailsModal();
                window.openPaymentModal(name);
            };

            document.getElementById('fund-details-modal').classList.remove('hidden');
        };
        
        window.closeFundDetailsModal = () => {
            document.getElementById('fund-details-modal').classList.add('hidden');
        };

        // --- Payment Portal Functions ---

        window.toggleUpiField = (isUpi) => {
            const upiContainer = document.getElementById('upi-input-container');
            const upiInput = document.getElementById('upi-id');
            const emailHelp = document.getElementById('email-help-text');
            const confirmBtn = document.getElementById('confirm-pay-btn');

            if (isUpi) {
                upiContainer.classList.remove('hidden');
                upiInput.setAttribute('required', 'true');
                emailHelp.innerHTML = 'A receipt will be sent here. For UPI, the OTP is <span class="font-semibold text-blue-800">simulated on-screen</span> in the next step.';
                confirmBtn.textContent = 'Send OTP & Initiate UPI Payment';
            } else {
                upiContainer.classList.add('hidden');
                upiInput.removeAttribute('required');
                emailHelp.textContent = 'A receipt will be sent to this email.';
                confirmBtn.textContent = 'Confirm Payment';
            }
        }

        window.openPaymentModal = (fundName) => {
            document.getElementById('pay-fund-name').textContent = fundName || currentSelectedFundName;
            document.getElementById('investment-amount').value = '1000'; // Default value for quick demo
            
            // Reset to Step 1
            document.getElementById('payment-step-1-inputs').classList.remove('hidden');
            document.getElementById('payment-step-2-otp').classList.add('hidden');
            document.getElementById('otp-code').value = '';
            document.getElementById('otp-error').classList.add('hidden');
            document.getElementById('confirm-pay-btn').classList.remove('bg-green-600', 'hover:bg-green-700');
            document.getElementById('confirm-pay-btn').classList.add('bg-indigo-600', 'hover:bg-indigo-700');
            toggleUpiField(true); // Default to UPI on open
            
            document.getElementById('payment-modal').classList.remove('hidden');
        };

        window.closePaymentModal = () => {
            document.getElementById('payment-modal').classList.add('hidden');
            document.getElementById('payment-form').reset();
            generatedOTP = ""; // Clear OTP
        };
        
        const generateOtp = () => {
            const otp = Math.floor(1000 + Math.random() * 9000).toString();
            generatedOTP = otp;
            document.getElementById('displayed-otp').textContent = otp; // Display OTP prominently
            return otp;
        };

        window.resendOtp = () => {
            const newOtp = generateOtp();
            const email = document.getElementById('user-email').value;
            document.getElementById('otp-error').classList.add('hidden');
            document.getElementById('otp-status-message').innerHTML = `A new OTP has been generated for: <span class="font-semibold">${email}</span>.`;
            document.getElementById('otp-code').value = '';
            console.log(`[SIMULATION] New OTP generated for transaction: ${newOtp}`);
        }

        document.getElementById('payment-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const form = e.target;
            const confirmBtn = document.getElementById('confirm-pay-btn');
            const paymentMethod = form.elements['payment-method'].value;

            if (document.getElementById('payment-step-1-inputs').classList.contains('hidden')) {
                // Step 2: OTP Verification
                verifyOtpAndComplete(confirmBtn, paymentMethod);
            } else {
                // Step 1: Initiate Payment
                initiatePayment(confirmBtn, paymentMethod);
            }
        });

        const initiatePayment = (btn, method) => {
            const amount = document.getElementById('investment-amount').value;
            const email = document.getElementById('user-email').value;
            
            // Check if amount is valid
            if (parseFloat(amount) < 100) {
                 // Custom message box logic (replacing alert)
                const modal = document.getElementById('payment-modal');
                const messageBox = document.createElement('div');
                messageBox.className = "fixed inset-0 flex items-center justify-center p-4 z-[70]";
                messageBox.innerHTML = `
                    <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-sm border-t-4 border-red-500">
                        <h4 class="font-bold text-lg text-red-700 mb-2">Investment Error</h4>
                        <p class="text-gray-600">Minimum investment amount is $100. Please adjust the amount and try again.</p>
                        <button onclick="this.parentNode.parentNode.remove()" class="mt-4 w-full bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700">Close</button>
                    </div>
                `;
                modal.appendChild(messageBox);
                return;
            }

            if (method === 'upi') {
                const upiId = document.getElementById('upi-id').value;
                if (!upiId) {
                    // Custom message box logic
                    const modal = document.getElementById('payment-modal');
                    const messageBox = document.createElement('div');
                    messageBox.className = "fixed inset-0 flex items-center justify-center p-4 z-[70]";
                    messageBox.innerHTML = `
                        <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-sm border-t-4 border-red-500">
                            <h4 class="font-bold text-lg text-red-700 mb-2">Missing Information</h4>
                            <p class="text-gray-600">Please enter a valid UPI ID to proceed with this payment method.</p>
                            <button onclick="this.parentNode.parentNode.remove()" class="mt-4 w-full bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700">Close</button>
                        </div>
                    `;
                    modal.appendChild(messageBox);
                    return;
                }
                
                btn.textContent = "Processing UPI Request...";
                btn.disabled = true;
                btn.classList.add('opacity-75', 'cursor-not-allowed');

                setTimeout(() => {
                    const otp = generateOtp();
                    
                    // Log to console for secondary reference
                    console.log(`\n--- TRANSACTION INITIATED (SIMULATED) ---`);
                    console.log(`Fund: ${currentSelectedFundName}`);
                    console.log(`Amount: $${amount}`);
                    console.log(`UPI ID: ${upiId}`);
                    console.log(`[REQUIRED OTP] Enter this code: ${otp}`);
                    console.log(`-----------------------------------------\n`);
                    
                    // Switch to Step 2
                    document.getElementById('payment-step-1-inputs').classList.add('hidden');
                    document.getElementById('payment-step-2-otp').classList.remove('hidden');
                    document.getElementById('otp-sent-to-email').textContent = email;
                    document.getElementById('otp-code').value = '';
                    document.getElementById('otp-error').classList.add('hidden');

                    btn.textContent = "Verify & Confirm Payment";
                    btn.disabled = false;
                    btn.classList.remove('opacity-75', 'cursor-not-allowed');

                }, 1500);

            } else {
                // Non-UPI/Non-OTP methods: Proceed directly to finalization
                finalizeTransaction(amount, method);
            }
        }

        const verifyOtpAndComplete = (btn, method) => {
            const enteredOtp = document.getElementById('otp-code').value;
            const amount = document.getElementById('investment-amount').value;
            const errorEl = document.getElementById('otp-error');
            
            errorEl.classList.add('hidden');

            if (enteredOtp === generatedOTP) {
                btn.textContent = "Verifying OTP...";
                btn.disabled = true;
                btn.classList.add('opacity-75', 'cursor-not-allowed');
                setTimeout(() => {
                    finalizeTransaction(amount, method);
                }, 1000);
            } else {
                errorEl.textContent = "Invalid OTP. Please ensure you are using the 4-digit code displayed above.";
                errorEl.classList.remove('hidden');
            }
        }

        const finalizeTransaction = (amount, method) => {
            const btn = document.getElementById('confirm-pay-btn');

            // Simulate Processing
            btn.textContent = "Processing Transaction...";
            btn.disabled = true;
            btn.classList.add('opacity-75', 'cursor-not-allowed');
            
            setTimeout(() => {
                // Success Simulation
                btn.textContent = "Transaction Complete";
                btn.classList.remove('bg-indigo-600', 'hover:bg-indigo-700');
                btn.classList.add('bg-green-600', 'hover:bg-green-700');
                
                setTimeout(() => {
                    
                    const transactionId = `TXN-${Math.floor(Math.random() * 1000000)}`;

                    // Log details
                    console.log(`--- TRANSACTION SUCCESS ---`);
                    console.log(`Fund: ${currentSelectedFundName}`);
                    console.log(`Amount Invested: $${amount}`);
                    console.log(`Payment Method: ${method.toUpperCase()}`);
                    console.log(`Transaction ID: ${transactionId}`);
                    console.log(`--------------------------`);

                    // Custom Success Message Box (replacing alert)
                    const modal = document.getElementById('payment-modal');
                    const messageBox = document.createElement('div');
                    messageBox.className = "fixed inset-0 flex items-center justify-center p-4 z-[70]";
                    messageBox.innerHTML = `
                        <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-sm border-t-4 border-green-500">
                            <h4 class="font-bold text-lg text-green-700 mb-2">Investment Successful!</h4>
                            <p class="text-gray-600 mb-1">You invested $${amount} in ${currentSelectedFundName}.</p>
                            <p class="text-xs text-gray-500">Receipt sent to email. Txn ID: ${transactionId}</p>
                            <button onclick="closePaymentModalAndRemoveMsg(this)" class="mt-4 w-full bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700">Done</button>
                        </div>
                    `;
                    modal.appendChild(messageBox);
                    
                }, 500);
            }, 1500);
        }

        // Helper function to handle closing modal and removing message box
        window.closePaymentModalAndRemoveMsg = (button) => {
            window.closePaymentModal();
            button.parentNode.parentNode.remove();
        }

    </script>
</body>
</html>

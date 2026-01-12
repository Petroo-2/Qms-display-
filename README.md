<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hanmak Queue System - Live Demo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .page { display: none; }
        .page.active { display: block; }
    </style>
</head>
<body class="bg-gray-50 font-sans">

    <!-- Navigation for Demo Purposes -->
    <nav class="bg-slate-800 text-white p-4 flex justify-center space-x-4">
        <button onclick="showPage('kiosk')" class="px-4 py-2 hover:bg-slate-700 rounded">1. Kiosk</button>
        <button onclick="showPage('waiting')" class="px-4 py-2 hover:bg-slate-700 rounded">2. Waiting Display</button>
        <button onclick="showPage('provider')" class="px-4 py-2 hover:bg-slate-700 rounded">3. Service Point</button>
        <button onclick="showPage('admin')" class="px-4 py-2 hover:bg-slate-700 rounded">4. Admin/Reports</button>
    </nav>

    <!-- 1. KIOSK PAGE -->
    <div id="kiosk" class="page active p-8 max-w-4xl mx-auto text-center">
        <h1 class="text-4xl font-bold mb-8 text-blue-900">Touch to Check-In</h1>
        <div class="grid grid-cols-2 gap-6">
            <button onclick="issueTicket('Teller', 'T')" class="p-12 bg-white shadow-xl rounded-2xl border-2 border-blue-500 hover:bg-blue-50">
                <span class="text-5xl block mb-4">💰</span>
                <span class="text-2xl font-bold">Banking Teller</span>
                <p class="text-gray-500">Deposits & Withdrawals</p>
            </button>
            <button onclick="issueTicket('Inquiry', 'I')" class="p-12 bg-white shadow-xl rounded-2xl border-2 border-green-500 hover:bg-green-50">
                <span class="text-5xl block mb-4">ℹ️</span>
                <span class="text-2xl font-bold">General Inquiry</span>
                <p class="text-gray-500">Customer Support & Info</p>
            </button>
        </div>
        <div id="printAlert" class="mt-8 hidden p-4 bg-green-100 text-green-800 rounded-lg font-bold text-xl animate-bounce">
            Printing Ticket: <span id="newTicketNo"></span>
        </div>
    </div>

    <!-- 2. WAITING DISPLAY -->
    <div id="waiting" class="page p-8 text-center bg-black h-screen text-white">
        <h2 class="text-3xl text-gray-400 mb-20">NOW SERVING</h2>
        <div class="flex flex-col items-center">
            <div id="displayNumber" class="text-[15rem] font-black text-yellow-400 leading-none">---</div>
            <div id="displayPoint" class="text-5xl mt-10 text-blue-400 uppercase tracking-widest">Please Wait...</div>
        </div>
    </div>

    <!-- 3. SERVICE POINT (PROVIDER) -->
    <div id="provider" class="page p-8 max-w-5xl mx-auto">
        <div class="bg-white p-6 rounded-xl shadow-lg border">
            <div class="flex justify-between items-center mb-8 border-b pb-4">
                <div>
                    <h2 class="text-2xl font-bold">Service Point: Window 01</h2>
                    <p class="text-gray-500">Provider: Alice Johnson</p>
                </div>
                <div class="text-right">
                    <span class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm font-bold">Online</span>
                </div>
            </div>

            <div class="grid grid-cols-3 gap-6">
                <div class="col-span-2 space-y-6">
                    <div class="bg-blue-50 p-8 rounded-xl border border-blue-200 text-center">
                        <p class="text-blue-600 font-bold uppercase tracking-wider mb-2">Current Customer</p>
                        <h3 id="currentServing" class="text-7xl font-black text-blue-900">NONE</h3>
                        <div class="mt-6 flex justify-center space-x-3">
                            <button onclick="updateStatus('Finished')" class="bg-green-600 text-white px-6 py-2 rounded-lg font-bold">Finish</button>
                            <button onclick="updateStatus('Recall')" class="bg-orange-500 text-white px-6 py-2 rounded-lg font-bold">Recall</button>
                            <button onclick="updateStatus('NoShow')" class="bg-red-600 text-white px-6 py-2 rounded-lg font-bold">No Show</button>
                        </div>
                    </div>
                    <button onclick="callNext()" class="w-full py-6 bg-blue-800 text-white text-3xl font-bold rounded-xl shadow-lg hover:bg-blue-700">GET NEXT NUMBER</button>
                </div>
                
                <div class="bg-gray-100 p-4 rounded-xl">
                    <h4 class="font-bold mb-4 border-b pb-2">Waiting Queue (3)</h4>
                    <ul class="space-y-2" id="queueList">
                        <li class="bg-white p-2 rounded shadow-sm flex justify-between"><span>T002</span><span class="text-xs text-gray-400">4 mins ago</span></li>
                        <li class="bg-white p-2 rounded shadow-sm flex justify-between"><span>I001</span><span class="text-xs text-gray-400">7 mins ago</span></li>
                    </ul>
                    <button onclick="showTransfer()" class="mt-6 w-full py-2 border-2 border-blue-800 text-blue-800 font-bold rounded">Transfer Number</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 4. ADMIN & ANALYTICS -->
    <div id="admin" class="page p-8 max-w-6xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">Performance Dashboard</h2>
        <div class="grid grid-cols-3 gap-6 mb-8">
            <div class="bg-white p-6 rounded-xl shadow border-l-8 border-blue-500">
                <p class="text-gray-500">Customers Served</p>
                <h4 class="text-4xl font-bold">124</h4>
            </div>
            <div class="bg-white p-6 rounded-xl shadow border-l-8 border-green-500">
                <p class="text-gray-500">Avg. Wait Time</p>
                <h4 class="text-4xl font-bold">08:22</h4>
            </div>
            <div class="bg-white p-6 rounded-xl shadow border-l-8 border-orange-500">
                <p class="text-gray-500">Avg. Service Time</p>
                <h4 class="text-4xl font-bold">05:45</h4>
            </div>
        </div>
        <div class="bg-white p-6 rounded-xl shadow border">
            <div class="flex justify-between mb-4">
                <h3 class="text-xl font-bold">Service Point Analytics</h3>
                <button class="bg-blue-800 text-white px-4 py-2 rounded">Download FastReport (PDF)</button>
            </div>
            <table class="w-full text-left">
                <thead>
                    <tr class="bg-gray-50">
                        <th class="p-3">Service Point</th>
                        <th class="p-3">Provider</th>
                        <th class="p-3">Completed</th>
                        <th class="p-3">Avg. Wait</th>
                    </tr>
                </thead>
                <tbody>
                    <tr class="border-t">
                        <td class="p-3">Window 01</td>
                        <td class="p-3">Alice Johnson</td>
                        <td class="p-3">45</td>
                        <td class="p-3">07:12</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <script>
        let queue = ['T001', 'T002', 'I001'];
        let current = null;

        function showPage(id) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(id).classList.add('active');
        }

        function issueTicket(service, prefix) {
            const num = Math.floor(Math.random() * 900) + 100;
            const tNode = prefix + num;
            queue.push(tNode);
            document.getElementById('newTicketNo').innerText = tNode;
            document.getElementById('printAlert').classList.remove('hidden');
            setTimeout(() => document.getElementById('printAlert').classList.add('hidden'), 3000);
            updateQueueDisplay();
        }

        function callNext() {
            if (queue.length > 0) {
                current = queue.shift();
                document.getElementById('currentServing').innerText = current;
                document.getElementById('displayNumber').innerText = current;
                document.getElementById('displayPoint').innerText = "Go to Window 01";
                updateQueueDisplay();
            }
        }

        function updateStatus(status) {
            if (!current) return;
            alert("Ticket " + current + " marked as " + status);
            current = null;
            document.getElementById('currentServing').innerText = "NONE";
        }

        function updateQueueDisplay() {
            const list = document.getElementById('queueList');
            list.innerHTML = queue.map(t => `<li class="bg-white p-2 rounded shadow-sm flex justify-between"><span>${t}</span><span class="text-xs text-gray-400">Just now</span></li>`).join('');
        }
    </script>
</body>
</html>

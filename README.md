<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Professional Dashboard</title>
  <script src="https://cdn.tailwindcss.com"></script>
 
</head>
<body class="bg-gray-100 text-gray-800">

  
  <aside id="sidebar" class="fixed top-0 left-0 h-full w-64 bg-blue-800 text-white transform -translate-x-full md:translate-x-0 transition-transform duration-300 ease-in-out overflow-y-auto z-20">
    <div class="p-6 text-2xl font-bold border-b border-blue-700">
      Dashboard
    </div>
    <nav class="mt-6">
      <a href="#" class="block py-3 px-6 hover:bg-blue-700 transition-colors">Home</a>
      <a href="#" class="block py-3 px-6 hover:bg-blue-700 transition-colors">Analytics</a>
      <a href="#" class="block py-3 px-6 hover:bg-blue-700 transition-colors">Reports</a>
      <a href="#" class="block py-3 px-6 hover:bg-blue-700 transition-colors">Settings</a>
    </nav>
  </aside>

  
  <div class="md:hidden flex items-center justify-between bg-blue-800 text-white p-4">
    <span class="text-xl font-bold">Dashboard</span>
    <button id="menu-btn" class="text-white focus:outline-none">
      &#9776;
    </button>
  </div>


  <main class="md:ml-64 p-6 transition-all duration-300">
    <h1 class="text-3xl font-bold mb-6">Welcome to Your Dashboard</h1>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Users</h2>
        <p class="text-gray-600">1,234 Active Users</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Sales</h2>
        <p class="text-gray-600">$12,345 Revenue</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Performance</h2>
        <p class="text-gray-600">85% Goal Completion</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Messages</h2>
        <p class="text-gray-600">23 New Messages</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Tasks</h2>
        <p class="text-gray-600">12 Pending Tasks</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition-shadow">
        <h2 class="text-xl font-semibold mb-2">Notifications</h2>
        <p class="text-gray-600">5 New Alerts</p>
      </div>
    </div>
  </main>

  
  <script>
    const sidebar = document.getElementById('sidebar');
    const menuBtn = document.getElementById('menu-btn');

    menuBtn.addEventListener('click', () => {
      sidebar.classList.toggle('-translate-x-full');
    });

    // Close sidebar when clicking outside on mobile
    window.addEventListener('click', (e) => {
      if(window.innerWidth < 768 && !sidebar.contains(e.target) && !menuBtn.contains(e.target)) {
        sidebar.classList.add('-translate-x-full');
      }
    });
  </script>
</body>
</html>

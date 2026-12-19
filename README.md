<!DOCTYPE html>
<html lang="en" class="">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Springdale Job Corps Center — Student Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            parchment: '#f7f5f0',
            ruby: {
              50: '#fff1f2',
              100: '#ffe4e6',
              200: '#fecdd3',
              300: '#fda4af',
              700: '#be123c',
              800: '#9f1239',
              900: '#881337',
              950: '#4c0519'
            }
          }
        }
      }
    };
  </script>
</head>
<body class="bg-parchment dark:bg-stone-950 text-stone-900 dark:text-stone-100 min-h-screen flex flex-col transition-colors duration-200">
  <!-- Sticky Header + h-11 Notice Ribbon -->
  <header class="sticky top-0 z-30 bg-white/95 dark:bg-stone-900/95 backdrop-blur border-b border-stone-200 dark:border-stone-800">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between gap-4">
      <div class="flex items-center gap-3 min-w-0">
        <img src="479.png" alt="Springdale Job Corps Center" class="h-10 w-10 object-contain shrink-0 rounded-xl border border-stone-200 dark:border-stone-700 bg-white p-0.5" />
        <div class="min-w-0">
          <div class="font-semibold text-sm sm:text-base truncate tracking-tight">Springdale Student Portal</div>
          <div class="text-xs text-stone-500 dark:text-stone-400 truncate">Job Corps Center &middot; Field Guide &amp; Daily Utility</div>
        </div>
      </div>
      <div class="flex items-center gap-2 shrink-0">
        <button id="darkModeToggle" type="button" aria-label="Toggle dark mode" class="px-3 py-1.5 text-xs sm:text-sm rounded-full border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 hover:bg-stone-100 dark:hover:bg-stone-700 font-medium">
          Dark Mode
        </button>
        <span id="adminBadge" class="hidden text-xs px-2.5 py-1 rounded-full bg-ruby-100 dark:bg-ruby-950/60 text-ruby-800 dark:text-ruby-300 font-medium border border-ruby-200 dark:border-ruby-800">Admin</span>
        <button id="authBtn" type="button" class="px-3.5 py-1.5 text-xs sm:text-sm rounded-full bg-ruby-800 hover:bg-ruby-900 text-white font-medium transition-colors">
          Admin Login
        </button>
      </div>
    </div>

    <!-- h-11 Notice Ribbon -->
    <div class="h-11 bg-ruby-50 dark:bg-ruby-950/60 border-t border-ruby-200 dark:border-ruby-900/70 px-4 flex items-center justify-between gap-3">
      <div id="noticeRibbon" class="text-xs sm:text-sm text-ruby-900 dark:text-ruby-200 font-medium truncate flex-1">
        Loading campus notices...
      </div>
      <div id="ribbonAdminControls" class="hidden items-center gap-1.5 shrink-0">
        <button id="ribbonAddBtn" type="button" class="px-2 py-0.5 text-[11px] rounded-md bg-ruby-800 text-white hover:bg-ruby-900">Add</button>
        <button id="ribbonEditBtn" type="button" class="px-2 py-0.5 text-[11px] rounded-md border border-ruby-300 dark:border-ruby-700 bg-white dark:bg-stone-900 text-ruby-800 dark:text-ruby-200">Edit</button>
        <button id="ribbonDelBtn" type="button" class="px-2 py-0.5 text-[11px] rounded-md border border-red-300 dark:border-red-800 bg-white dark:bg-stone-900 text-red-700 dark:text-red-300">Delete</button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl w-full mx-auto px-4 py-6 flex-1 space-y-6">
    <!-- Hero / Today Welcome Banner -->
    <section class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-3xl p-5 sm:p-6 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-5">
      <div class="space-y-1.5">
        <p class="text-xs font-semibold text-ruby-800 dark:text-ruby-300 uppercase tracking-widest">Campus Field Guide</p>
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">Welcome to Springdale</h1>
        <p class="text-sm text-stone-600 dark:text-stone-400 max-w-2xl">
          Your daily itinerary for trades, academics, campus events, student support resources, and the full staff directory.
        </p>
      </div>
      <div class="flex flex-wrap gap-2">
        <button type="button" data-nav="schedule" class="quick-nav px-4 py-2 rounded-full bg-ruby-800 text-white text-sm font-medium hover:bg-ruby-900">My Day</button>
        <button type="button" data-nav="events" class="quick-nav px-4 py-2 rounded-full bg-stone-100 dark:bg-stone-800 text-stone-800 dark:text-stone-200 text-sm font-medium hover:bg-stone-200 dark:hover:bg-stone-700">Events</button>
        <button type="button" data-nav="resources" class="quick-nav px-4 py-2 rounded-full bg-stone-100 dark:bg-stone-800 text-stone-800 dark:text-stone-200 text-sm font-medium hover:bg-stone-200 dark:hover:bg-stone-700">Support &amp; Resources</button>
        <button type="button" data-nav="staff" class="quick-nav px-4 py-2 rounded-full bg-stone-100 dark:bg-stone-800 text-stone-800 dark:text-stone-200 text-sm font-medium hover:bg-stone-200 dark:hover:bg-stone-700">Staff (<span id="statStaffInline">64</span>)</button>
        <button type="button" data-nav="notices" class="quick-nav px-4 py-2 rounded-full bg-stone-100 dark:bg-stone-800 text-stone-800 dark:text-stone-200 text-sm font-medium hover:bg-stone-200 dark:hover:bg-stone-700">Notices</button>
      </div>
    </section>

    <!-- Admin-only Toolbar -->
    <section id="adminToolbar" class="hidden bg-white dark:bg-stone-900 border border-ruby-200 dark:border-ruby-800 rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
      <div class="flex flex-wrap items-center gap-2">
        <button id="saveBatchBtn" type="button" class="px-3.5 py-1.5 text-sm rounded-xl bg-ruby-800 text-white hover:bg-ruby-900 font-medium">Save All Changes</button>
        <button id="openNoticesModalBtn" type="button" class="px-3 py-1.5 text-sm rounded-xl border border-stone-300 dark:border-stone-700 hover:bg-stone-50 dark:hover:bg-stone-800">Notices Manager</button>
        <button id="openAdminsModalBtn" type="button" class="px-3 py-1.5 text-sm rounded-xl border border-stone-300 dark:border-stone-700 hover:bg-stone-50 dark:hover:bg-stone-800">Admins Manager</button>
        <button id="openCloudConfigBtn" type="button" class="px-3 py-1.5 text-sm rounded-xl border border-stone-300 dark:border-stone-700 hover:bg-stone-50 dark:hover:bg-stone-800">Cloud Config</button>
      </div>
      <div id="diagStatus" class="text-xs text-stone-600 dark:text-stone-400 font-mono">Dirty: none | Max Doc: 0 B</div>
    </section>

    <!-- 2-Column Split Layout -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Main Column -->
      <section class="lg:col-span-8 bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-3xl p-4 sm:p-6 shadow-sm space-y-4">
        <!-- Tabs + Controls -->
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-stone-100 dark:border-stone-800 pb-3">
          <nav class="flex flex-wrap gap-1.5" aria-label="Portal sections">
            <button data-tab="schedule" class="tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-ruby-800 text-white">My Day</button>
            <button data-tab="events" class="tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300">Events</button>
            <button data-tab="staff" class="tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300">Staff</button>
            <button data-tab="resources" class="tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300">Resources</button>
            <button data-tab="notices" class="tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300">Notices</button>
          </nav>
          <div class="flex flex-wrap items-center gap-2">
            <input id="searchInput" type="search" placeholder="Search..." class="rounded-full border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3.5 py-1.5 text-sm w-44 sm:w-52" />
            <button id="viewToggleBtn" type="button" class="px-3 py-1.5 text-sm rounded-full border border-stone-300 dark:border-stone-700 hover:bg-stone-50 dark:hover:bg-stone-800">List View</button>
            <button id="addEntryBtn" type="button" class="hidden px-3.5 py-1.5 text-sm rounded-full bg-stone-900 dark:bg-stone-100 text-white dark:text-stone-900 font-medium">Add Entry</button>
          </div>
        </div>

        <!-- Horizontal Department/Category Filter Rail -->
        <div id="filterRail" class="flex items-center gap-2 overflow-x-auto pb-1"></div>

        <!-- Dynamic Feed -->
        <div id="contentContainer"></div>
      </section>

      <!-- Sticky Inspector / Sidebar Column -->
      <aside class="lg:col-span-4 lg:sticky lg:top-32 space-y-4">
        <!-- Selected Item Inspector -->
        <div id="inspectorCard" class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-3xl p-5 shadow-sm space-y-2">
          <div class="text-xs font-semibold uppercase tracking-wider text-ruby-800 dark:text-ruby-300">Item Inspector</div>
          <h2 id="inspectorTitle" class="text-base font-semibold">Select any item</h2>
          <p id="inspectorMeta" class="text-xs text-stone-500 dark:text-stone-400">Click a schedule block, event, staff member, resource, or notice to inspect details here.</p>
          <p id="inspectorBody" class="text-sm text-stone-700 dark:text-stone-300 leading-relaxed"></p>
        </div>

        <!-- Campus Snapshot -->
        <div class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-3xl p-5 shadow-sm space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-semibold">Campus Snapshot</h2>
            <span class="text-xs text-stone-500 dark:text-stone-400">Live</span>
          </div>
          <dl class="grid grid-cols-2 gap-2.5 text-sm">
            <div class="rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <dt class="text-xs text-stone-500 dark:text-stone-400">Day Blocks</dt>
              <dd id="statSchedule" class="text-lg font-bold">0</dd>
            </div>
            <div class="rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <dt class="text-xs text-stone-500 dark:text-stone-400">Events</dt>
              <dd id="statEvents" class="text-lg font-bold">0</dd>
            </div>
            <div class="rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <dt class="text-xs text-stone-500 dark:text-stone-400">Staff</dt>
              <dd id="statStaff" class="text-lg font-bold">0</dd>
            </div>
            <div class="rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <dt class="text-xs text-stone-500 dark:text-stone-400">Active Notices</dt>
              <dd id="statNotices" class="text-lg font-bold">0</dd>
            </div>
          </dl>
          <div class="text-xs text-stone-500 dark:text-stone-400">Resources posted: <span id="statResources" class="font-semibold text-stone-800 dark:text-stone-200">0</span></div>
        </div>

        <!-- Student Checklists -->
        <div class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-3xl p-5 shadow-sm space-y-2.5">
          <h2 class="text-sm font-semibold">Student Checklists</h2>
          <ul class="space-y-2 text-xs text-stone-700 dark:text-stone-300">
            <li class="flex items-start gap-2 rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <span class="font-bold text-ruby-800 dark:text-ruby-300">CTT</span>
              <span>Trade PPE &amp; tool sign-out before leaving the shop bay.</span>
            </li>
            <li class="flex items-start gap-2 rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <span class="font-bold text-ruby-800 dark:text-ruby-300">CTS</span>
              <span>Review resume &amp; transition goals with your counselor.</span>
            </li>
            <li class="flex items-start gap-2 rounded-2xl bg-parchment dark:bg-stone-800 p-3">
              <span class="font-bold text-ruby-800 dark:text-ruby-300">Dorm</span>
              <span>Evening accountability &amp; pass requests at North/South Hall.</span>
            </li>
          </ul>
        </div>
      </aside>
    </div>
  </main>

  <footer class="border-t border-stone-200 dark:border-stone-800 bg-white dark:bg-stone-900 py-4 text-center text-xs text-stone-500 dark:text-stone-400">
    Springdale Job Corps Center &middot; 12/19/2026
  </footer>

  <!-- Modals -->
  <dialog id="loginModal" class="rounded-3xl p-6 border border-stone-200 dark:border-stone-700 bg-white dark:bg-stone-900 text-stone-900 dark:text-stone-100 shadow-2xl w-full max-w-sm backdrop:bg-stone-950/60">
    <form id="loginForm" class="space-y-4">
      <h2 class="text-base font-semibold">Admin Login</h2>
      <label class="block text-sm">
        <span class="text-stone-700 dark:text-stone-300">Username</span>
        <input id="loginUsername" type="text" required autocomplete="username" class="mt-1 w-full rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
      </label>
      <label class="block text-sm">
        <span class="text-stone-700 dark:text-stone-300">Password</span>
        <input id="loginPassword" type="password" required autocomplete="current-password" class="mt-1 w-full rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
      </label>
      <p id="loginError" class="hidden text-xs text-red-600 dark:text-red-400"></p>
      <div class="flex justify-end gap-2">
        <button type="button" id="cancelLoginBtn" class="px-3 py-1.5 text-sm rounded-xl border border-stone-300 dark:border-stone-700">Cancel</button>
        <button type="submit" class="px-4 py-1.5 text-sm rounded-xl bg-ruby-800 text-white hover:bg-ruby-900">Sign In</button>
      </div>
    </form>
  </dialog>

  <dialog id="entryModal" class="rounded-3xl p-6 border border-stone-200 dark:border-stone-700 bg-white dark:bg-stone-900 text-stone-900 dark:text-stone-100 shadow-2xl w-full max-w-md backdrop:bg-stone-950/60">
    <form id="entryForm" class="space-y-3">
      <h2 id="entryModalTitle" class="text-base font-semibold">Entry</h2>
      <input id="entryId" type="hidden" />
      <label class="block text-sm">
        <span class="text-stone-700 dark:text-stone-300">Title / Name</span>
        <input id="entryTitle" type="text" required class="mt-1 w-full rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
      </label>
      <label class="block text-sm">
        <span class="text-stone-700 dark:text-stone-300">Time or Role / Department</span>
        <input id="entryDept" type="text" placeholder="e.g. 08:00 AM / CTT" class="mt-1 w-full rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
      </label>
      <label class="block text-sm">
        <span class="text-stone-700 dark:text-stone-300">Details</span>
        <textarea id="entryBody" rows="3" class="mt-1 w-full rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm"></textarea>
      </label>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" id="cancelEntryBtn" class="px-3 py-1.5 text-sm rounded-xl border border-stone-300 dark:border-stone-700">Cancel</button>
        <button type="submit" class="px-4 py-1.5 text-sm rounded-xl bg-ruby-800 text-white hover:bg-ruby-900">Save</button>
      </div>
    </form>
  </dialog>

  <dialog id="noticesModal" class="rounded-3xl p-6 border border-stone-200 dark:border-stone-700 bg-white dark:bg-stone-900 text-stone-900 dark:text-stone-100 shadow-2xl w-full max-w-2xl backdrop:bg-stone-950/60">
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-semibold">Notices Manager</h2>
        <button type="button" id="closeNoticesBtn" class="text-sm text-stone-500 hover:text-stone-800 dark:hover:text-stone-200">Close</button>
      </div>
      <form id="noticeForm" class="grid sm:grid-cols-3 gap-2">
        <input id="noticeId" type="hidden" />
        <input id="noticeTitle" type="text" required placeholder="Notice title" class="rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
        <input id="noticeBody" type="text" placeholder="Message" class="rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
        <button type="submit" class="rounded-xl bg-ruby-800 text-white px-3 py-2 text-sm hover:bg-ruby-900">Save Notice</button>
      </form>
      <div id="noticesList" class="divide-y divide-stone-200 dark:divide-stone-800 border border-stone-200 dark:border-stone-800 rounded-xl max-h-80 overflow-y-auto"></div>
    </div>
  </dialog>

  <dialog id="adminsModal" class="rounded-3xl p-6 border border-stone-200 dark:border-stone-700 bg-white dark:bg-stone-900 text-stone-900 dark:text-stone-100 shadow-2xl w-full max-w-lg backdrop:bg-stone-950/60">
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-semibold">Admins Manager</h2>
        <button type="button" id="closeAdminsBtn" class="text-sm text-stone-500 hover:text-stone-800 dark:hover:text-stone-200">Close</button>
      </div>
      <form id="adminCreateForm" class="grid sm:grid-cols-3 gap-2">
        <input id="newAdminUser" type="text" required placeholder="Username" class="rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
        <input id="newAdminPass" type="password" required placeholder="Password" class="rounded-xl border border-stone-300 dark:border-stone-700 bg-white dark:bg-stone-800 px-3 py-2 text-sm" />
        <button type="submit" class="rounded-xl bg-ruby-800 text-white px-3 py-2 text-sm hover:bg-ruby-900">Add Admin</button>
      </form>
      <div id="adminsList" class="divide-y divide-stone-200 dark:divide-stone-800 border border-stone-200 dark:border-stone-800 rounded-xl max-h-60 overflow-y-auto"></div>
    </div>
  </dialog>

  <dialog id="cloudConfigModal" class="rounded-3xl p-6 border border-stone-200 dark:border-stone-700 bg-white dark:bg-stone-900 text-stone-900 dark:text-stone-100 shadow-2xl w-full max-w-lg backdrop:bg-stone-950/60">
    <div class="space-y-3">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-semibold">Cloud Config</h2>
        <button type="button" id="closeCloudConfigBtn" class="text-sm text-stone-500 hover:text-stone-800 dark:hover:text-stone-200">Close</button>
      </div>
      <pre id="cloudConfigText" class="bg-stone-950 text-stone-100 text-xs p-4 rounded-xl overflow-x-auto"></pre>
    </div>
  </dialog>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.1.0/firebase-app.js";
    import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.1.0/firebase-auth.js";
    import { getFirestore, doc, onSnapshot, writeBatch, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.1.0/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyB1alLSP4KAnWtKvEBKt-tQg-QG75n-AVs",
      authDomain: "ball-54047.firebaseapp.com",
      projectId: "ball-54047",
      storageBucket: "ball-54047.firebasestorage.app",
      messagingSenderId: "189226278039",
      appId: "1:189226278039:web:51bab8081a2b5f18f61dd2"
    };

    const INITIAL_SCHEDULE = [
      { id: "sch-1", title: "Morning Accountability & Breakfast", role: "06:30 – 07:45 AM", dept: "Residential", body: "Check in with dorm staff and head to the dining hall." },
      { id: "sch-2", title: "Morning Trade (CTT) / Academics", role: "08:00 – 11:30 AM", dept: "CTT", body: "Report to assigned shop bay or academic classroom." },
      { id: "sch-3", title: "Lunch Break", role: "11:30 AM – 12:15 PM", dept: "Food Services", body: "Cafeteria open for all students." },
      { id: "sch-4", title: "Afternoon Trade (CTT) / CTS", role: "12:15 – 03:30 PM", dept: "Education", body: "Continue hands-on shop work or Career Transition Services." },
      { id: "sch-5", title: "Dinner & Recreation", role: "05:00 – 08:30 PM", dept: "Student Services", body: "Gym, rec center, and study tables open." }
    ];

    const INITIAL_EVENTS = [
      { id: "evt-1", title: "Campus Town Hall", role: "Friday · 02:00 PM", dept: "Administration", body: "Monthly updates in the main auditorium." },
      { id: "evt-2", title: "Resume & Interview Workshop", role: "Wednesday · 01:30 PM", dept: "CTS", body: "Bring your draft resume to the Career Center." }
    ];

    const INITIAL_RESOURCES = [
      { id: "res-1", title: "Weekend Pass Request Form", role: "Student Services", dept: "Residential", body: "Submit by Thursday at 3:00 PM at North or South Hall." },
      { id: "res-2", title: "Health & Wellness Walk-In Hours", role: "Mon–Fri · 08:00 AM – 04:00 PM", dept: "Health", body: "Nurse station and counseling appointments." }
    ];

    const INITIAL_NOTICES = [
      { id: "not-1", title: "Welcome to the Springdale Portal", body: "Check your daily trade schedule and campus events here.", active: true, pinned: true }
    ];

    const INITIAL_STAFF = [
      ["01", "Center Director", "Administration"], ["02", "Deputy Center Director", "Administration"],
      ["03", "Business & Community Liaison", "Administration"], ["04", "Finance & Accounting Manager", "Finance"],
      ["05", "Procurement Specialist", "Finance"], ["06", "Human Resources Coordinator", "Human Resources"],
      ["07", "Safety & Security Officer", "Safety"], ["08", "Facilities Maintenance Supervisor", "Facilities"],
      ["09", "Lead Campus Electrician", "Facilities"], ["10", "HVAC Technician", "Facilities"],
      ["11", "Admissions Counselor", "Admissions"], ["12", "Admissions Recruiter", "Admissions"],
      ["13", "Career Transition Specialist", "CTS"], ["14", "Work-Based Learning Coordinator", "CTS"],
      ["15", "Academic Manager", "Education"], ["16", "Math Instructor", "Education"],
      ["17", "Reading / ELA Instructor", "Education"], ["18", "GED / High School Diploma Instructor", "Education"],
      ["19", "ESL Instructor", "Education"], ["20", "Special Education Specialist", "Education"],
      ["21", "Career Technical Training Manager", "CTT"], ["22", "Carpentry Instructor", "CTT"],
      ["23", "Electrical Trades Instructor", "CTT"], ["24", "Plumbing Instructor", "CTT"],
      ["25", "Welding Instructor", "CTT"], ["26", "Automotive Technology Instructor", "CTT"],
      ["27", "Culinary Arts Instructor", "CTT"], ["28", "Certified Nurse Aide (CNA) Instructor", "CTT"],
      ["29", "Medical Assistant Instructor", "CTT"], ["30", "IT / Office Administration Instructor", "CTT"],
      ["31", "Solar / Green Tech Instructor", "CTT"], ["32", "Heavy Equipment Instructor", "CTT"],
      ["33", "Counseling Manager", "Counseling"], ["34", "Mental Health Consultant", "Counseling"],
      ["35", "Substance Use Counselor", "Counseling"], ["36", "Disability Coordinator", "Counseling"],
      ["37", "Health & Wellness Director", "Health"], ["38", "Lead Registered Nurse", "Health"],
      ["39", "Staff Nurse (RN/LPN)", "Health"], ["40", "Dental Assistant", "Health"],
      ["41", "TEAP Specialist", "Health"], ["42", "Residential Living Director", "Residential"],
      ["43", "Dormitory Manager - North Hall", "Residential"], ["44", "Dormitory Manager - South Hall", "Residential"],
      ["45", "Residential Advisor (Day)", "Residential"], ["46", "Residential Advisor (Evening)", "Residential"],
      ["47", "Residential Advisor (Overnight)", "Residential"], ["48", "Recreation Coordinator", "Student Services"],
      ["49", "Student Government Advisor", "Student Services"], ["50", "Clothing & Supply Specialist", "Student Services"],
      ["51", "Food Services Director", "Food Services"], ["52", "Head Chef / Cook", "Food Services"],
      ["53", "Cafeteria Lead", "Food Services"], ["54", "Registrar / Records Specialist", "Records"],
      ["55", "IT Systems Administrator", "IT"], ["56", "Network Support Technician", "IT"],
      ["57", "Compliance Officer", "Compliance"], ["58", "Quality Assurance Specialist", "Compliance"],
      ["59", "Transportation Coordinator", "Operations"], ["60", "Fleet Driver", "Operations"],
      ["61", "Mailroom & Receiving Clerk", "Operations"], ["62", "Parent / Family Liaison", "Student Services"],
      ["63", "Job Developer", "CTS"], ["64", "Alumni Relations Coordinator", "CTS"]
    ].map(([num, role, dept]) => ({ id: `staff-${num}`, name: `Staff Member ${num}`, role, dept, active: true }));

    const DOC_KEYS = ["schedule", "events", "staff", "resources", "notices", "admins"];
    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    const state = {
      activeTab: "schedule",
      viewMode: "cards",
      search: "",
      dept: "",
      darkMode: false,
      isAdmin: false,
      currentAdmin: null,
      selectedItem: null,
      dirty: new Set(),
      revs: Object.fromEntries(DOC_KEYS.map(k => [k, 0])),
      data: {
        schedule: INITIAL_SCHEDULE,
        events: INITIAL_EVENTS,
        staff: INITIAL_STAFF,
        resources: INITIAL_RESOURCES,
        notices: INITIAL_NOTICES,
        admins: []
      },
      backoffMs: 1000
    };

    function setDarkMode(enabled) {
      state.darkMode = Boolean(enabled);
      document.documentElement.classList.toggle("dark", state.darkMode);
      document.getElementById("darkModeToggle").textContent = state.darkMode ? "Light Mode" : "Dark Mode";
    }

    const docRef = (key) => doc(db, "artifacts", firebaseConfig.projectId, "public_data", key);
    const byteSize = (obj) => new TextEncoder().encode(JSON.stringify(obj)).length;

    function markDirty(key) {
      state.dirty.add(key);
      state.revs[key] = (state.revs[key] || 0) + 1;
      updateDiagnostics();
    }

    function updateDiagnostics() {
      let maxBytes = 0;
      const overLimit = [];
      for (const key of DOC_KEYS) {
        const b = byteSize({ items: state.data[key], rev: state.revs[key] });
        if (b > maxBytes) maxBytes = b;
        if (b > 1_048_576) overLimit.push(`${key} (${b} B)`);
      }
      const dirtyStr = state.dirty.size ? [...state.dirty].join(", ") : "none";
      const warn = overLimit.length ? ` | OVER 1 MiB: ${overLimit.join(", ")}` : "";
      document.getElementById("diagStatus").textContent = `Dirty: ${dirtyStr} | Max Doc: ${maxBytes.toLocaleString()} B${warn}`;
    }

    function subscribeAll() {
      DOC_KEYS.forEach((key) => {
        const attach = () => onSnapshot(docRef(key), (snap) => {
          state.backoffMs = 1000;
          if (snap.exists() && !state.dirty.has(key)) {
            const payload = snap.data() || {};
            if (Array.isArray(payload.items) && (payload.items.length > 0 || key !== "staff")) {
              state.data[key] = payload.items;
            }
            state.revs[key] = Number(payload.rev || 0);
            render();
          }
        }, (err) => {
          console.error(`Snapshot error (${key}):`, err);
          setTimeout(attach, state.backoffMs);
          state.backoffMs = Math.min(state.backoffMs * 2, 30000);
        });
        attach();
      });
    }

    async function saveDirtyBatch() {
      if (!state.dirty.size) return alert("No unsaved changes.");
      const batch = writeBatch(db);
      const keys = [...state.dirty];
      for (const key of keys) {
        const payload = { items: state.data[key], rev: state.revs[key], updatedAt: serverTimestamp() };
        if (byteSize(payload) > 1_048_576) return alert(`Cannot save ${key}: exceeds 1 MiB.`);
        batch.set(docRef(key), payload, { merge: true });
      }
      await Promise.race([batch.commit(), new Promise((_, rej) => setTimeout(() => rej(new Error("Timed out.")), 15000))]);
      keys.forEach(k => state.dirty.delete(k));
      updateDiagnostics();
      alert(`Saved: ${keys.join(", ")}`);
    }

    function getActiveNotice() {
      const active = (state.data.notices || []).filter(n => n && n.active);
      return active.find(n => n.pinned) || active[0] || null;
    }

    function getFilteredItems() {
      const items = state.data[state.activeTab] || [];
      const q = state.search.trim().toLowerCase();
      return items.filter(item => {
        if (!item) return false;
        if (state.dept && (item.dept || "") !== state.dept) return false;
        if (!q) return true;
        return [item.title, item.name, item.role, item.dept, item.body].filter(Boolean).join(" ").toLowerCase().includes(q);
      });
    }

    function renderFilterRail() {
      const rail = document.getElementById("filterRail");
      const depts = [...new Set((state.data[state.activeTab] || []).map(i => i?.dept).filter(Boolean))].sort();
      const chips = ["", ...depts];
      rail.innerHTML = chips.map(d => {
        const active = state.dept === d;
        return `<button type="button" data-chip="${d}" class="shrink-0 px-3 py-1 rounded-full text-xs font-medium border transition-colors ${
          active
            ? "bg-ruby-800 text-white border-ruby-800"
            : "bg-parchment dark:bg-stone-800 text-stone-700 dark:text-stone-300 border-stone-200 dark:border-stone-700 hover:border-ruby-300"
        }">${d || "All"}</button>`;
      }).join("");
      rail.querySelectorAll("[data-chip]").forEach(btn => {
        btn.addEventListener("click", () => { state.dept = btn.dataset.chip; render(); });
      });
    }

    function updateInspector(item) {
      state.selectedItem = item;
      document.getElementById("inspectorTitle").textContent = item ? (item.title || item.name || "Entry") : "Select any item";
      document.getElementById("inspectorMeta").textContent = item ? ([item.role, item.dept].filter(Boolean).join(" · ") || "Campus Entry") : "Click any item to inspect details.";
      document.getElementById("inspectorBody").textContent = item?.body || "";
    }

    function render() {
      const staffCount = (state.data.staff || []).length;
      document.getElementById("statSchedule").textContent = (state.data.schedule || []).length;
      document.getElementById("statEvents").textContent = (state.data.events || []).length;
      document.getElementById("statStaff").textContent = staffCount;
      document.getElementById("statStaffInline").textContent = staffCount;
      document.getElementById("statResources").textContent = (state.data.resources || []).length;
      const activeNotices = (state.data.notices || []).filter(n => n && n.active);
      document.getElementById("statNotices").textContent = activeNotices.length;

      const pinned = getActiveNotice();
      document.getElementById("noticeRibbon").textContent = pinned
        ? `${pinned.pinned ? "[PINNED] " : ""}${pinned.title}${pinned.body ? " — " + pinned.body : ""}`
        : "No active campus notices.";

      document.getElementById("adminBadge").classList.toggle("hidden", !state.isAdmin);
      document.getElementById("adminToolbar").classList.toggle("hidden", !state.isAdmin);
      document.getElementById("addEntryBtn").classList.toggle("hidden", !state.isAdmin);
      document.getElementById("ribbonAdminControls").classList.toggle("hidden", !state.isAdmin);
      document.getElementById("ribbonAdminControls").classList.toggle("flex", state.isAdmin);
      document.getElementById("authBtn").textContent = state.isAdmin ? "Sign Out" : "Admin Login";
      document.getElementById("viewToggleBtn").textContent = state.viewMode === "cards" ? "List View" : "Card View";

      document.querySelectorAll(".tab-btn").forEach(b => {
        b.className = b.dataset.tab === state.activeTab
          ? "tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-ruby-800 text-white"
          : "tab-btn px-3.5 py-1.5 rounded-full text-sm font-medium bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300";
      });

      renderFilterRail();
      const items = getFilteredItems();
      const container = document.getElementById("contentContainer");

      if (!items.length) {
        container.innerHTML = `<p class="text-sm text-stone-500 dark:text-stone-400 py-8 text-center">No entries found.</p>`;
      } else if (state.viewMode === "table") {
        container.innerHTML = `<div class="divide-y divide-stone-100 dark:divide-stone-800">
          ${items.map(item => `
            <div data-select="${item.id}" class="py-3 flex flex-wrap items-center justify-between gap-3 cursor-pointer hover:bg-parchment/60 dark:hover:bg-stone-800/50 px-2 rounded-xl">
              <div class="min-w-0">
                <div class="font-medium text-sm">${item.title || item.name || "Entry"}</div>
                <div class="text-xs text-stone-500 dark:text-stone-400">${[item.role, item.dept].filter(Boolean).join(" · ")}</div>
              </div>
              ${state.isAdmin ? `<div class="flex gap-2 text-xs"><button data-edit="${item.id}" class="text-ruby-800 dark:text-ruby-300 hover:underline">Edit</button><button data-del="${item.id}" class="text-red-600 dark:text-red-400 hover:underline">Delete</button></div>` : ""}
            </div>
          `).join("")}
        </div>`;
      } else {
        container.innerHTML = `<div class="space-y-3">
          ${items.map(item => `
            <article data-select="${item.id}" class="border border-stone-200 dark:border-stone-800 rounded-2xl p-4 bg-parchment/60 dark:bg-stone-800/60 hover:border-ruby-300 dark:hover:border-ruby-700 cursor-pointer transition-colors flex flex-col sm:flex-row sm:items-start sm:justify-between gap-3">
              <div class="space-y-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="h-2 w-2 rounded-full bg-ruby-700"></span>
                  <h3 class="font-semibold text-sm">${item.title || item.name || "Entry"}</h3>
                  ${item.dept ? `<span class="text-[11px] px-2 py-0.5 rounded-full bg-ruby-50 dark:bg-ruby-950/60 text-ruby-800 dark:text-ruby-300 border border-ruby-200 dark:border-ruby-800">${item.dept}</span>` : ""}
                  ${item.pinned ? `<span class="text-[11px] px-2 py-0.5 rounded-full bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300">Pinned</span>` : ""}
                </div>
                ${item.role ? `<p class="text-xs font-medium text-stone-600 dark:text-stone-400">${item.role}</p>` : ""}
                ${item.body ? `<p class="text-xs text-stone-700 dark:text-stone-300 leading-relaxed">${item.body}</p>` : ""}
              </div>
              ${state.isAdmin ? `<div class="flex gap-2 text-xs shrink-0">
                <button data-edit="${item.id}" class="px-2.5 py-1 rounded-lg border border-stone-300 dark:border-stone-600 bg-white dark:bg-stone-900">Edit</button>
                <button data-del="${item.id}" class="px-2.5 py-1 rounded-lg border border-red-200 dark:border-red-800 text-red-700 dark:text-red-300 bg-white dark:bg-stone-900">Delete</button>
              </div>` : ""}
            </article>
          `).join("")}
        </div>`;
      }

      container.querySelectorAll("[data-select]").forEach(el => {
        el.addEventListener("click", (e) => {
          if (e.target.closest("button")) return;
          const found = items.find(i => i.id === el.dataset.select);
          if (found) updateInspector(found);
        });
      });
      container.querySelectorAll("[data-edit]").forEach(btn => btn.addEventListener("click", () => openEntryModal(btn.dataset.edit)));
      container.querySelectorAll("[data-del]").forEach(btn => btn.addEventListener("click", () => {
        state.data[state.activeTab] = (state.data[state.activeTab] || []).filter(i => i.id !== btn.dataset.del);
        markDirty(state.activeTab);
        render();
      }));

      renderNoticesManager();
      renderAdminsManager();
      updateDiagnostics();
    }

    function renderNoticesManager() {
      const list = document.getElementById("noticesList");
      const notices = state.data.notices || [];
      list.innerHTML = notices.length ? notices.map(n => `
        <div class="p-3 flex flex-wrap items-center justify-between gap-2 text-sm">
          <div><div class="font-medium">${n.title} ${n.pinned ? '<span class="text-xs text-ruby-700 dark:text-ruby-300">[Pinned]</span>' : ""}</div><div class="text-xs text-stone-500 dark:text-stone-400">${n.body || ""}</div></div>
          <div class="flex items-center gap-1.5 text-xs">
            <button data-n-toggle="${n.id}" class="px-2 py-1 rounded border border-stone-300 dark:border-stone-700">${n.active ? "Active" : "Inactive"}</button>
            <button data-n-pin="${n.id}" class="px-2 py-1 rounded border border-stone-300 dark:border-stone-700">${n.pinned ? "Unpin" : "Pin"}</button>
            <button data-n-edit="${n.id}" class="px-2 py-1 rounded border border-stone-300 dark:border-stone-700">Edit</button>
            <button data-n-del="${n.id}" class="px-2 py-1 rounded border border-red-200 dark:border-red-800 text-red-700 dark:text-red-300">Delete</button>
          </div>
        </div>
      `).join("") : `<div class="p-3 text-xs text-stone-500">No notices yet.</div>`;
      list.querySelectorAll("[data-n-toggle]").forEach(b => b.addEventListener("click", () => { const n = notices.find(x => x.id === b.dataset.nToggle); if (n) { n.active = !n.active; markDirty("notices"); render(); } }));
      list.querySelectorAll("[data-n-pin]").forEach(b => b.addEventListener("click", () => { const n = notices.find(x => x.id === b.dataset.nPin); if (n) { n.pinned = !n.pinned; markDirty("notices"); render(); } }));
      list.querySelectorAll("[data-n-edit]").forEach(b => b.addEventListener("click", () => { const n = notices.find(x => x.id === b.dataset.nEdit); if (!n) return; document.getElementById("noticeId").value = n.id; document.getElementById("noticeTitle").value = n.title; document.getElementById("noticeBody").value = n.body || ""; }));
      list.querySelectorAll("[data-n-del]").forEach(b => b.addEventListener("click", () => { state.data.notices = notices.filter(x => x.id !== b.dataset.nDel); markDirty("notices"); render(); }));
    }

    function renderAdminsManager() {
      const list = document.getElementById("adminsList");
      const admins = state.data.admins || [];
      list.innerHTML = admins.length ? admins.map(a => `
        <div class="p-3 flex items-center justify-between text-sm"><span class="font-medium">${a.username}</span><button data-a-del="${a.username}" class="text-xs text-red-600 dark:text-red-400 hover:underline">Remove</button></div>
      `).join("") : `<div class="p-3 text-xs text-stone-500">No admin records in Firestore.</div>`;
      list.querySelectorAll("[data-a-del]").forEach(b => b.addEventListener("click", () => { state.data.admins = admins.filter(a => a.username !== b.dataset.aDel); markDirty("admins"); render(); }));
    }

    function openEntryModal(id = null) {
      const existing = id ? (state.data[state.activeTab] || []).find(i => i.id === id) : null;
      document.getElementById("entryModalTitle").textContent = existing ? "Edit Entry" : "Add Entry";
      document.getElementById("entryId").value = existing ? existing.id : "";
      document.getElementById("entryTitle").value = existing ? (existing.title || existing.name || "") : "";
      document.getElementById("entryDept").value = existing ? ([existing.role, existing.dept].filter(Boolean).join(" / ")) : "";
      document.getElementById("entryBody").value = existing ? (existing.body || "") : "";
      document.getElementById("entryModal").showModal();
    }

    // Event bindings
    document.getElementById("darkModeToggle").addEventListener("click", () => setDarkMode(!state.darkMode));
    document.getElementById("authBtn").addEventListener("click", () => {
      if (state.isAdmin) { state.isAdmin = false; state.currentAdmin = null; render(); }
      else { document.getElementById("loginForm").reset(); document.getElementById("loginError").classList.add("hidden"); document.getElementById("loginModal").showModal(); }
    });
    document.getElementById("cancelLoginBtn").addEventListener("click", () => document.getElementById("loginModal").close());
    document.getElementById("loginForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const username = document.getElementById("loginUsername").value.trim();
      const password = document.getElementById("loginPassword").value;
      const match = (state.data.admins || []).find(a => a && a.username === username && a.password === password);
      if (!match) { const err = document.getElementById("loginError"); err.textContent = "Invalid credentials."; err.classList.remove("hidden"); return; }
      state.isAdmin = true; state.currentAdmin = username; document.getElementById("loginModal").close(); render();
    });

    document.getElementById("ribbonAddBtn").addEventListener("click", () => { document.getElementById("noticeForm").reset(); document.getElementById("noticeId").value = ""; document.getElementById("noticesModal").showModal(); });
    document.getElementById("ribbonEditBtn").addEventListener("click", () => {
      const n = getActiveNotice();
      if (n) { document.getElementById("noticeId").value = n.id; document.getElementById("noticeTitle").value = n.title; document.getElementById("noticeBody").value = n.body || ""; }
      document.getElementById("noticesModal").showModal();
    });
    document.getElementById("ribbonDelBtn").addEventListener("click", () => {
      const n = getActiveNotice();
      if (!n) return;
      state.data.notices = (state.data.notices || []).filter(x => x.id !== n.id);
      markDirty("notices");
      render();
    });

    document.querySelectorAll(".quick-nav").forEach(btn => btn.addEventListener("click", () => { state.activeTab = btn.dataset.nav; state.dept = ""; render(); }));
    document.querySelectorAll(".tab-btn").forEach(btn => btn.addEventListener("click", () => { state.activeTab = btn.dataset.tab; state.dept = ""; render(); }));
    document.getElementById("searchInput").addEventListener("input", (e) => { state.search = e.target.value; render(); });
    document.getElementById("viewToggleBtn").addEventListener("click", () => { state.viewMode = state.viewMode === "cards" ? "table" : "cards"; render(); });
    document.getElementById("addEntryBtn").addEventListener("click", () => openEntryModal(null));
    document.getElementById("cancelEntryBtn").addEventListener("click", () => document.getElementById("entryModal").close());
    document.getElementById("entryForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const id = document.getElementById("entryId").value || `${state.activeTab}-${crypto.randomUUID()}`;
      const title = document.getElementById("entryTitle").value.trim();
      const rawDept = document.getElementById("entryDept").value.trim();
      const [role, dept] = rawDept.includes("/") ? rawDept.split("/").map(s => s.trim()) : [rawDept, ""];
      const body = document.getElementById("entryBody").value.trim();
      const arr = state.data[state.activeTab] || [];
      const idx = arr.findIndex(i => i.id === id);
      const record = { id, title, name: title, role, dept, body, active: true };
      if (idx >= 0) arr[idx] = { ...arr[idx], ...record }; else arr.push(record);
      state.data[state.activeTab] = arr; markDirty(state.activeTab); document.getElementById("entryModal").close(); render();
    });

    document.getElementById("openNoticesModalBtn").addEventListener("click", () => document.getElementById("noticesModal").showModal());
    document.getElementById("closeNoticesBtn").addEventListener("click", () => document.getElementById("noticesModal").close());
    document.getElementById("noticeForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const id = document.getElementById("noticeId").value || `notice-${crypto.randomUUID()}`;
      const title = document.getElementById("noticeTitle").value.trim();
      const body = document.getElementById("noticeBody").value.trim();
      const arr = state.data.notices || [];
      const idx = arr.findIndex(n => n.id === id);
      if (idx >= 0) arr[idx] = { ...arr[idx], title, body }; else arr.unshift({ id, title, body, active: true, pinned: false });
      state.data.notices = arr; document.getElementById("noticeForm").reset(); document.getElementById("noticeId").value = ""; markDirty("notices"); render();
    });

    document.getElementById("openAdminsModalBtn").addEventListener("click", () => document.getElementById("adminsModal").showModal());
    document.getElementById("closeAdminsBtn").addEventListener("click", () => document.getElementById("adminsModal").close());
    document.getElementById("adminCreateForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const username = document.getElementById("newAdminUser").value.trim();
      const password = document.getElementById("newAdminPass").value;
      if (!username || !password) return;
      const arr = state.data.admins || [];
      const idx = arr.findIndex(a => a.username === username);
      if (idx >= 0) arr[idx] = { username, password }; else arr.push({ username, password });
      state.data.admins = arr; document.getElementById("adminCreateForm").reset(); markDirty("admins"); render();
    });

    document.getElementById("openCloudConfigBtn").addEventListener("click", () => {
      if (!state.isAdmin) return;
      document.getElementById("cloudConfigText").textContent = JSON.stringify({
        projectId: firebaseConfig.projectId, authDomain: firebaseConfig.authDomain,
        basePath: `artifacts/${firebaseConfig.projectId}/public_data/{docId}`, documents: DOC_KEYS
      }, null, 2);
      document.getElementById("cloudConfigModal").showModal();
    });
    document.getElementById("closeCloudConfigBtn").addEventListener("click", () => document.getElementById("cloudConfigModal").close());
    document.getElementById("saveBatchBtn").addEventListener("click", () => saveDirtyBatch().catch(err => alert(err.message)));

    window.__portal = {
      state,
      setDarkMode,
      get darkMode() { return state.darkMode; },
      markDirty,
      saveDirtyBatch,
      render
    };

    render();
    onAuthStateChanged(auth, (user) => {
      if (user) subscribeAll();
      else signInAnonymously(auth).catch(err => console.error("Anonymous auth error:", err));
    });
  </script>
</body>
</html>

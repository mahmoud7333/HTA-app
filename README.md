<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام إدارة أكاديمية أبقراط للتدريب</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-firestore.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/toastify-js/src/toastify.min.css">
    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/toastify-js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #f8f9fa;
        }
        .sidebar {
            transition: transform 0.3s ease-in-out;
        }
        .main-content {
            transition: margin-right 0.3s ease-in-out;
        }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #888; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #555; }
        .modal {
            display: none; position: fixed; z-index: 1000;
            left: 0; top: 0; width: 100%; height: 100%;
            overflow: auto; background-color: rgba(0,0,0,0.5);
            animation: fadeIn 0.3s; align-items: center; justify-content: center;
        }
        .modal-content {
            animation: slideIn 0.3s; max-height: 90vh; overflow-y: auto;
        }
        @keyframes fadeIn { from {opacity: 0;} to {opacity: 1;} }
        @keyframes slideIn { from {transform: translateY(-50px); opacity: 0;} to {transform: translateY(0); opacity: 1;} }
        .stat-card { border-right: 4px solid; }
        .active-link { background-color: #4a5568; }
        #loading-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(255, 255, 255, 0.8);
            display: flex; justify-content: center; align-items: center; z-index: 9999;
        }
        .spinner {
            border: 8px solid #f3f3f3; border-top: 8px solid #7c3aed;
            border-radius: 50%; width: 60px; height: 60px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        @media screen and (max-width: 768px) {
            table thead {
                border: none; clip: rect(0 0 0 0); height: 1px; margin: -1px;
                overflow: hidden; padding: 0; position: absolute; width: 1px;
            }
            table tr {
                display: block; margin-bottom: 1em; border: 1px solid #ddd;
                border-radius: .5rem; box-shadow: 0 2px 4px rgba(0,0,0,0.1);
                background-color: #fff;
            }
            table td {
                display: block; text-align: right !important; font-size: 1rem;
                border-bottom: 1px dotted #ccc; padding: .8em .7em;
                position: relative; padding-left: 50%;
            }
            table td::before {
                content: attr(data-label); position: absolute; left: 10px;
                width: 45%; padding-right: 10px; white-space: nowrap;
                text-align: left; font-weight: bold;
            }
            html[dir="ltr"] table td {
                text-align: left !important; padding-left: .7em; padding-right: 50%;
            }
            html[dir="ltr"] table td::before {
                right: 10px; left: auto; text-align: right;
            }
            table td:last-child { border-bottom: 0; }
        }
    </style>
</head>
<body class="bg-gray-100 text-base">

    <div id="loading-overlay">
        <div class="spinner"></div>
    </div>

    <div id="login-page" class="w-full h-screen flex items-center justify-center p-4 bg-gray-200 hidden">
        <div class="w-full max-w-sm p-8 bg-white rounded-lg shadow-xl">
            <div class="flex justify-center mb-6">
                <img src="https://i.ibb.co/gZ7Y2jV/460402954-1070774268388158-2141167469520485355-n.jpg" alt="Logo" class="w-24 h-24 object-contain">
            </div>
            <h2 class="text-2xl font-bold text-center text-gray-800 mb-6" data-lang-key="admin_login">تسجيل دخول المسؤول</h2>
            <form id="login-form">
                <div class="mb-4">
                    <label for="username" class="block text-sm font-medium text-gray-700" data-lang-key="email">البريد الإلكتروني</label>
                    <input type="email" id="username" class="mt-1 p-2 w-full border rounded-md" value="admin@example.com" required>
                </div>
                <div class="mb-6">
                    <label for="password" class="block text-sm font-medium text-gray-700" data-lang-key="password">كلمة المرور</label>
                    <input type="password" id="password" class="mt-1 p-2 w-full border rounded-md" value="" required>
                </div>
                <button type="submit" class="w-full bg-purple-600 text-white py-2 rounded-md hover:bg-purple-700 transition" data-lang-key="login">دخول</button>
                <p id="login-error" class="text-red-500 text-sm mt-4 text-center hidden" data-lang-key="login_error">بيانات الدخول غير صحيحة.</p>
            </form>
        </div>
    </div>

    <div id="app-container" class="flex h-screen overflow-hidden hidden">
        <div id="sidebar-backdrop" class="fixed inset-0 bg-black bg-opacity-50 z-10 md:hidden hidden"></div>
        <aside id="sidebar" class="bg-gray-800 text-white w-64 space-y-6 py-7 px-2 fixed md:relative inset-y-0 right-0 transform translate-x-full md:translate-x-0 transition duration-300 ease-in-out z-20">
            <a href="#" class="text-white flex items-center space-x-2 px-4">
                <div class="bg-white p-1 rounded-md">
                   <img src="https://i.ibb.co/gZ7Y2jV/460402954-1070774268388158-2141167469520485355-n.jpg" alt="Logo" class="w-10 h-10 object-contain">
                </div>
                <span class="text-xl font-extrabold" data-lang-key="academy_name">أكاديمية أبقراط</span>
            </a>

            <nav id="main-nav">
                <a href="#dashboard" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link active-link">
                    <i class="fas fa-tachometer-alt ml-2 w-5"></i><span data-lang-key="dashboard">اللوحة الرئيسية</span>
                </a>
                <a href="#registrations" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-user-check ml-2 w-5"></i><span data-lang-key="registrations">إدارة التسجيلات</span>
                </a>
                 <a href="#subscribers" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-users ml-2 w-5"></i><span data-lang-key="subscribers">إدارة المشتركين</span>
                </a>
                <a href="#courses" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-book-open ml-2 w-5"></i><span data-lang-key="courses">إدارة الدورات</span>
                </a>
                <a href="#payments" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-money-bill-wave ml-2 w-5"></i><span data-lang-key="payments">الدفعات المالية</span>
                </a>
                <a href="#expenses" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-receipt ml-2 w-5"></i><span data-lang-key="expenses">إدارة المصروفات</span>
                </a>
                <a href="#reports" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-chart-line ml-2 w-5"></i><span data-lang-key="reports">التقارير</span>
                </a>
                <a href="#settings" class="block py-2.5 px-4 rounded transition duration-200 hover:bg-gray-700 nav-link">
                    <i class="fas fa-cog ml-2 w-5"></i><span data-lang-key="settings">الإعدادات</span>
                </a>
            </nav>
        </aside>

        <div id="main-content" class="flex-1 flex flex-col overflow-hidden">
            <header class="bg-white shadow-md p-4 flex justify-between items-center">
                <h1 id="page-title" class="text-xl sm:text-2xl font-bold text-gray-800" data-lang-key="dashboard">اللوحة الرئيسية</h1>
                <div class="flex items-center space-x-2 sm:space-x-4">
                    <button id="lang-toggle-btn" class="text-gray-600 hover:text-gray-900 text-sm sm:text-base">
                        <i class="fas fa-globe mr-1"></i> <span id="lang-text">English</span>
                    </button>
                    <button id="logout-btn" class="text-gray-600 hover:text-red-500 text-sm sm:text-base" title="Logout">
                        <i class="fas fa-sign-out-alt mr-1"></i> <span data-lang-key="logout">تسجيل الخروج</span>
                    </button>
                    <img src="https://placehold.co/40x40/7c3aed/ffffff?text=A" alt="Admin" class="w-8 h-8 sm:w-10 sm:h-10 rounded-full">
                </div>
                <button id="mobile-menu-button" class="md:hidden text-gray-500 focus:outline-none">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </header>
            
            <main class="flex-1 overflow-x-hidden overflow-y-auto bg-gray-100 p-4 sm:p-6">
                <div id="dashboard-page" class="page">
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 mb-6">
                        <div class="bg-white p-5 rounded-lg shadow-md flex items-center justify-between stat-card border-green-500">
                            <div>
                                <h3 class="text-base sm:text-lg font-semibold text-gray-500" data-lang-key="total_paid">إجمالي المدفوع</h3>
                                <p id="total-paid-stat" class="text-3xl font-bold text-gray-800">0 دينار</p>
                            </div>
                            <i class="fas fa-hand-holding-usd text-4xl text-green-400 opacity-50"></i>
                        </div>
                        <div class="bg-white p-5 rounded-lg shadow-md flex items-center justify-between stat-card border-yellow-500">
                            <div>
                                <h3 class="text-base sm:text-lg font-semibold text-gray-500" data-lang-key="total_remaining">إجمالي المتبقي</h3>
                                <p id="total-remaining-stat" class="text-3xl font-bold text-gray-800">0 دينار</p>
                            </div>
                           <i class="fas fa-hourglass-half text-4xl text-yellow-400 opacity-50"></i>
                        </div>
                        <div class="bg-white p-5 rounded-lg shadow-md flex items-center justify-between stat-card border-red-500">
                            <div>
                                <h3 class="text-base sm:text-lg font-semibold text-gray-500" data-lang-key="total_expenses">إجمالي المصروفات</h3>
                                <p id="total-expenses-stat" class="text-3xl font-bold text-gray-800">0 دينار</p>
                            </div>
                           <i class="fas fa-receipt text-4xl text-red-400 opacity-50"></i>
                        </div>
                        <div class="bg-white p-5 rounded-lg shadow-md flex items-center justify-between stat-card border-blue-500">
                            <div>
                                <h3 class="text-base sm:text-lg font-semibold text-gray-500" data-lang-key="net_profit">صافي الربح</h3>
                                <p id="net-profit-stat" class="text-3xl font-bold text-gray-800">0 دينار</p>
                            </div>
                            <i class="fas fa-chart-pie text-4xl text-blue-400 opacity-50"></i>
                        </div>
                    </div>
                    <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-gray-700 mb-4" data-lang-key="revenue_vs_expenses">الإيرادات مقابل المصروفات</h3>
                        <div class="h-64 sm:h-80"><canvas id="revenue-chart"></canvas></div>
                    </div>
                </div>

                <div id="registrations-page" class="page hidden">
                    <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                        <div class="flex flex-col sm:flex-row justify-between sm:items-center mb-4">
                            <h2 class="text-xl font-bold text-gray-700 mb-3 sm:mb-0" data-lang-key="registrations_list">قائمة التسجيلات</h2>
                            <div class="flex-grow sm:mx-4">
                                <input type="search" id="registration-search-input" placeholder="ابحث بالاسم أو الهاتف..." class="p-2 border rounded w-full">
                            </div>
                            <button id="add-registration-btn" class="bg-purple-600 text-white px-4 py-2 rounded-md hover:bg-purple-700 transition w-full sm:w-auto mt-2 sm:mt-0">
                                <i class="fas fa-plus mr-2"></i> <span data-lang-key="add_registration">إضافة تسجيل</span>
                            </button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="min-w-full">
                                <thead class="bg-gray-800 text-white">
                                    <tr>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="name">الاسم</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="course">الدورة</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="phone">الهاتف</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="payment_status">حالة الدفع</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="actions">إجراءات</th>
                                    </tr>
                                </thead>
                                <tbody id="registrations-table-body" class="text-gray-700 bg-gray-50 md:bg-white">
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
                
                <div id="subscribers-page" class="page hidden">
                     <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                        <div class="flex flex-col sm:flex-row justify-between sm:items-center mb-4">
                            <h2 class="text-xl font-bold text-gray-700 mb-3 sm:mb-0" data-lang-key="subscribers_list">قائمة المشتركين</h2>
                            <button id="add-subscriber-btn" class="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 transition w-full sm:w-auto">
                                <i class="fas fa-plus mr-2"></i> <span data-lang-key="add_subscriber">إضافة مشترك جديد</span>
                            </button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="min-w-full">
                                <thead class="bg-gray-800 text-white">
                                    <tr>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="name">الاسم</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="phone">الهاتف</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="email">البريد الإلكتروني</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="actions">إجراءات</th>
                                    </tr>
                                </thead>
                                <tbody id="subscribers-table-body" class="text-gray-700 bg-gray-50 md:bg-white">
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div id="courses-page" class="page hidden">
                    <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                        <div class="flex flex-col sm:flex-row justify-between sm:items-center mb-4">
                            <h2 class="text-xl font-bold text-gray-700 mb-3 sm:mb-0" data-lang-key="courses_list">قائمة الدورات</h2>
                            <button id="add-course-btn" class="bg-purple-600 text-white px-4 py-2 rounded-md hover:bg-purple-700 transition w-full sm:w-auto">
                                <i class="fas fa-plus mr-2"></i> <span data-lang-key="add_course">إضافة دورة</span>
                            </button>
                        </div>
                        <div id="courses-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                        </div>
                    </div>
                </div>

                <div id="payments-page" class="page hidden">
                    <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                        <div class="flex flex-col sm:flex-row justify-between sm:items-center mb-4">
                            <h2 class="text-xl font-bold text-gray-700 mb-3 sm:mb-0" data-lang-key="payments_log">سجل الدفعات</h2>
                            <button id="add-payment-btn" class="bg-green-600 text-white px-4 py-2 rounded-md hover:bg-green-700 transition w-full sm:w-auto">
                                <i class="fas fa-plus mr-2"></i> <span data-lang-key="add_payment">إضافة دفعة</span>
                            </button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="min-w-full">
                                <thead class="bg-gray-800 text-white">
                                    <tr>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="subscriber_name">اسم المشترك</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="course">الدورة</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="amount_paid">المبلغ المدفوع</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="payment_date">تاريخ الدفعة</th>
                                        <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="actions">إجراءات</th>
                                    </tr>
                                </thead>
                                <tbody id="payments-table-body" class="text-gray-700 bg-gray-50 md:bg-white">
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div id="expenses-page" class="page hidden">
                       <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                            <div class="flex flex-col sm:flex-row justify-between sm:items-center mb-4">
                                <h2 class="text-xl font-bold text-gray-700 mb-3 sm:mb-0" data-lang-key="expenses_log">سجل المصروفات</h2>
                                <button id="add-expense-btn" class="bg-red-600 text-white px-4 py-2 rounded-md hover:bg-red-700 transition w-full sm:w-auto">
                                    <i class="fas fa-plus mr-2"></i> <span data-lang-key="add_expense">إضافة مصروف</span>
                                </button>
                            </div>
                            <div class="overflow-x-auto">
                               <table class="min-w-full">
                                    <thead class="bg-gray-800 text-white">
                                        <tr>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="description">الوصف</th>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="category">الفئة</th>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="course">الدورة</th>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="amount">المبلغ</th>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="date">التاريخ</th>
                                            <th class="p-3 uppercase font-semibold text-sm text-right" data-lang-key="actions">إجراءات</th>
                                        </tr>
                                    </thead>
                                    <tbody id="expenses-table-body" class="text-gray-700 bg-gray-50 md:bg-white">
                                    </tbody>
                                </table>
                            </div>
                        </div>
                </div>
                
                <div id="reports-page" class="page hidden">
                       <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                            <h2 class="text-xl font-bold text-gray-700 mb-4" data-lang-key="financial_reports">التقارير المالية</h2>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6 text-center">
                                <div class="bg-green-100 p-4 rounded-lg">
                                    <h4 class="font-bold text-green-800" data-lang-key="total_revenue">إجمالي الإيرادات</h4>
                                    <p id="report-revenue" class="text-2xl font-bold text-green-600">0 دينار</p>
                                </div>
                                <div class="bg-red-100 p-4 rounded-lg">
                                    <h4 class="font-bold text-red-800" data-lang-key="total_expenses">إجمالي المصروفات</h4>
                                    <p id="report-expenses" class="text-2xl font-bold text-red-600">0 دينار</p>
                                </div>
                                <div class="bg-blue-100 p-4 rounded-lg">
                                    <h4 class="font-bold text-blue-800" data-lang-key="net_profit">صافي الربح</h4>
                                    <p id="report-profit" class="text-2xl font-bold text-blue-600">0 دينار</p>
                                </div>
                            </div>
                            <hr class="my-6">
                            <h3 class="text-lg font-bold text-gray-700 mb-4" data-lang-key="per_course_finances">المالية لكل دورة</h3>
                            <div id="per-course-finances-container"></div>
                            <hr class="my-6">
                            <h3 class="text-lg font-bold text-gray-700 mb-4" data-lang-key="subscribers_by_course">المشتركون حسب الدورة</h3>
                            <div id="subscribers-by-course-container">
                            </div>
                        </div>
                </div>

                <div id="settings-page" class="page hidden">
                       <div class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
                            <h2 class="text-xl font-bold text-gray-700 mb-4" data-lang-key="general_settings">الإعدادات العامة</h2>
                            <div class="space-y-6">
                                <div>
                                    <h3 class="text-lg font-medium text-gray-900" data-lang-key="backup">الأرشفة والنسخ الاحتياطي</h3>
                                    <p class="text-sm text-gray-500" data-lang-key="backup_desc_full">تصدير جميع بيانات النظام إلى ملفات CSV (متوافقة مع Excel) أو تنزيل نسخة احتياطية كاملة.</p>
                                    <div id="export-buttons" class="mt-2 flex flex-wrap gap-2">
                                        <button id="backup-all-btn" class="bg-indigo-600 text-white px-4 py-2 rounded-md hover:bg-indigo-700 transition">
                                            <i class="fas fa-file-archive mr-2"></i> <span data-lang-key="backup_all">تنزيل نسخة احتياطية كاملة (ZIP)</span>
                                        </button>
                                    </div>
                                </div>
                                 <div>
                                    <h3 class="text-lg font-medium text-gray-900 text-red-700" data-lang-key="danger_zone">منطقة الخطر</h3>
                                    <p class="text-sm text-gray-500" data-lang-key="delete_all_data_desc">سيؤدي هذا الإجراء إلى حذف جميع البيانات من قاعدة البيانات السحابية بشكل نهائي. لا يمكن التراجع عن هذا الإجراء.</p>
                                    <button id="delete-all-data-btn" class="mt-2 bg-red-700 text-white px-4 py-2 rounded-md hover:bg-red-800 transition">
                                        <i class="fas fa-exclamation-triangle mr-2"></i> <span data-lang-key="delete_all_data">حذف جميع البيانات السحابية</span>
                                    </button>
                                </div>
                            </div>
                        </div>
                </div>
            </main>
        </div>
    </div>
    
    <div id="modals-container"></div>

<script>
document.addEventListener('DOMContentLoaded', function() {

    // ================== Firebase Config ==================
    const firebaseConfig = {
        apiKey: "AIzaSyA4VI_STGO3vkLVX8_EMHoi0V1LBDfA_nQ",
        authDomain: "abqurat-academy-system.firebaseapp.com",
        projectId: "abqurat-academy-system",
        storageBucket: "abqurat-academy-system.firebasestorage.app",
        messagingSenderId: "905785100775",
        appId: "1:905785100775:web:ec69854903d9b8abd75542"
    };
    firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();
    // ================== End of Config ==================


    // --- DATA MODELS ---
    let courses = [];
    let subscribers = [];
    let registrations = [];
    let expenses = [];
    let payments = [];
    let initialDataLoaded = false;

    // --- HELPER FUNCTIONS ---
    function showToast(message, isError = false) {
        Toastify({
            text: message,
            duration: 3000,
            close: true,
            gravity: "top",
            position: currentLang === 'ar' ? "left" : "right",
            backgroundColor: isError ? "linear-gradient(to right, #ff5f6d, #ffc371)" : "linear-gradient(to right, #00b09b, #96c93d)",
        }).showToast();
    }

    // --- DATA FETCHING & REALTIME LISTENERS ---
    function setupRealtimeListeners() {
        let loadedCollections = 0;
        const collectionsToLoad = 5; // courses, subscribers, registrations, expenses, payments

        const onComplete = () => {
            loadedCollections++;
            if (loadedCollections >= collectionsToLoad && !initialDataLoaded) {
                document.getElementById('loading-overlay').style.display = 'none';
                initialDataLoaded = true;
                updateAllUI();
            }
            if (initialDataLoaded) {
                updateAllUI();
            }
        };

        const errorHandler = (error, name) => {
            console.error(`Error listening to ${name}: `, error);
            showToast(`فشل في تحديث بيانات ${name}`, true);
            document.getElementById('loading-overlay').style.display = 'none';
        };

        db.collection('courses').onSnapshot((snapshot) => {
            courses = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            onComplete();
        }, e => errorHandler(e, 'courses'));

        db.collection('subscribers').onSnapshot((snapshot) => {
            subscribers = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            onComplete();
        }, e => errorHandler(e, 'subscribers'));
        
        db.collection('registrations').onSnapshot((snapshot) => {
            registrations = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            onComplete();
        }, e => errorHandler(e, 'registrations'));

        db.collection('expenses').onSnapshot((snapshot) => {
            expenses = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            onComplete();
        }, e => errorHandler(e, 'expenses'));

        db.collection('payments').onSnapshot((snapshot) => {
            payments = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            onComplete();
        }, e => errorHandler(e, 'payments'));
    }


    // --- LANGUAGE & TRANSLATION ---
    const translations = {
        en: {
            dashboard: 'Dashboard', registrations: 'Registrations', subscribers: 'Subscribers', courses: 'Courses', payments: 'Payments', expenses: 'Expenses', reports: 'Reports', settings: 'Settings', academy_name: 'Hippocrates Academy', total_paid: 'Total Paid', total_remaining: 'Total Remaining', total_revenue: 'Total Revenue', total_expenses: 'Total Expenses', revenue_vs_expenses: 'Revenue vs. Expenses', registrations_list: 'Registrations List', add_registration: 'Add Registration', name: 'Name', course: 'Course', phone: 'Phone', payment_status: 'Payment Status', actions: 'Actions', courses_list: 'Courses List', add_course: 'Add Course', payments_log: 'Payments Log', add_payment: 'Add Payment', subscriber_name: 'Subscriber', amount_paid: 'Amount Paid', payment_date: 'Payment Date', expenses_log: 'Expenses Log', add_expense: 'Add Expense', description: 'Description', category: 'Category', amount: 'Amount', date: 'Date', financial_reports: 'Financial Reports', net_profit: 'Net Profit', subscribers_by_course: 'Subscribers By Course', general_settings: 'Settings', backup: 'Archiving & Backup', backup_desc_full: "Export all system data or download a full backup.", danger_zone: 'Danger Zone', delete_all_data_desc: 'This action will permanently delete all data from the cloud database. This cannot be undone.', delete_all_data: 'Delete All Cloud Data', save: 'Save', paid: 'Paid', remaining: 'Remaining', print: 'Print', edit_registration: 'Edit Registration', issue_certificate: 'Issue Certificate', delete: 'Delete', view_details: 'View Details', edit_course: 'Edit Course', edit_expense: 'Edit Expense', issue_invoice: 'Issue Invoice', national_id: 'National ID', profession_id: 'Profession ID', discount: 'Discount', per_course_finances: 'Per-Course Finances', general_expense: 'General Expense', registration_details: 'Registration Details', invoice: 'Invoice', final_amount: 'Final Amount', backup_all: "Download Full Backup (ZIP)", course_price: "Course Price", accredited_points: "Accredited Points", name_ar: "Name (Arabic)", name_en: "Name (English)", specialty: "Specialty", email: "Email Address", view_subscribers: "View Subscribers", subscribers_in_course: "Subscribers in Course", total_due: "Total Due", paid_so_far: "Paid So Far", remaining_balance: "Remaining Balance", evaluation_form_link: "Evaluation Form Link (Google Form)", evaluation_results_link: "Evaluation Results Link (Google Sheets)", open_form: "Open Form", view_results: "View Results", admin_login: "Admin Login", username: "Username", password: "Password", login: "Login", login_error: "Login failed. Please check credentials.", logout: "Logout", login_error_user: "No user found with this email.", login_error_password: "Incorrect password.", subscribers_list: 'Subscribers List', add_subscriber: 'Add New Subscriber'
        },
        ar: {
            dashboard: 'اللوحة الرئيسية', registrations: 'التسجيلات', subscribers: 'المشتركون', courses: 'الدورات', payments: 'الدفعات', expenses: 'المصروفات', reports: 'التقارير', settings: 'الإعدادات', academy_name: 'أكاديمية أبقراط', total_paid: 'إجمالي المدفوع', total_remaining: 'إجمالي المتبقي', total_revenue: 'إجمالي الإيرادات', total_expenses: 'إجمالي المصروفات', revenue_vs_expenses: 'الإيرادات مقابل المصروفات', registrations_list: 'قائمة التسجيلات', add_registration: 'إضافة تسجيل', name: 'الاسم', course: 'الدورة', phone: 'الهاتف', payment_status: 'حالة الدفع', actions: 'إجراءات', courses_list: 'قائمة الدورات', add_course: 'إضافة دورة', payments_log: 'سجل الدفعات', add_payment: 'إضافة دفعة', subscriber_name: 'المشترك', amount_paid: 'المبلغ المدفوع', payment_date: 'تاريخ الدفعة', expenses_log: 'سجل المصروفات', add_expense: 'إضافة مصروف', description: 'الوصف', category: 'الفئة', amount: 'المبلغ', date: 'التاريخ', financial_reports: 'التقارير المالية', net_profit: 'صافي الربح', subscribers_by_course: 'المشتركون حسب الدورة', general_settings: 'الإعدادات', backup: 'الأرشفة والنسخ الاحتياطي', backup_desc_full: "تصدير جميع بيانات النظام أو تنزيل نسخة احتياطية كاملة.", danger_zone: 'منطقة الخطر', delete_all_data_desc: 'سيؤدي هذا الإجراء إلى حذف جميع البيانات من قاعدة البيانات السحابية بشكل نهائي. لا يمكن التراجع عن هذا الإجراء.', delete_all_data: 'حذف جميع البيانات السحابية', save: 'حفظ', paid: 'مدفوع', remaining: 'متبقي', print: 'طباعة', edit_registration: 'تعديل التسجيل', issue_certificate: 'إصدار شهادة', delete: 'حذف', view_details: 'عرض التفاصيل', edit_course: 'تعديل الدورة', edit_expense: 'تعديل المصروف', issue_invoice: 'إصدار فاتورة', national_id: 'الرقم الوطني', profession_id: 'رقم مزاولة المهنة', discount: 'الخصم', per_course_finances: 'المالية لكل دورة', general_expense: 'مصروف عام', registration_details: 'تفاصيل التسجيل', invoice: 'فاتورة', final_amount: 'المبلغ النهائي', backup_all: "تنزيل نسخة احتياطية كاملة (ZIP)", course_price: "قيمة الدورة", accredited_points: "قيمة النقاط المعتمدة", name_ar: "الاسم (عربي)", name_en: "الاسم (English)", specialty: "التخصص", email: "البريد الإلكتروني", view_subscribers: "عرض المشتركين", subscribers_in_course: "المشتركون في الدورة", total_due: "المبلغ المستحق", paid_so_far: "المدفوع حتى الآن", remaining_balance: "الرصيد المتبقي", evaluation_form_link: "رابط نموذج التقييم (Google Form)", evaluation_results_link: "رابط نتائج التقييم (Google Sheets)", open_form: "فتح النموذج", view_results: "عرض النتائج", admin_login: "تسجيل دخول المسؤول", username: "اسم المستخدم", password: "كلمة المرور", login: "دخول", login_error: "فشل تسجيل الدخول. يرجى التحقق من البيانات.", logout: "تسجيل الخروج", login_error_user: "لا يوجد مستخدم بهذا البريد الإلكتروني.", login_error_password: "كلمة المرور غير صحيحة.", subscribers_list: 'قائمة المشتركين', add_subscriber: 'إضافة مشترك جديد'
        }
    };
    let currentLang = 'ar';
    let revenueChart;

    // --- UI ELEMENTS & GENERAL FUNCTIONS ---
    const pages = document.querySelectorAll('.page');
    const navLinks = document.querySelectorAll('.nav-link');
    const pageTitle = document.getElementById('page-title');
    const langToggleBtn = document.getElementById('lang-toggle-btn');
    const langText = document.getElementById('lang-text');
    const htmlEl = document.documentElement;
    const modalsContainer = document.getElementById('modals-container');
    const loginPage = document.getElementById('login-page');
    const appContainer = document.getElementById('app-container');
    const loginForm = document.getElementById('login-form');
    const loginError = document.getElementById('login-error');
    const logoutBtn = document.getElementById('logout-btn');

    function setLanguage(lang) {
        currentLang = lang;
        htmlEl.lang = lang;
        htmlEl.dir = lang === 'ar' ? 'rtl' : 'ltr';
        langText.textContent = lang === 'ar' ? 'English' : 'العربية';
        
        document.querySelectorAll('[data-lang-key]').forEach(el => {
            const key = el.getAttribute('data-lang-key');
            if (translations[lang] && translations[lang][key]) {
                el.textContent = translations[lang][key];
            }
        });
        if (sessionStorage.getItem('isLoggedIn') === 'true') {
            updateAllUI();
        }
    }

    langToggleBtn.addEventListener('click', () => setLanguage(currentLang === 'ar' ? 'en' : 'ar'));

    function showPage(pageId) {
        pages.forEach(page => page.classList.add('hidden'));
        document.getElementById(`${pageId}-page`)?.classList.remove('hidden');

        navLinks.forEach(l => l.classList.remove('active-link'));
        document.querySelector(`.nav-link[href="#${pageId}"]`)?.classList.add('active-link');
        
        updatePageTitle();
        if(pageId === 'dashboard') createRevenueChart();
    }
    
    function updatePageTitle() {
        const activeLink = document.querySelector('.nav-link.active-link');
        if(!activeLink) return;
        const titleKey = activeLink.querySelector('span').dataset.langKey;
        pageTitle.textContent = translations[currentLang][titleKey];
    }

    navLinks.forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const pageId = link.getAttribute('href').substring(1);
            showPage(pageId);
            if (window.innerWidth < 768) {
                closeSidebar();
            }
        });
    });

    function createModal(id, titleKey, contentHtml, onSubmit, isLarge = false) {
        if (document.getElementById(id)) {
            if(onSubmit) {
                const modal = document.getElementById(id);
                const form = modal.querySelector('.modal-form');
                if (form) {
                    form.onsubmit = (e) => {
                        e.preventDefault();
                        onSubmit(e.target);
                        modal.style.display = 'none';
                    };
                }
            }
            return document.getElementById(id);
        }

        const modalSize = isLarge ? 'max-w-4xl' : 'max-w-lg';
        const modalHtml = `
            <div id="${id}" class="modal p-4">
                <div class="modal-content bg-white mx-auto p-6 border w-full ${modalSize} rounded-lg shadow-lg">
                    <div class="flex justify-between items-center mb-4">
                        <h2 data-lang-key="${titleKey}" class="text-2xl font-bold text-gray-800">${translations[currentLang][titleKey] || ''}</h2>
                        <button class="close-modal-btn text-gray-500 hover:text-gray-800 text-3xl">&times;</button>
                    </div>
                    ${onSubmit ? `<form class="modal-form">${contentHtml}</form>` : contentHtml}
                </div>
            </div>`;
        modalsContainer.insertAdjacentHTML('beforeend', modalHtml);

        const modal = document.getElementById(id);
        modal.addEventListener('click', function(event) {
            if (event.target === modal) {
                modal.style.display = 'none';
            }
        });
        modal.querySelector('.close-modal-btn').addEventListener('click', () => modal.style.display = 'none');
        if(onSubmit) {
            modal.querySelector('.modal-form').addEventListener('submit', (e) => {
                e.preventDefault();
                onSubmit(e.target);
                modal.style.display = 'none';
            });
        }
        return modal;
    }
    
    // --- RENDER & UPDATE FUNCTIONS ---
    function updateAllUI() {
        const currentSearchTerm = document.getElementById('registration-search-input')?.value || '';
        renderRegistrations(currentSearchTerm);
        renderSubscribers();
        renderCourses();
        renderExpenses();
        renderPayments();
        renderReports();
        updateDashboardStats();
        createRevenueChart();
        updateSelectOptionsInModals();
    }

    function updateDashboardStats() {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const totalPaid = registrations.reduce((s, r) => s + (r.totalPaid || 0), 0);
        const totalExpenses = expenses.reduce((s, e) => s + e.amount, 0);
        
        const totalDue = registrations.reduce((total, reg) => {
            const course = courses.find(c => c.id == reg.courseId);
            if (course) {
                return total + (course.price - (reg.discount || 0));
            }
            return total;
        }, 0);

        const totalRemaining = totalDue - totalPaid;
        const netProfit = totalPaid - totalExpenses;

        document.getElementById('total-paid-stat').textContent = `${totalPaid.toLocaleString()} ${currency}`;
        document.getElementById('total-remaining-stat').textContent = `${totalRemaining.toLocaleString()} ${currency}`;
        document.getElementById('total-expenses-stat').textContent = `${totalExpenses.toLocaleString()} ${currency}`;
        document.getElementById('net-profit-stat').textContent = `${netProfit.toLocaleString()} ${currency}`;
    }

    function createRevenueChart() {
        const ctx = document.getElementById('revenue-chart').getContext('2d');
        const totalPaid = registrations.reduce((s, r) => s + (r.totalPaid || 0), 0);
        const totalExpenses = expenses.reduce((s, e) => s + e.amount, 0);

        const chartData = {
            labels: [translations[currentLang].total_paid, translations[currentLang].total_expenses],
            datasets: [{
                data: [totalPaid, totalExpenses],
                backgroundColor: ['#34D399', '#F87171'],
            }]
        };
        if (revenueChart) revenueChart.destroy();
        revenueChart = new Chart(ctx, { type: 'bar', data: chartData, options: { scales: { y: { beginAtZero: true } }, plugins: { legend: { display: false } }, responsive: true, maintainAspectRatio: false } });
    }

    // --- Module-specific render functions ---
    
    function renderRegistrations(searchTerm = '') {
        const tableBody = document.getElementById('registrations-table-body');
        tableBody.innerHTML = '';
        const lowerCaseSearchTerm = searchTerm.toLowerCase();

        const filteredRegistrations = registrations.filter(reg => {
            const sub = subscribers.find(s => s.id === reg.subscriberId);
            if (!sub) return false;
            return sub.nameAr.toLowerCase().includes(lowerCaseSearchTerm) ||
                   sub.nameEn.toLowerCase().includes(lowerCaseSearchTerm) ||
                   sub.phone.includes(lowerCaseSearchTerm);
        });

        filteredRegistrations.forEach(reg => {
            const sub = subscribers.find(s => s.id === reg.subscriberId);
            const course = courses.find(c => c.id === reg.courseId);
            if (!sub || !course) return;

            const finalPrice = (course.price || 0) - (reg.discount || 0);
            const isPaid = (reg.totalPaid || 0) >= finalPrice;
            const statusClass = isPaid ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800';
            const statusKey = isPaid ? 'paid' : 'remaining';
            const row = `
                <tr>
                    <td data-label="${translations[currentLang].name}">${currentLang === 'ar' ? sub.nameAr : sub.nameEn}</td>
                    <td data-label="${translations[currentLang].course}">${course.name}</td>
                    <td data-label="${translations[currentLang].phone}">${sub.phone}</td>
                    <td data-label="${translations[currentLang].payment_status}"><span class="px-2 py-1 text-sm font-semibold leading-tight rounded-full ${statusClass}">${translations[currentLang][statusKey]}</span></td>
                    <td data-label="${translations[currentLang].actions}" class="text-center sm:text-right">
                        <button class="text-gray-500 hover:text-gray-700 text-lg p-1" onclick="window.viewRegistration('${reg.id}')" title="${translations[currentLang].view_details}"><i class="fas fa-eye"></i></button>
                        <button class="text-blue-500 hover:text-blue-700 text-lg p-1" onclick="window.editRegistration('${reg.id}')" title="${translations[currentLang].edit_registration}"><i class="fas fa-edit"></i></button>
                        <button class="text-purple-500 hover:text-purple-700 text-lg p-1" onclick="window.issueInvoice('${reg.id}')" title="${translations[currentLang].issue_invoice}"><i class="fas fa-file-invoice"></i></button>
                        <button class="text-green-500 hover:text-green-700 text-lg p-1" onclick="window.issueCertificate('${reg.id}')" title="${translations[currentLang].issue_certificate}"><i class="fas fa-certificate"></i></button>
                        <button class="text-red-500 hover:text-red-700 text-lg p-1" onclick="window.deleteRegistration('${reg.id}')" title="${translations[currentLang].delete}"><i class="fas fa-trash"></i></button>
                    </td>
                </tr>`;
            tableBody.insertAdjacentHTML('beforeend', row);
        });
    }

    function renderSubscribers() {
        const tableBody = document.getElementById('subscribers-table-body');
        tableBody.innerHTML = '';
        subscribers.forEach(sub => {
            const row = `
                <tr>
                    <td data-label="${translations[currentLang].name}">${currentLang === 'ar' ? sub.nameAr : sub.nameEn}</td>
                    <td data-label="${translations[currentLang].phone}">${sub.phone}</td>
                    <td data-label="${translations[currentLang].email}">${sub.email || ''}</td>
                    <td data-label="${translations[currentLang].actions}" class="text-center sm:text-right">
                        <button class="text-blue-500 hover:text-blue-700 text-lg p-1" onclick="window.editSubscriber('${sub.id}')" title="${translations[currentLang].edit_subscriber}"><i class="fas fa-edit"></i></button>
                        <button class="text-red-500 hover:text-red-700 text-lg p-1" onclick="window.deleteSubscriber('${sub.id}')" title="${translations[currentLang].delete}"><i class="fas fa-trash"></i></button>
                    </td>
                </tr>`;
            tableBody.insertAdjacentHTML('beforeend', row);
        });
    }

    function renderCourses() {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const container = document.getElementById('courses-container');
        container.innerHTML = '';
        courses.forEach(course => {
            const formButton = course.evaluationFormUrl ? `<a href="${course.evaluationFormUrl}" target="_blank" class="text-gray-500 hover:text-blue-700 text-lg p-2" title="${translations[currentLang].open_form}"><i class="fab fa-wpforms"></i></a>` : '';
            const resultsButton = course.evaluationResultsUrl ? `<a href="${course.evaluationResultsUrl}" target="_blank" class="text-gray-500 hover:text-green-700 text-lg p-2" title="${translations[currentLang].view_results}"><i class="fas fa-chart-bar"></i></a>` : '';

            container.insertAdjacentHTML('beforeend', `
                <div class="bg-white rounded-lg shadow-md overflow-hidden relative">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">${course.name}</h3>
                        <p class="text-gray-600 mb-4"><i class="fas fa-calendar-alt ml-2"></i>${course.date}</p>
                        <p class="text-2xl font-bold text-purple-600 mb-4">${course.price} ${currency}</p>
                    </div>
                     <div class="absolute top-2 left-2 flex space-x-1">
                         ${formButton}
                         ${resultsButton}
                         <button class="text-gray-500 hover:text-indigo-700 text-lg p-2" onclick="window.viewCourseSubscribers('${course.id}')" title="${translations[currentLang].view_subscribers}"><i class="fas fa-users"></i></button>
                         <button class="text-gray-500 hover:text-blue-700 text-lg p-2" onclick="window.editCourse('${course.id}')" title="${translations[currentLang].edit_course}"><i class="fas fa-edit"></i></button>
                         <button class="text-gray-500 hover:text-red-700 text-lg p-2" onclick="window.deleteCourse('${course.id}')" title="${translations[currentLang].delete}"><i class="fas fa-trash"></i></button>
                    </div>
                </div>`);
        });
    }

    function renderExpenses() {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const tableBody = document.getElementById('expenses-table-body');
        tableBody.innerHTML = '';
        expenses.forEach(exp => {
             const course = courses.find(c => c.id == exp.courseId);
             tableBody.insertAdjacentHTML('beforeend', `
                <tr>
                    <td data-label="${translations[currentLang].description}">${exp.description}</td>
                    <td data-label="${translations[currentLang].category}">${exp.category}</td>
                    <td data-label="${translations[currentLang].course}">${course ? course.name : `<span class='text-gray-500'>${translations[currentLang].general_expense}</span>`}</td>
                    <td data-label="${translations[currentLang].amount}">${exp.amount.toLocaleString()} ${currency}</td>
                    <td data-label="${translations[currentLang].date}">${exp.date}</td>
                    <td data-label="${translations[currentLang].actions}" class="text-center sm:text-right">
                        <button class="text-blue-500 hover:text-blue-700 text-lg p-1" onclick="window.editExpense('${exp.id}')"><i class="fas fa-edit"></i></button>
                        <button class="text-red-500 hover:text-red-700 text-lg p-1" onclick="window.deleteExpense('${exp.id}')"><i class="fas fa-trash"></i></button>
                    </td>
                </tr>`);
        });
    }

    function renderPayments() {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const tableBody = document.getElementById('payments-table-body');
        tableBody.innerHTML = '';
        payments.forEach(p => {
            const reg = registrations.find(r => r.id === p.registrationId);
            if (!reg) return;
            const sub = subscribers.find(s => s.id === reg.subscriberId);
            const course = courses.find(c => c.id === reg.courseId);
            if (!sub || !course) return;

            tableBody.insertAdjacentHTML('beforeend', `
                <tr>
                    <td data-label="${translations[currentLang].subscriber_name}">${currentLang === 'ar' ? sub.nameAr : sub.nameEn}</td>
                    <td data-label="${translations[currentLang].course}">${course.name}</td>
                    <td data-label="${translations[currentLang].amount_paid}">${p.amount.toLocaleString()} ${currency}</td>
                    <td data-label="${translations[currentLang].payment_date}">${p.date}</td>
                    <td data-label="${translations[currentLang].actions}" class="text-center sm:text-right">
                        <button class="text-red-500 hover:text-red-700 text-lg p-1" onclick="window.deletePayment('${p.id}', ${p.amount}, '${p.registrationId}')"><i class="fas fa-trash"></i></button>
                    </td>
                </tr>`);
        });
    }

    function renderReports() {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const totalRevenue = registrations.reduce((s, r) => s + (r.totalPaid || 0), 0);
        const totalExpensesVal = expenses.reduce((s, e) => s + e.amount, 0);
        document.getElementById('report-revenue').textContent = `${totalRevenue.toLocaleString()} ${currency}`;
        document.getElementById('report-expenses').textContent = `${totalExpensesVal.toLocaleString()} ${currency}`;
        document.getElementById('report-profit').textContent = `${(totalRevenue - totalExpensesVal).toLocaleString()} ${currency}`;
        
        // Per-course finances
        const perCourseContainer = document.getElementById('per-course-finances-container');
        perCourseContainer.innerHTML = '';
        courses.forEach(course => {
            const courseRegistrations = registrations.filter(r => r.courseId === course.id);
            const courseRevenue = courseRegistrations.reduce((sum, r) => sum + (r.totalPaid || 0), 0);
            const courseExpenses = expenses.filter(e => e.courseId === course.id).reduce((sum, e) => sum + e.amount, 0);
            const courseProfit = courseRevenue - courseExpenses;
            perCourseContainer.insertAdjacentHTML('beforeend', `
                <div class="bg-gray-50 p-4 rounded-lg mb-4">
                    <h4 class="font-bold text-lg text-gray-800">${course.name}</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 mt-2 text-center">
                        <div class="bg-green-100 p-2 rounded"><span class="font-semibold">${translations[currentLang].total_revenue}:</span> ${courseRevenue.toLocaleString()} ${currency}</div>
                        <div class="bg-red-100 p-2 rounded"><span class="font-semibold">${translations[currentLang].total_expenses}:</span> ${courseExpenses.toLocaleString()} ${currency}</div>
                        <div class="bg-blue-100 p-2 rounded"><span class="font-semibold">${translations[currentLang].net_profit}:</span> ${courseProfit.toLocaleString()} ${currency}</div>
                    </div>
                </div>`);
        });

        const subByCourseContainer = document.getElementById('subscribers-by-course-container');
        subByCourseContainer.innerHTML = '';
        courses.forEach(course => {
            let listHtml = `<h4 class="font-bold mt-4 text-gray-800">${course.name}</h4><ul class="list-disc list-inside space-y-1">`;
            const courseRegistrations = registrations.filter(r => r.courseId === course.id);
            if (courseRegistrations.length > 0) {
                 courseRegistrations.forEach(reg => {
                    const sub = subscribers.find(s => s.id === reg.subscriberId);
                    if (sub) {
                        listHtml += `<li class="text-gray-600">${currentLang === 'ar' ? sub.nameAr : sub.nameEn} - ${sub.phone}</li>`;
                    }
                });
            } else {
                listHtml += `<li class="text-gray-500">${currentLang === 'ar' ? 'لا يوجد مشتركين.' : 'No subscribers.'}</li>`;
            }
            subByCourseContainer.insertAdjacentHTML('beforeend', listHtml + '</ul>');
        });
    }
    
    function updateSelectOptionsInModals() {
        const courseSelects = document.querySelectorAll('#registration-courseId, #expense-courseId');
        const subscriberSelects = document.querySelectorAll('#registration-subscriberId, #payment-subscriberId');

        courseSelects.forEach(select => {
            const currentVal = select.value;
            let options = select.id === 'expense-courseId' ? `<option value="">-- ${translations[currentLang].general_expense} --</option>` : '';
            options += courses.map(c => `<option value="${c.id}">${c.name}</option>`).join('');
            select.innerHTML = options;
            select.value = currentVal;
        });
        
        subscriberSelects.forEach(select => {
            if (select) {
                const currentVal = select.value;
                select.innerHTML = subscribers.map(s => `<option value="${s.id}">${currentLang === 'ar' ? s.nameAr : s.nameEn}</option>`).join('');
                select.value = currentVal;
            }
        });
    }


    // --- MODAL & ACTION HANDLERS ---
    window.viewRegistration = (id) => openModal('registration-details-modal', 'registration_details', registrations.find(r => r.id == id));
    window.editRegistration = (id) => openModal('registration-modal', 'edit_registration', registrations.find(r => r.id == id));
    
    window.deleteRegistration = async (id) => {
        if (confirm(translations[currentLang].delete + '? \nتحذير: سيتم حذف جميع الدفعات المالية لهذا التسجيل أيضًا.')) {
            try {
                const batch = db.batch();
                const paymentsSnapshot = await db.collection('payments').where('registrationId', '==', id).get();
                if (!paymentsSnapshot.empty) {
                    paymentsSnapshot.docs.forEach(doc => batch.delete(doc.ref));
                }
                
                const registrationRef = db.collection('registrations').doc(id);
                batch.delete(registrationRef);

                await batch.commit();
                showToast("تم حذف التسجيل ودفعاته بنجاح.");
            } catch (error) {
                console.error("Error deleting registration and payments: ", error);
                showToast("فشل حذف التسجيل.", true);
            }
        }
    };
    
    window.editSubscriber = (id) => openModal('subscriber-modal', 'edit_subscriber', subscribers.find(s => s.id == id));

    window.deleteSubscriber = async (id) => {
        if (confirm(translations[currentLang].delete + '? \nتحذير: سيتم حذف جميع تسجيلات هذا المشترك ودفعاته المالية أيضًا.')) {
            try {
                // This is a complex delete, a cloud function is better for production
                const batch = db.batch();
                const regsSnapshot = await db.collection('registrations').where('subscriberId', '==', id).get();
                
                if (!regsSnapshot.empty) {
                    for (const regDoc of regsSnapshot.docs) {
                        const paymentsSnapshot = await db.collection('payments').where('registrationId', '==', regDoc.id).get();
                        if (!paymentsSnapshot.empty) {
                            paymentsSnapshot.docs.forEach(pDoc => batch.delete(pDoc.ref));
                        }
                        batch.delete(regDoc.ref);
                    }
                }
                
                batch.delete(db.collection('subscribers').doc(id));
                await batch.commit();
                showToast("تم حذف المشترك وجميع بياناته المرتبطة.");
            } catch (error) {
                console.error("Error deleting subscriber and related data: ", error);
                showToast("فشل حذف المشترك.", true);
            }
        }
    };

    window.editCourse = (id) => openModal('course-modal', 'edit_course', courses.find(c=>c.id==id));

    window.deleteCourse = async (id) => {
        if (confirm(translations[currentLang].delete + '? \nتحذير: سيتم حذف جميع التسجيلات في هذه الدورة أيضًا.')) {
            try {
                // Again, a cloud function is better for this
                const batch = db.batch();
                const regsSnapshot = await db.collection('registrations').where('courseId', '==', id).get();
                
                if (!regsSnapshot.empty) {
                     for (const regDoc of regsSnapshot.docs) {
                        const paymentsSnapshot = await db.collection('payments').where('registrationId', '==', regDoc.id).get();
                        if (!paymentsSnapshot.empty) {
                            paymentsSnapshot.docs.forEach(pDoc => batch.delete(pDoc.ref));
                        }
                        batch.delete(regDoc.ref);
                    }
                }
                
                batch.delete(db.collection('courses').doc(id));
                await batch.commit();
                showToast("تم حذف الدورة وجميع التسجيلات المرتبطة بها.");
            } catch (error) {
                console.error("Error deleting course and related data: ", error);
                showToast("فشل حذف الدورة.", true);
            }
        }
    };

    window.viewCourseSubscribers = (courseId) => {
        const course = courses.find(c => c.id == courseId);
        if (!course) return;
        
        const courseRegistrations = registrations.filter(s => s.courseId == courseId);
        const modal = document.getElementById('course-subscribers-modal');
        const container = modal.querySelector('.subscribers-list-container');
        
        modal.querySelector('h2').textContent = `${translations[currentLang].subscribers_in_course}: ${course.name}`;
        
        if (courseRegistrations.length > 0) {
            const subsInCourse = courseRegistrations.map(reg => subscribers.find(s => s.id === reg.subscriberId)).filter(Boolean);
            container.innerHTML = `<ul class="list-disc list-inside space-y-2">${subsInCourse.map(s => `<li class="text-gray-700">${currentLang === 'ar' ? s.nameAr : s.nameEn} - ${s.phone}</li>`).join('')}</ul>`;
        } else {
            container.innerHTML = `<p class="text-gray-500">${currentLang === 'ar' ? 'لا يوجد مشتركين في هذه الدورة بعد.' : 'No subscribers in this course yet.'}</p>`;
        }
        modal.style.display = 'flex';
    };

    window.editExpense = (id) => openModal('expense-modal', 'edit_expense', expenses.find(e=>e.id==id));

    window.deleteExpense = async (id) => {
        if(confirm(translations[currentLang].delete + '?')) { 
            try {
                await db.collection('expenses').doc(id).delete();
                showToast("تم حذف المصروف بنجاح.");
            } catch (error) {
                console.error("Error deleting expense: ", error);
                showToast("فشل حذف المصروف.", true);
            }
        }
    };
    
    window.deletePayment = async (id, amount, registrationId) => { 
        if(confirm(translations[currentLang].delete + '?')) { 
            try {
                const registrationRef = db.collection('registrations').doc(registrationId);
                // Use a transaction to ensure atomicity
                await db.runTransaction(async (transaction) => {
                    const regDoc = await transaction.get(registrationRef);
                    if (!regDoc.exists) {
                        throw "Registration does not exist!";
                    }
                    const newTotal = (regDoc.data().totalPaid || 0) - amount;
                    transaction.update(registrationRef, { totalPaid: newTotal });
                });

                await db.collection('payments').doc(id).delete();
                showToast("تم حذف الدفعة بنجاح.");
            } catch (error) {
                console.error("Error deleting payment: ", error);
                showToast("فشل حذف الدفعة.", true);
            }
        }
    };
    
    window.issueCertificate = async (registrationId) => {
        const reg = registrations.find(r => r.id == registrationId);
        if(!reg) return;
        const sub = subscribers.find(s => s.id == reg.subscriberId);
        const course = courses.find(c => c.id == reg.courseId);

        if (sub && course) {
            const certId = reg.certificateId || `cert-${Date.now()}`;
            try {
                await db.collection('registrations').doc(registrationId).update({ certificateId: certId });
                showToast("تم إصدار الشهادة بنجاح.");

                const modal = document.getElementById('certificate-modal');
                modal.querySelector('#cert-subscriber-name').textContent = sub.nameEn;
                modal.querySelector('#cert-course-name').textContent = course.name;
                modal.querySelector('#cert-date').textContent = new Date(course.date).toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
                
                const verificationText = `Certificate ID: ${certId}\nName: ${sub.nameEn}\nCourse: ${course.name}`;
                modal.querySelector('#cert-qr-code').innerHTML = `<img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${encodeURIComponent(verificationText)}">`;
                
                modal.style.display = 'flex';
            } catch (error) {
                console.error("Error saving certificate ID: ", error);
                showToast("فشل إصدار الشهادة.", true);
            }
        }
    }
    
    window.issueInvoice = (registrationId) => {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const reg = registrations.find(r => r.id == registrationId);
        if(!reg) return;
        const sub = subscribers.find(s => s.id == reg.subscriberId);
        const course = courses.find(c => c.id == reg.courseId);

        if (sub && course) {
            const modal = document.getElementById('invoice-modal');
            const finalAmount = course.price - (reg.discount || 0);
            modal.querySelector('#invoice-subscriber-name').textContent = currentLang === 'ar' ? sub.nameAr : sub.nameEn;
            modal.querySelector('#invoice-course-name').textContent = course.name;
            modal.querySelector('#invoice-course-price-cell').textContent = `${course.price} ${currency}`;
            modal.querySelector('#invoice-date').textContent = new Date().toLocaleDateString();
            modal.querySelector('#invoice-subtotal').textContent = `${course.price} ${currency}`;
            modal.querySelector('#invoice-discount').textContent = `-${reg.discount || 0} ${currency}`;
            modal.querySelector('#invoice-final-amount').textContent = `${finalAmount} ${currency}`;
            modal.querySelector('#invoice-qr-code').innerHTML = `<img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=InvoiceNo:${Date.now()}-RegID:${reg.id}-Amount:${finalAmount}">`;
            modal.style.display = 'flex';
        }
    }

    function openModal(modalId, titleKey, data = {}) {
        const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
        const modal = document.getElementById(modalId);
        if(!modal) return;
        const form = modal.querySelector('form');
        if (form) { // For forms
            form.reset();
            const idInput = form.querySelector('input[type="hidden"]');
            if (idInput) {
                idInput.value = data.id || '';
            }
            for (const key in data) {
                const input = form.querySelector(`#${modalId.split('-')[0]}-${key}`);
                if (input) input.value = data[key];
            }
            // Trigger change events for dynamic modals
            if (modalId === 'registration-modal') form.querySelector('#registration-courseId')?.dispatchEvent(new Event('change'));
            if (modalId === 'payment-modal') form.querySelector('#payment-subscriberId')?.dispatchEvent(new Event('change'));
        } else { // For display-only modals
             const detailsContainer = modal.querySelector('.details-container');
             if(modalId === 'registration-details-modal' && data) {
                 const sub = subscribers.find(s => s.id === data.subscriberId);
                 const course = courses.find(c => c.id === data.courseId);
                 if (!sub || !course) return;

                 const finalPrice = (course.price || 0) - (data.discount || 0);
                 const isPaid = (data.totalPaid || 0) >= finalPrice;
                 detailsContainer.innerHTML = `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-4 text-lg">
                        <p><strong>${translations[currentLang].name}:</strong> ${currentLang === 'ar' ? sub.nameAr : sub.nameEn}</p>
                        <p><strong>${translations[currentLang].phone}:</strong> ${sub.phone}</p>
                        <p><strong>${translations[currentLang].course}:</strong> ${course.name}</p>
                        <p><strong>${translations[currentLang].payment_status}:</strong> ${isPaid ? translations[currentLang].paid : translations[currentLang].remaining}</p>
                        <p><strong>${translations[currentLang].national_id}:</strong> ${sub.nationalId || '-'}</p>
                        <p><strong>${translations[currentLang].profession_id}:</strong> ${sub.professionId || '-'}</p>
                        <p><strong>${translations[currentLang].discount}:</strong> ${data.discount || 0} ${currency}</p>
                        <p><strong>${translations[currentLang].total_paid}:</strong> ${data.totalPaid || 0} ${currency}</p>
                    </div>
                 `;
             }
        }
        modal.querySelector('h2').textContent = translations[currentLang][titleKey];
        modal.style.display = 'flex';
    }
    
    // --- MODAL CREATION ---
    function initializeModals() {
        modalsContainer.innerHTML = '';
        
        // Modal for Adding/Editing a SUBSCRIBER (Person)
        const subscriberModalContent = `
            <input type="hidden" id="subscriber-id">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-x-4 gap-y-2">
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="name_ar">الاسم (عربي)</label><input id="subscriber-nameAr" type="text" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="name_en">الاسم (English)</label><input id="subscriber-nameEn" type="text" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="specialty">التخصص</label><input id="subscriber-specialty" type="text" class="mt-1 p-2 border rounded w-full"></div>
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="phone">الهاتف</label><input id="subscriber-phone" type="tel" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="email">البريد الإلكتروني</label><input id="subscriber-email" type="email" class="mt-1 p-2 border rounded w-full"></div>
                <div><label class="block text-sm font-medium text-gray-700" data-lang-key="national_id">الرقم الوطني</label><input id="subscriber-nationalId" type="text" class="mt-1 p-2 border rounded w-full"></div>
                <div class="md:col-span-2"><label class="block text-sm font-medium text-gray-700" data-lang-key="profession_id">رقم مزاولة المهنة</label><input id="subscriber-professionId" type="text" class="mt-1 p-2 border rounded w-full"></div>
            </div>
            <div class="mt-6 flex justify-end"> <button type="submit" class="bg-blue-600 text-white px-6 py-2 rounded-md hover:bg-blue-700 transition" data-lang-key="save">${translations.ar.save}</button> </div>`;
        
        createModal('subscriber-modal', 'add_subscriber', subscriberModalContent, async (form) => {
            const id = form.querySelector('#subscriber-id').value;
            const data = {
                nameAr: form.querySelector('#subscriber-nameAr').value,
                nameEn: form.querySelector('#subscriber-nameEn').value,
                specialty: form.querySelector('#subscriber-specialty').value,
                phone: form.querySelector('#subscriber-phone').value,
                email: form.querySelector('#subscriber-email').value,
                nationalId: form.querySelector('#subscriber-nationalId').value,
                professionId: form.querySelector('#subscriber-professionId').value,
            };
            try {
                if(id) {
                    await db.collection('subscribers').doc(id).update(data);
                    showToast("تم تعديل بيانات المشترك بنجاح.");
                } else {
                    await db.collection('subscribers').add(data);
                    showToast("تمت إضافة المشترك بنجاح.");
                }
            } catch (error) {
                console.error("Error saving subscriber:", error);
                showToast("فشل حفظ بيانات المشترك.", true);
            }
        });

        // Modal for Adding/Editing a REGISTRATION (linking a subscriber to a course)
        const registrationModalContent = `
            <input type="hidden" id="registration-id">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-x-4 gap-y-2">
                <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="subscriber_name">المشترك</label>
                    <select id="registration-subscriberId" class="mt-1 p-2 border rounded w-full" required></select>
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="course">الدورة</label>
                    <select id="registration-courseId" class="mt-1 p-2 border rounded w-full" required></select>
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="course_price">قيمة الدورة</label>
                    <input id="registration-coursePrice" type="text" class="mt-1 p-2 border rounded bg-gray-100 w-full" disabled>
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="discount">الخصم (دينار)</label>
                    <input id="registration-discount" type="number" value="0" class="mt-1 p-2 border rounded w-full">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="amount_paid">الدفعة الأولى (دينار)</label>
                    <input id="registration-totalPaid" type="number" value="0" class="mt-1 p-2 border rounded w-full">
                </div>
                 <div>
                    <label class="block text-sm font-medium text-gray-700" data-lang-key="payment_status">حالة الدفع</label>
                    <input id="registration-paymentStatusDisplay" type="text" class="mt-1 p-2 border rounded w-full bg-gray-100" disabled>
                </div>
            </div>
            <div class="mt-6 flex justify-end"> <button type="submit" class="bg-purple-600 text-white px-6 py-2 rounded-md hover:bg-purple-700 transition" data-lang-key="save">${translations.ar.save}</button> </div>`;
        
        createModal('registration-modal', 'add_registration', registrationModalContent, async (form) => {
            const id = form.querySelector('#registration-id').value;
            const data = {
                subscriberId: form.querySelector('#registration-subscriberId').value,
                courseId: form.querySelector('#registration-courseId').value,
                totalPaid: parseFloat(form.querySelector('#registration-totalPaid').value || 0),
                discount: parseFloat(form.querySelector('#registration-discount').value || 0),
                registrationDate: new Date().toISOString().split('T')[0],
            };
            try {
                if (id) {
                    await db.collection('registrations').doc(id).update(data);
                    showToast("تم تعديل التسجيل بنجاح.");
                } else {
                    const docRef = await db.collection('registrations').add(data);
                    showToast("تم تسجيل المشترك في الدورة بنجاح.");
                    if (data.totalPaid > 0) {
                        await db.collection('payments').add({
                            registrationId: docRef.id,
                            amount: data.totalPaid,
                            date: new Date().toISOString().split('T')[0]
                        });
                        showToast("تم تسجيل الدفعة الأولية تلقائيًا.");
                    }
                }
            } catch (error) {
                console.error("Error saving registration: ", error);
                showToast("فشل حفظ بيانات التسجيل.", true);
            }
        }, true);

        const regModal = document.getElementById('registration-modal');
        const regCourseSelect = regModal.querySelector('#registration-courseId');
        const regDiscountInput = regModal.querySelector('#registration-discount');
        const regTotalPaidInput = regModal.querySelector('#registration-totalPaid');
        const regStatusDisplay = regModal.querySelector('#registration-paymentStatusDisplay');
        const regPriceDisplay = regModal.querySelector('#registration-coursePrice');

        const updateRegPaymentStatus = () => {
            const selectedCourse = courses.find(c => c.id == regCourseSelect.value);
            if (!selectedCourse) {
                regPriceDisplay.value = '';
                regStatusDisplay.value = '';
                return;
            };

            const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
            regPriceDisplay.value = `${selectedCourse.price} ${currency}`;

            const discount = parseFloat(regDiscountInput.value) || 0;
            const totalPaid = parseFloat(regTotalPaidInput.value) || 0;
            const finalPrice = selectedCourse.price - discount;
            const remaining = finalPrice - totalPaid;

            if (remaining <= 0) {
                regStatusDisplay.value = translations[currentLang].paid;
                regStatusDisplay.style.color = 'green';
            } else {
                regStatusDisplay.value = `${translations[currentLang].remaining}: ${remaining.toLocaleString()} ${currency}`;
                regStatusDisplay.style.color = '#D97706';
            }
        };
        [regCourseSelect, regDiscountInput, regTotalPaidInput].forEach(el => el.addEventListener('input', updateRegPaymentStatus));
        

        // Modal for COURSE
        const courseModalContent = `<input type="hidden" id="course-id">
            <div class="space-y-2">
                <div><label for="course-name" class="block text-sm font-medium text-gray-700" data-lang-key="name">اسم الدورة</label><input id="course-name" type="text" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="course-price" class="block text-sm font-medium text-gray-700" data-lang-key="course_price">قيمتها (دينار)</label><input id="course-price" type="number" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="course-date" class="block text-sm font-medium text-gray-700" data-lang-key="date">تاريخ انعقادها</label><input id="course-date" type="date" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="course-accreditedPoints" class="block text-sm font-medium text-gray-700" data-lang-key="accredited_points">قيمة النقاط المعتمدة</label><input id="course-accreditedPoints" type="number" value="0" class="mt-1 p-2 border rounded w-full"></div>
                <div><label for="course-evaluationFormUrl" class="block text-sm font-medium text-gray-700" data-lang-key="evaluation_form_link">رابط نموذج التقييم</label><input id="course-evaluationFormUrl" type="url" class="mt-1 p-2 border rounded w-full" placeholder="https://docs.google.com/forms/..."></div>
                <div><label for="course-evaluationResultsUrl" class="block text-sm font-medium text-gray-700" data-lang-key="evaluation_results_link">رابط نتائج التقييم</label><input id="course-evaluationResultsUrl" type="url" class="mt-1 p-2 border rounded w-full" placeholder="https://docs.google.com/spreadsheets/..."></div>
            </div>
            <div class="mt-6 flex justify-end"><button type="submit" class="bg-purple-600 text-white px-6 py-2 rounded-md" data-lang-key="save">${translations.ar.save}</button></div>`;
        
        createModal('course-modal', 'add_course', courseModalContent, async (form) => {
            const id = form.querySelector('#course-id').value;
            const data = {
                name: form.querySelector('#course-name').value, 
                price: parseFloat(form.querySelector('#course-price').value), 
                date: form.querySelector('#course-date').value, 
                accreditedPoints: parseFloat(form.querySelector('#course-accreditedPoints').value || 0), 
                evaluationFormUrl: form.querySelector('#course-evaluationFormUrl').value, 
                evaluationResultsUrl: form.querySelector('#course-evaluationResultsUrl').value
            };
            try {
                if(id){ 
                    await db.collection('courses').doc(id).update(data);
                    showToast("تم تعديل الدورة بنجاح.");
                } else { 
                    await db.collection('courses').add(data);
                    showToast("تمت إضافة الدورة بنجاح.");
                }
            } catch(error) {
                console.error("Error saving course: ", error);
                showToast("فشل حفظ الدورة.", true);
            }
        });

        // Modal for PAYMENT
        const paymentModalContent = `<div class="space-y-4">
                <div>
                    <label for="payment-subscriberId" class="block text-sm font-medium text-gray-700" data-lang-key="subscriber_name">المشترك</label>
                    <select id="payment-subscriberId" class="mt-1 p-2 border rounded w-full" required><option value="">-- اختر مشتركًا --</option></select>
                </div>
                <div id="payment-registration-wrapper" class="hidden">
                    <label for="payment-registrationId" class="block text-sm font-medium text-gray-700" data-lang-key="course">اختر الدورة المسجل بها</label>
                    <select id="payment-registrationId" class="mt-1 p-2 border rounded w-full" required></select>
                </div>
                <div id="payment-context-info" class="p-4 bg-gray-50 rounded-lg space-y-2 hidden text-sm"></div>
                <div>
                    <label for="payment-amount" class="block text-sm font-medium text-gray-700" data-lang-key="amount_paid">المبلغ المدفوع (دينار)</label>
                    <input id="payment-amount" type="number" step="0.01" class="mt-1 p-2 border rounded w-full" required>
                </div>
                <div>
                    <label for="payment-date" class="block text-sm font-medium text-gray-700" data-lang-key="payment_date">تاريخ الدفعة</label>
                    <input id="payment-date" type="date" value="${new Date().toISOString().split('T')[0]}" class="mt-1 p-2 border rounded w-full" required>
                </div>
            </div>
            <div class="mt-6 flex justify-end">
                <button type="submit" class="bg-green-600 text-white px-6 py-2 rounded-md" data-lang-key="save">${translations.ar.save}</button>
            </div>`;
        createModal('payment-modal', 'add_payment', paymentModalContent, async (form) => {
            const registrationId = form.querySelector('#payment-registrationId').value;
            const amount = parseFloat(form.querySelector('#payment-amount').value);
            if (!registrationId || !amount) {
                showToast("الرجاء اختيار مشترك وتسجيله والمبلغ.", true);
                return;
            }
            const data = {
                registrationId: registrationId, 
                amount: amount, 
                date: form.querySelector('#payment-date').value
            };
            
            try {
                await db.collection('payments').add(data);
                const registrationRef = db.collection('registrations').doc(registrationId);
                await registrationRef.update({
                    totalPaid: firebase.firestore.FieldValue.increment(amount)
                });
                showToast("تمت إضافة الدفعة بنجاح.");
            } catch(error) {
                console.error("Error adding payment: ", error);
                showToast("فشل إضافة الدفعة.", true);
            }
        });

        const paymentModal = document.getElementById('payment-modal');
        const paymentSubscriberSelect = paymentModal.querySelector('#payment-subscriberId');
        const paymentRegistrationWrapper = paymentModal.querySelector('#payment-registration-wrapper');
        const paymentRegistrationSelect = paymentModal.querySelector('#payment-registrationId');
        const paymentContextInfo = paymentModal.querySelector('#payment-context-info');

        paymentSubscriberSelect.addEventListener('change', async () => {
            const subscriberId = paymentSubscriberSelect.value;
            paymentContextInfo.classList.add('hidden');
            paymentRegistrationSelect.innerHTML = '';
            paymentRegistrationWrapper.classList.add('hidden');

            if (!subscriberId) return;

            const subscriberRegistrations = registrations.filter(r => r.subscriberId === subscriberId);
            
            if (subscriberRegistrations.length > 0) {
                let optionsHtml = `<option value="">-- اختر الدورة --</option>`;
                subscriberRegistrations.forEach(reg => {
                    const course = courses.find(c => c.id === reg.courseId);
                    if (course) {
                        optionsHtml += `<option value="${reg.id}">${course.name}</option>`;
                    }
                });
                paymentRegistrationSelect.innerHTML = optionsHtml;
                paymentRegistrationWrapper.classList.remove('hidden');
            } else {
                showToast("هذا المشترك غير مسجل في أي دورة.", true);
            }
        });

        paymentRegistrationSelect.addEventListener('change', () => {
            const registrationId = paymentRegistrationSelect.value;
            if (!registrationId) {
                paymentContextInfo.classList.add('hidden');
                return;
            }
            const reg = registrations.find(r => r.id === registrationId);
            const course = courses.find(c => c.id === reg.courseId);
            if (!reg || !course) return;

            const currency = currentLang === 'ar' ? 'دينار' : 'JOD';
            const totalDue = (course.price || 0) - (reg.discount || 0);
            const paidSoFar = reg.totalPaid || 0;
            const remaining = totalDue - paidSoFar;

            paymentContextInfo.innerHTML = `
                <p><strong><span data-lang-key="course">الدورة</span>:</strong> <span>${course.name}</span></p>
                <p><strong><span data-lang-key="total_due">المبلغ المستحق</span>:</strong> <span>${totalDue.toLocaleString()} ${currency}</span></p>
                <p><strong><span data-lang-key="paid_so_far">المدفوع حتى الآن</span>:</strong> <span>${paidSoFar.toLocaleString()} ${currency}</span></p>
                <p class="font-bold"><strong><span data-lang-key="remaining_balance">الرصيد المتبقي</span>:</strong> <span class="${remaining > 0 ? 'text-red-600' : 'text-green-600'}">${remaining.toLocaleString()} ${currency}</span></p>
            `;
            setLanguage(currentLang);
            paymentContextInfo.classList.remove('hidden');
        });

        // Modal for EXPENSE
        const expenseModalContent = `<input type="hidden" id="expense-id">
            <div class="space-y-2">
                <div><label for="expense-description" class="block text-sm font-medium text-gray-700" data-lang-key="description">الوصف</label><input id="expense-description" type="text" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="expense-category" class="block text-sm font-medium text-gray-700" data-lang-key="category">تصنيف المصروف</label><input id="expense-category" type="text" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="expense-courseId" class="block text-sm font-medium text-gray-700" data-lang-key="course">ربط بدورة (اختياري)</label><select id="expense-courseId" class="mt-1 p-2 border rounded w-full"><option value="">-- ${translations.ar.general_expense} --</option></select></div>
                <div><label for="expense-amount" class="block text-sm font-medium text-gray-700" data-lang-key="amount">المبلغ (دينار)</label><input id="expense-amount" type="number" step="0.01" class="mt-1 p-2 border rounded w-full" required></div>
                <div><label for="expense-date" class="block text-sm font-medium text-gray-700" data-lang-key="date">التاريخ</label><input id="expense-date" type="date" class="mt-1 p-2 border rounded w-full" required></div>
            </div>
            <div class="mt-6 flex justify-end"><button type="submit" class="bg-red-600 text-white px-6 py-2 rounded-md" data-lang-key="save">${translations.ar.save}</button></div>`;
        createModal('expense-modal', 'add_expense', expenseModalContent, async (form) => {
            const id = form.querySelector('#expense-id').value;
            const data = {
                description: form.querySelector('#expense-description').value,
                category: form.querySelector('#expense-category').value,
                courseId: form.querySelector('#expense-courseId').value || null,
                amount: parseFloat(form.querySelector('#expense-amount').value),
                date: form.querySelector('#expense-date').value
            };
            try {
                if(id){ 
                    await db.collection('expenses').doc(id).update(data);
                    showToast("تم تعديل المصروف بنجاح.");
                } else { 
                    await db.collection('expenses').add(data);
                    showToast("تمت إضافة المصروف بنجاح.");
                }
            } catch(error) {
                console.error("Error saving expense: ", error);
                showToast("فشل حفظ المصروف.", true);
            }
        });

        // Display-only modals
        const certificateModalContent = `<div id="certificate-content" class="bg-white p-4 sm:p-8 rounded-lg border-4 border-gray-800" dir="ltr">
                <div class="text-center"><img src="https://i.ibb.co/gZ7Y2jV/460402954-1070774268388158-2141167469520485355-n.jpg" alt="Logo" class="w-24 h-24 mx-auto mb-4 object-contain"><h1 class="text-2xl sm:text-4xl font-bold text-gray-800">Hippocrates Training Academy</h1><p class="text-lg sm:text-2xl mt-4">Certificate of Attendance</p></div>
                <div class="mt-12 text-center"><p class="text-base sm:text-lg">This is to certify that</p><h2 id="cert-subscriber-name" class="text-xl sm:text-3xl font-semibold my-4"></h2><p class="text-base sm:text-lg">has successfully attended the course</p><h3 id="cert-course-name" class="text-lg sm:text-2xl font-medium my-4"></h3><p class="text-base sm:text-lg">on <span id="cert-date"></span></p></div>
                <div class="mt-16 flex justify-between items-center"><p class="text-sm"><b>Official Signature</b><br>___________________</p><div id="cert-qr-code" class="w-24 h-24"></div></div>
            </div>
            <div class="mt-4 text-center"><button id="print-cert-btn" type="button" class="bg-green-600 text-white px-6 py-2 rounded-md"><i class="fas fa-print mr-2"></i><span data-lang-key="print">${translations.ar.print}</span></button></div>`;
        createModal('certificate-modal', 'issue_certificate', certificateModalContent, null, true);

        const invoiceModalContent = `<div id="invoice-content" class="bg-white p-4 sm:p-8 rounded-lg border-2 border-gray-300" dir="ltr">
                <div class="flex justify-between items-start mb-8"><img src="https://i.ibb.co/gZ7Y2jV/460402954-1070774268388158-2141167469520485355-n.jpg" alt="Logo" class="w-24 h-24 object-contain"><div class="text-right"> <h2 class="text-3xl font-bold">INVOICE</h2> <p>Date: <span id="invoice-date"></span></p> </div></div>
                <div class="mb-8"> <h3 class="font-bold border-b pb-2 mb-2">Bill To:</h3> <p id="invoice-subscriber-name"></p></div>
                <table class="w-full mb-8"><thead><tr class="bg-gray-200"><th class="text-left p-2">Course Name</th><th class="text-right p-2">Price</th></tr></thead><tbody><tr><td id="invoice-course-name" class="p-2"></td><td class="text-right p-2" id="invoice-course-price-cell"></td></tr></tbody></table>
                <div class="flex justify-end"><div class="w-full sm:w-1/2 text-right"><p class="flex justify-between"><span>Subtotal:</span><span id="invoice-subtotal"></span></p><p class="flex justify-between"><span>Discount:</span><span id="invoice-discount" class="text-red-500"></span></p><hr class="my-2"><p class="flex justify-between font-bold text-lg"><span>FINAL AMOUNT:</span><span id="invoice-final-amount"></span></p></div></div>
                <div class="flex justify-center mt-8"><div id="invoice-qr-code" class="w-24 h-24"></div></div>
            </div>
            <div class="mt-4 text-center"><button id="print-invoice-btn" type="button" class="bg-purple-600 text-white px-6 py-2 rounded-md"><i class="fas fa-print mr-2"></i><span data-lang-key="print">${translations.ar.print}</span></button></div>`;
        createModal('invoice-modal', 'invoice', invoiceModalContent, null, true);
        
        createModal('registration-details-modal', 'registration_details', `<div class="details-container"></div>`, null, true);
        createModal('course-subscribers-modal', 'subscribers_in_course', `<div class="subscribers-list-container"></div>`, null);

        // Add button listeners
        document.getElementById('add-registration-btn').addEventListener('click', () => openModal('registration-modal', 'add_registration'));
        document.getElementById('add-subscriber-btn').addEventListener('click', () => openModal('subscriber-modal', 'add_subscriber'));
        document.getElementById('add-course-btn').addEventListener('click', () => openModal('course-modal', 'add_course'));
        document.getElementById('add-payment-btn').addEventListener('click', () => openModal('payment-modal', 'add_payment'));
        document.getElementById('add-expense-btn').addEventListener('click', () => openModal('expense-modal', 'add_expense'));
        document.getElementById('print-cert-btn').addEventListener('click', () => printContent('certificate-content'));
        document.getElementById('print-invoice-btn').addEventListener('click', () => printContent('invoice-content'));
        document.getElementById('backup-all-btn').addEventListener('click', () => exportAllToZip());
        document.getElementById('delete-all-data-btn').addEventListener('click', deleteAllCloudData);
        document.getElementById('registration-search-input').addEventListener('input', (e) => renderRegistrations(e.target.value));
    }

    // --- UTILITY FUNCTIONS ---
    function printContent(elementId) {
        const content = document.getElementById(elementId).innerHTML;
        const win=window.open('','','height=800,width=800');
        win.document.write(`<html><head><title>Print</title><script src="https://cdn.tailwindcss.com"><\/script><style>body{-webkit-print-color-adjust: exact;}</style></head><body class="p-8">${content}</body></html>`);
        win.document.close();
        win.focus();
        setTimeout(()=>win.print(),500);
    }
    
    function convertToCsv(data, headers) {
        let csvContent = "\uFEFF";
        csvContent += headers.join(',') + '\r\n';
        data.forEach(row => {
            const values = headers.map(header => {
                let value = row[header];
                if (typeof value === 'string' && value.includes(',')) return `"${value}"`;
                return value !== null && value !== undefined ? value : '';
            });
            csvContent += values.join(',') + '\r\n';
        });
        return csvContent;
    }

    async function exportAllToZip() {
        const zip = new JSZip();
        
        const dataToExport = {
            courses: { data: courses, headers: ['id', 'name', 'price', 'date', 'accreditedPoints', 'evaluationFormUrl', 'evaluationResultsUrl']},
            subscribers: { data: subscribers, headers: ['id', 'nameAr', 'nameEn', 'specialty', 'phone', 'email', 'nationalId', 'professionId']},
            registrations: { data: registrations, headers: ['id', 'subscriberId', 'courseId', 'totalPaid', 'discount', 'registrationDate', 'certificateId']},
            payments: { data: payments, headers: ['id', 'registrationId', 'amount', 'date']},
            expenses: { data: expenses, headers: ['id', 'description', 'category', 'amount', 'date', 'courseId']}
        };

        for (const key in dataToExport) {
            const { data, headers } = dataToExport[key];
            zip.file(`${key}.csv`, convertToCsv(data, headers));
        }

        const content = await zip.generateAsync({ type: "blob" });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(content);
        link.download = `hta-backup-${new Date().toISOString().split('T')[0]}.zip`;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }
    
    async function deleteAllCloudData() {
        if (!confirm(translations[currentLang].delete_all_data_desc)) return;

        showToast("بدء عملية الحذف... قد يستغرق هذا بعض الوقت.");
        document.getElementById('loading-overlay').style.display = 'flex';

        const collectionsToDelete = ['payments', 'expenses', 'registrations', 'courses', 'subscribers'];
        try {
            for (const collectionName of collectionsToDelete) {
                const snapshot = await db.collection(collectionName).limit(500).get(); // Limit to avoid huge reads
                if(snapshot.empty) continue;

                const batch = db.batch();
                snapshot.docs.forEach(doc => {
                    batch.delete(doc.ref);
                });
                await batch.commit();
                // Repeat if collection is larger than 500 docs
            }
            showToast("تم حذف جميع البيانات السحابية بنجاح.");
        } catch(error) {
            console.error("Error deleting all data:", error);
            showToast("حدث خطأ أثناء حذف البيانات.", true);
        } finally {
            document.getElementById('loading-overlay').style.display = 'none';
        }
    }

    // --- MOBILE SIDEBAR ---
    const sidebar = document.getElementById('sidebar');
    const backdrop = document.getElementById('sidebar-backdrop');
    const openSidebar = () => { sidebar.classList.remove('translate-x-full'); backdrop.classList.remove('hidden'); };
    const closeSidebar = () => { sidebar.classList.add('translate-x-full'); backdrop.classList.add('hidden'); };
    document.getElementById('mobile-menu-button').addEventListener('click', openSidebar);
    backdrop.addEventListener('click', closeSidebar);
    
    // --- AUTHENTICATION LOGIC ---
    function initializeApp() {
        loginPage.classList.add('hidden');
        appContainer.classList.remove('hidden');
        document.getElementById('loading-overlay').style.display = 'flex';
        
        initializeModals();
        setLanguage('ar');
        showPage('dashboard');
        
        setupRealtimeListeners();
    }

    loginForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const email = document.getElementById('username').value;
        const password = document.getElementById('password').value;
        const errorP = document.getElementById('login-error');

        firebase.auth().signInWithEmailAndPassword(email, password)
            .then((userCredential) => {
                sessionStorage.setItem('isLoggedIn', 'true');
                errorP.classList.add('hidden');
            })
            .catch((error) => {
                console.error("Login failed: ", error.code);
                let errorKey = 'login_error';
                switch (error.code) {
                    case 'auth/user-not-found':
                    case 'auth/invalid-email':
                        errorKey = 'login_error_user';
                        break;
                    case 'auth/wrong-password':
                    case 'auth/invalid-credential':
                        errorKey = 'login_error_password';
                        break;
                }
                errorP.textContent = translations[currentLang][errorKey];
                errorP.classList.remove('hidden');
            });
    });

    logoutBtn.addEventListener('click', () => {
        firebase.auth().signOut().then(() => {
            sessionStorage.removeItem('isLoggedIn');
            window.location.reload();
        }).catch((error) => {
            console.error("Sign out error: ", error);
        });
    });

    // --- INITIALIZATION ---
    firebase.auth().onAuthStateChanged((user) => {
        if (user) {
            if(!initialDataLoaded) { 
               initializeApp();
            }
        } else {
            document.getElementById('loading-overlay').style.display = 'none';
            loginPage.classList.remove('hidden');
            appContainer.classList.add('hidden');
        }
    });

});
</script>
</body>
</html>

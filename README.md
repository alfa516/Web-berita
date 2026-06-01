<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Media Nusantara - Portal Berita Terpercaya</title>
    <!-- Tailwind CSS + Font Awesome -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Custom config Tailwind -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        'sans': ['Inter', 'system-ui', 'Segoe UI', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        /* transisi smooth & custom scroll */
        body {
            transition: background 0.2s;
        }
        .card-hover {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -12px rgba(0, 0, 0, 0.15);
        }
        .modal-transition {
            transition: opacity 0.2s ease;
        }
        /* truncate multi-line */
        .line-clamp-3 {
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .line-clamp-2 {
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans">

    <!-- Navbar -->
    <nav class="bg-white shadow-md sticky top-0 z-30">
        <div class="container mx-auto px-4 md:px-6 py-3 flex flex-wrap justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fas fa-newspaper text-blue-600 text-2xl"></i>
                <span class="text-xl font-bold text-gray-800">Media<span class="text-blue-600">Nusantara</span></span>
            </div>
            <div class="flex items-center gap-4">
                <a href="#" id="homeBtn" class="text-gray-600 hover:text-blue-600 font-medium transition">Beranda</a>
                <div id="adminNav" class="hidden">
                    <button id="addNewsBtn" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-1.5 rounded-full text-sm font-medium transition flex items-center gap-1"><i class="fas fa-plus-circle"></i> <span>Tulis Berita</span></button>
                </div>
                <div id="authSection">
                    <button id="loginBtn" class="border border-blue-600 text-blue-600 hover:bg-blue-50 px-4 py-1.5 rounded-full text-sm font-medium transition">Login Admin</button>
                    <button id="logoutBtn" class="hidden bg-gray-200 hover:bg-gray-300 text-gray-800 px-4 py-1.5 rounded-full text-sm font-medium transition"><i class="fas fa-sign-out-alt"></i> Logout</button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content: Berita Grid -->
    <main class="container mx-auto px-4 md:px-6 py-8">
        <div class="flex justify-between items-center mb-6 flex-wrap gap-3">
            <h1 class="text-2xl md:text-3xl font-bold text-gray-800 border-l-4 border-blue-600 pl-3">Berita Terkini</h1>
            <div class="text-sm text-gray-500"><i class="fas fa-calendar-alt mr-1"></i> <span id="liveDate"></span></div>
        </div>
        
        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-7">
            <!-- loading atau konten dinamis -->
            <div class="col-span-full text-center py-12 text-gray-400">Memuat berita...</div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t mt-12 py-6">
        <div class="container mx-auto px-4 text-center text-gray-500 text-sm">
            <p>&copy; 2025 Media Nusantara | Portal Berita Independen & Terpercaya</p>
            <p class="mt-1">Dikelola oleh Admin Handal</p>
        </div>
    </footer>

    <!-- MODAL LOGIN -->
    <div id="loginModal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 hidden modal-transition">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md p-6 mx-4 transform transition-all">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 class="text-xl font-bold">Akses Admin</h3>
                <button id="closeLoginModal" class="text-gray-400 hover:text-gray-600"><i class="fas fa-times text-xl"></i></button>
            </div>
            <p class="text-gray-600 mb-4 text-sm">Masukkan kredensial untuk mengelola berita (tambah, edit, hapus).</p>
            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
                    <input type="text" id="loginUsername" class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-blue-500 focus:border-blue-500" placeholder="admin">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
                    <input type="password" id="loginPassword" class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-blue-500 focus:border-blue-500" placeholder="••••••">
                </div>
                <button id="submitLogin" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 rounded-lg transition">Masuk Dashboard</button>
                <p class="text-xs text-gray-400 text-center mt-3">Default: admin / admin123</p>
            </div>
        </div>
    </div>

    <!-- MODAL FORM BERITA (Tambah/Edit) -->
    <div id="newsFormModal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 hidden modal-transition overflow-y-auto">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-2xl my-8 mx-4 p-6">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 id="formModalTitle" class="text-xl font-bold">Tambah Berita Baru</h3>
                <button id="closeFormModal" class="text-gray-400 hover:text-gray-600"><i class="fas fa-times text-xl"></i></button>
            </div>
            <form id="newsForm">
                <input type="hidden" id="editId" value="">
                <div class="mb-4">
                    <label class="block text-sm font-medium text-gray-700 mb-1">Judul Berita *</label>
                    <input type="text" id="newsTitle" required class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-blue-500" placeholder="Contoh: Gempa Terkini Guncang Kota">
                </div>
                <div class="mb-4">
                    <label class="block text-sm font-medium text-gray-700 mb-1">URL Gambar (thumbnail) *</label>
                    <input type="url" id="newsImage" required class="w-full border border-gray-300 rounded-lg px-4 py-2" placeholder="https://picsum.photos/400/200?random=1 atau URL gambar">
                    <p class="text-xs text-gray-400 mt-1">Gunakan URL gambar yang valid, misal dari unsplash atau placeholder</p>
                </div>
                <div class="mb-4">
                    <label class="block text-sm font-medium text-gray-700 mb-1">Isi Berita (Konten Lengkap) *</label>
                    <textarea id="newsContent" rows="6" required class="w-full border border-gray-300 rounded-lg px-4 py-2" placeholder="Tulis isi berita secara lengkap dan informatif..."></textarea>
                </div>
                <div class="flex justify-end gap-3 mt-2">
                    <button type="button" id="cancelFormBtn" class="px-5 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-50">Batal</button>
                    <button type="submit" class="px-5 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-lg font-medium">Simpan Berita</button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL DETAIL BERITA -->
    <div id="detailModal" class="fixed inset-0 bg-black/60 flex items-center justify-center z-50 hidden modal-transition overflow-y-auto">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-3xl my-8 mx-4 p-6">
            <div class="flex justify-between items-start">
                <h2 id="detailTitle" class="text-2xl font-bold text-gray-800 pr-6">Judul Berita</h2>
                <button id="closeDetailModal" class="text-gray-400 hover:text-gray-700 text-2xl"><i class="fas fa-times"></i></button>
            </div>
            <div class="mt-3 flex items-center gap-2 text-sm text-gray-500">
                <i class="fas fa-calendar-alt"></i> <span id="detailDate"></span>
            </div>
            <img id="detailImage" class="mt-4 w-full h-64 object-cover rounded-lg" src="" alt="thumbnail">
            <div id="detailContent" class="mt-5 text-gray-700 leading-relaxed whitespace-pre-line"></div>
            <div class="mt-6 flex justify-end">
                <button class="px-4 py-2 bg-gray-200 rounded-lg hover:bg-gray-300" id="closeDetailFooterBtn">Tutup</button>
            </div>
        </div>
    </div>

    <script>
        // ----- DATA & INIT -----
        let newsData = [];       // array of berita
        let isAdmin = false;     // status login admin
        let currentEditId = null;

        // Default credentials (bisa diubah sesuka admin, disimpan di localStorage)
        const DEFAULT_ADMIN = { username: 'admin', password: 'admin123' };

        // Load data dari localStorage
        function loadNewsFromStorage() {
            const stored = localStorage.getItem('newsAppData');
            if(stored) {
                newsData = JSON.parse(stored);
            } else {
                // Data dummy awal agar website tidak kosong
                newsData = [
                    {
                        id: 1710000000001,
                        title: "Pemerintah Luncurkan Program Digitalisasi UMKM",
                        image: "https://picsum.photos/id/20/400/250",
                        content: "Pemerintah hari ini meresmikan program akselerasi digital bagi UMKM di seluruh Indonesia. Program ini mencakup pelatihan e-commerce, bantuan infrastruktur digital, dan akses pembiayaan. Diharapkan dapat meningkatkan daya saing produk lokal.",
                        date: "12 Maret 2025"
                    },
                    {
                        id: 1710000000002,
                        title: "Gelaran Piala Dunia U-20 Resmi Dimulai",
                        image: "https://picsum.photos/id/29/400/250",
                        content: "Stadion Utama Gelora Bung Karno menjadi saksi pembukaan Piala Dunia U-20. Timnas Indonesia siap bertanding di babak penyisihan grup. Antusiasme penonton sangat tinggi dengan dukungan penuh dari masyarakat.",
                        date: "10 Maret 2025"
                    },
                    {
                        id: 1710000000003,
                        title: "Inovasi Teknologi AI Deteksi Dini Bencana",
                        image: "https://picsum.photos/id/96/400/250",
                        content: "Peneliti Indonesia mengembangkan kecerdasan buatan yang mampu memprediksi potensi bencana alam dengan akurasi tinggi. Sistem ini memanfaatkan data satelit dan sensor tanah.",
                        date: "8 Maret 2025"
                    }
                ];
                saveNewsToStorage();
            }
            renderNewsGrid();
        }

        function saveNewsToStorage() {
            localStorage.setItem('newsAppData', JSON.stringify(newsData));
        }

        // Helper format tanggal Indonesia
        function getFormattedDate() {
            const options = { year: 'numeric', month: 'long', day: 'numeric' };
            return new Date().toLocaleDateString('id-ID', options);
        }

        // Tambah berita
        function addNews(title, image, content) {
            const newNews = {
                id: Date.now(),
                title: title.trim(),
                image: image.trim(),
                content: content.trim(),
                date: getFormattedDate()
            };
            newsData.unshift(newNews); // berita terbaru di atas
            saveNewsToStorage();
            renderNewsGrid();
        }

        // Edit berita
        function updateNews(id, title, image, content) {
            const index = newsData.findIndex(n => n.id == id);
            if(index !== -1) {
                newsData[index] = {
                    ...newsData[index],
                    title: title.trim(),
                    image: image.trim(),
                    content: content.trim(),
                    date: getFormattedDate() // update tanggal editan
                };
                saveNewsToStorage();
                renderNewsGrid();
            }
        }

        // Hapus berita
        function deleteNews(id) {
            if(confirm("Apakah Anda yakin ingin menghapus berita ini?")) {
                newsData = newsData.filter(n => n.id != id);
                saveNewsToStorage();
                renderNewsGrid();
            }
        }

        // Render kartu berita
        function renderNewsGrid() {
            const grid = document.getElementById('newsGrid');
            if(!grid) return;
            if(newsData.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center py-16 bg-gray-100 rounded-xl"><i class="fas fa-newspaper text-5xl text-gray-400 mb-3"></i><p class="text-gray-500">Belum ada berita. ${isAdmin ? 'Klik "Tulis Berita" untuk memulai.' : 'Silakan login sebagai admin untuk menambah berita.'}</p></div>`;
                return;
            }

            grid.innerHTML = newsData.map(item => `
                <div class="bg-white rounded-xl overflow-hidden shadow-md card-hover flex flex-col h-full border border-gray-100">
                    <img src="${item.image}" alt="${escapeHtml(item.title)}" class="w-full h-48 object-cover" onerror="this.src='https://picsum.photos/id/1/400/250'">
                    <div class="p-5 flex flex-col flex-grow">
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-xs text-gray-400 bg-gray-100 px-2 py-1 rounded-full"><i class="far fa-calendar-alt mr-1"></i>${item.date}</span>
                            ${isAdmin ? `
                                <div class="flex gap-2">
                                    <button onclick="window.editNewsById(${item.id})" class="text-blue-500 hover:text-blue-700 bg-gray-100 p-1.5 rounded-full w-8 h-8 flex items-center justify-center"><i class="fas fa-edit text-sm"></i></button>
                                    <button onclick="window.deleteNewsById(${item.id})" class="text-red-500 hover:text-red-700 bg-gray-100 p-1.5 rounded-full w-8 h-8 flex items-center justify-center"><i class="fas fa-trash-alt text-sm"></i></button>
                                </div>
                            ` : ''}
                        </div>
                        <h2 class="font-bold text-xl mt-2 mb-2 text-gray-800 line-clamp-2 cursor-pointer hover:text-blue-600 transition" onclick="showDetail(${item.id})">${escapeHtml(item.title)}</h2>
                        <p class="text-gray-600 text-sm line-clamp-3 mb-4">${escapeHtml(item.content.substring(0, 120))}${item.content.length > 120 ? '...' : ''}</p>
                        <div class="mt-auto pt-2">
                            <button onclick="showDetail(${item.id})" class="text-blue-600 text-sm font-medium hover:underline flex items-center gap-1">Baca selengkapnya <i class="fas fa-arrow-right text-xs"></i></button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // simple escape XSS
        function escapeHtml(str) {
            if(!str) return '';
            return str.replace(/[&<>]/g, function(m) {
                if(m === '&') return '&amp;';
                if(m === '<') return '&lt;';
                if(m === '>') return '&gt;';
                return m;
            }).replace(/[\uD800-\uDBFF][\uDC00-\uDFFF]/g, function(c) {
                return c;
            });
        }

        // Show detail modal
        window.showDetail = function(id) {
            const news = newsData.find(n => n.id == id);
            if(news) {
                document.getElementById('detailTitle').innerText = news.title;
                document.getElementById('detailDate').innerText = news.date;
                document.getElementById('detailImage').src = news.image;
                document.getElementById('detailContent').innerHTML = escapeHtml(news.content).replace(/\n/g, '<br>');
                document.getElementById('detailModal').classList.remove('hidden');
            }
        }

        // Edit by admin (global)
        window.editNewsById = function(id) {
            if(!isAdmin) {
                alert("Anda belum login sebagai admin.");
                return;
            }
            const news = newsData.find(n => n.id == id);
            if(news) {
                document.getElementById('editId').value = news.id;
                document.getElementById('newsTitle').value = news.title;
                document.getElementById('newsImage').value = news.image;
                document.getElementById('newsContent').value = news.content;
                document.getElementById('formModalTitle').innerText = "Edit Berita";
                document.getElementById('newsFormModal').classList.remove('hidden');
            }
        }

        window.deleteNewsById = function(id) {
            if(!isAdmin) {
                alert("Login admin diperlukan.");
                return;
            }
            deleteNews(id);
        }

        // Admin login / logout
        function updateAdminUI() {
            const adminNav = document.getElementById('adminNav');
            const loginBtn = document.getElementById('loginBtn');
            const logoutBtn = document.getElementById('logoutBtn');
            if(isAdmin) {
                adminNav.classList.remove('hidden');
                loginBtn.classList.add('hidden');
                logoutBtn.classList.remove('hidden');
            } else {
                adminNav.classList.add('hidden');
                loginBtn.classList.remove('hidden');
                logoutBtn.classList.add('hidden');
            }
            renderNewsGrid(); // refresh untuk muncul icon edit/hapus
        }

        function login(username, password) {
            let storedAdmin = localStorage.getItem('adminCredentials');
            let valid = false;
            if(storedAdmin) {
                const cred = JSON.parse(storedAdmin);
                if(cred.username === username && cred.password === password) valid = true;
            } else {
                if(username === DEFAULT_ADMIN.username && password === DEFAULT_ADMIN.password) valid = true;
            }
            if(valid) {
                isAdmin = true;
                localStorage.setItem('isAdminLoggedIn', 'true');
                updateAdminUI();
                document.getElementById('loginModal').classList.add('hidden');
                alert("Login berhasil! Anda sekarang admin.");
            } else {
                alert("Username atau password salah.");
            }
        }

        function logout() {
            isAdmin = false;
            localStorage.removeItem('isAdminLoggedIn');
            updateAdminUI();
            alert("Anda telah logout dari mode admin.");
        }

        // Cek session saat load
        function checkAdminSession() {
            const session = localStorage.getItem('isAdminLoggedIn');
            if(session === 'true') {
                isAdmin = true;
            } else {
                isAdmin = false;
            }
            updateAdminUI();
        }

        // Modal form submit (tambah / edit)
        document.getElementById('newsForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const id = document.getElementById('editId').value;
            const title = document.getElementById('newsTitle').value;
            const image = document.getElementById('newsImage').value;
            const content = document.getElementById('newsContent').value;
            if(!title || !image || !content) {
                alert("Semua field harus diisi!");
                return;
            }
            if(id) {
                updateNews(parseInt(id), title, image, content);
            } else {
                addNews(title, image, content);
            }
            // reset form & tutup modal
            document.getElementById('newsForm').reset();
            document.getElementById('editId').value = '';
            document.getElementById('newsFormModal').classList.add('hidden');
        });

        // Event Listeners UI
        document.getElementById('addNewsBtn')?.addEventListener('click', () => {
            if(!isAdmin) { alert("Silakan login sebagai admin terlebih dahulu."); return; }
            document.getElementById('newsForm').reset();
            document.getElementById('editId').value = '';
            document.getElementById('formModalTitle').innerText = "Tambah Berita Baru";
            document.getElementById('newsFormModal').classList.remove('hidden');
        });
        document.getElementById('closeFormModal')?.addEventListener('click', () => {
            document.getElementById('newsFormModal').classList.add('hidden');
        });
        document.getElementById('cancelFormBtn')?.addEventListener('click', () => {
            document.getElementById('newsFormModal').classList.add('hidden');
        });
        document.getElementById('loginBtn')?.addEventListener('click', () => {
            document.getElementById('loginModal').classList.remove('hidden');
            document.getElementById('loginUsername').value = '';
            document.getElementById('loginPassword').value = '';
        });
        document.getElementById('closeLoginModal')?.addEventListener('click', () => {
            document.getElementById('loginModal').classList.add('hidden');
        });
        document.getElementById('submitLogin')?.addEventListener('click', () => {
            const user = document.getElementById('loginUsername').value;
            const pass = document.getElementById('loginPassword').value;
            login(user, pass);
        });
        document.getElementById('logoutBtn')?.addEventListener('click', logout);
        document.getElementById('closeDetailModal')?.addEventListener('click', () => {
            document.getElementById('detailModal').classList.add('hidden');
        });
        document.getElementById('closeDetailFooterBtn')?.addEventListener('click', () => {
            document.getElementById('detailModal').classList.add('hidden');
        });
        // Click modal background close
        window.onclick = function(e) {
            if(e.target === document.getElementById('loginModal')) document.getElementById('loginModal').classList.add('hidden');
            if(e.target === document.getElementById('newsFormModal')) document.getElementById('newsFormModal').classList.add('hidden');
            if(e.target === document.getElementById('detailModal')) document.getElementById('detailModal').classList.add('hidden');
        }

        // Live Date
        function setLiveDate() {
            const now = new Date();
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('liveDate').innerText = now.toLocaleDateString('id-ID', options);
        }
        setLiveDate();
        
        // Inisialisasi
        loadNewsFromStorage();
        checkAdminSession();
        
        // Home button refresh scroll
        document.getElementById('homeBtn')?.addEventListener('click', (e) => {
            e.preventDefault();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            renderNewsGrid();
        });

        // Jika admin ingin mengubah password default (optional) simpan ke localStorage, tapi untuk fitur sederhana bisa diubah via console, biarkan saja.
        // Untuk memungkinkan admin menyimpan kredensial custom setelah login pertama
        if(!localStorage.getItem('adminCredentials')) {
            // simpan default ke storage agar nanti bisa diubah via dev, tapi biarkan saja
            localStorage.setItem('adminCredentials', JSON.stringify(DEFAULT_ADMIN));
        }
    </script>
</body>
</html>

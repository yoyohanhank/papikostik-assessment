<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Asesmen Tes Papikostik</title>
  <!-- Tailwind CSS untuk Styling -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- html2pdf Library untuk export ke PDF -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
  <style>
    .hidden-step { display: none; }
  </style>
</head>
<body class="bg-slate-50 font-sans text-slate-800 min-h-screen flex flex-col justify-between">

  <!-- Header / Navbar -->
  <header class="bg-indigo-700 text-white py-4 px-6 shadow-md flex justify-between items-center sticky top-0 z-50">
    <h1 class="text-xl font-bold tracking-wide">Papikostik Online Assessment</h1>
    <div id="timer-box" class="hidden bg-red-600 px-4 py-1 rounded-full text-sm font-semibold tracking-wider">
      Sisa Waktu: <span id="timer">35:00</span>
    </div>
  </header>

  <!-- Main Container -->
  <main class="max-w-3xl mx-auto my-8 p-6 bg-white rounded-xl shadow-lg w-full">

    <!-- STEP 1: Form Data Kandidat -->
    <div id="step-1">
      <h2 class="text-2xl font-bold mb-4 text-indigo-900 border-b pb-2">Informasi Kandidat</h2>
      <p class="text-gray-600 mb-6">Silakan lengkapi data diri Anda sebelum memulai asesmen.</p>
      
      <form id="form-kandidat" onsubmit="event.preventDefault(); goToStep(2);">
        <div class="mb-4">
          <label class="block text-sm font-semibold mb-2">Nama Lengkap *</label>
          <input type="text" id="nama" required placeholder="Masukkan nama lengkap Anda" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500 focus:outline-none">
        </div>
        <div class="mb-6">
          <label class="block text-sm font-semibold mb-2">Nomor HP / WhatsApp *</label>
          <input type="tel" id="nohp" required placeholder="Contoh: 08123456789" class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500 focus:outline-none">
        </div>
        <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 rounded-lg transition duration-200">
          Lanjut ke Petunjuk
        </button>
      </form>
    </div>

    <!-- STEP 2: Petunjuk Pengerjaan -->
    <div id="step-2" class="hidden-step">
      <h2 class="text-2xl font-bold mb-4 text-indigo-900 border-b pb-2">Petunjuk Pengerjaan</h2>
      <div class="space-y-4 text-gray-700 mb-8 leading-relaxed">
        <p>1. Tes ini terdiri dari <strong>90 pasangan pernyataan</strong>.</p>
        <p>2. Pilih salah satu dari dua pernyataan (A atau B) yang <strong>paling menggambarkan diri Anda</strong>.</p>
        <p>3. Tidak ada jawaban benar atau salah. Jawablah secara jujur dan spontan sesuai kondisi Anda saat ini.</p>
        <p>4. Alokasi waktu maksimal adalah <strong>35 menit</strong>. Timer akan berjalan otomatis saat Anda menekan tombol "Mulai Pengerjaan".</p>
      </div>
      <button onclick="startTest()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-lg transition duration-200">
        Mulai Pengerjaan
      </button>
    </div>

    <!-- STEP 3: Pengerjaan Soal -->
    <div id="step-3" class="hidden-step">
      <!-- Progress Bar -->
      <div class="mb-6">
        <div class="flex justify-between text-sm font-medium mb-1">
          <span id="question-number-text">Soal 1 dari 90</span>
          <span id="progress-percentage">0%</span>
        </div>
        <div class="w-full bg-gray-200 rounded-full h-2.5">
          <div id="progress-bar" class="bg-indigo-600 h-2.5 rounded-full" style="width: 0%"></div>
        </div>
      </div>

      <!-- Question Card -->
      <div class="bg-slate-50 p-6 rounded-lg border border-slate-200 mb-6">
        <p class="text-sm font-semibold text-slate-500 mb-4">Pilih salah satu pernyataan di bawah ini:</p>
        <div class="space-y-3">
          <button onclick="selectAnswer('A')" id="btn-a" class="w-full text-left p-4 border rounded-lg bg-white hover:border-indigo-500 hover:bg-indigo-50 transition font-medium">
            <span class="font-bold text-indigo-600 mr-2">A.</span> <span id="text-option-a">Pernyataan A</span>
          </button>
          <button onclick="selectAnswer('B')" id="btn-b" class="w-full text-left p-4 border rounded-lg bg-white hover:border-indigo-500 hover:bg-indigo-50 transition font-medium">
            <span class="font-bold text-indigo-600 mr-2">B.</span> <span id="text-option-b">Pernyataan B</span>
          </button>
        </div>
      </div>

      <div class="flex justify-between">
        <button onclick="prevQuestion()" id="btn-prev" class="px-5 py-2 bg-gray-300 hover:bg-gray-400 text-gray-800 rounded-lg font-semibold disabled:opacity-50">
          Kembali
        </button>
      </div>
    </div>

    <!-- STEP 4: Hasil & Petunjuk Kirim -->
    <div id="step-4" class="hidden-step">
      <div class="text-center mb-6">
        <div class="inline-block bg-green-100 text-green-800 p-3 rounded-full mb-3">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
        </div>
        <h2 class="text-2xl font-bold text-slate-800">Tes Berhasil Diselesaikan!</h2>
        <p class="text-gray-600 mt-1">Terima kasih telah menyelesaikan asesmen Papikostik.</p>
      </div>

      <!-- Area PDF Konten -->
      <div id="pdf-content" class="bg-slate-50 p-6 rounded-lg border mb-6">
        <h3 class="text-lg font-bold border-b pb-2 mb-4 text-indigo-900">Ringkasan Hasil Asesmen</h3>
        <p><strong>Nama:</strong> <span id="res-nama"></span></p>
        <p><strong>No. HP:</strong> <span id="res-nohp"></span></p>
        <p><strong>Waktu Selesai:</strong> <span id="res-waktu"></span></p>
        
        <div class="mt-4">
          <h4 class="font-semibold mb-2">Jawaban Kandidat:</h4>
          <p id="res-jawaban-summary" class="text-xs bg-white p-3 border rounded text-gray-600 tracking-widest break-words max-h-40 overflow-y-auto"></p>
        </div>
      </div>

      <!-- Tombol Save/Download PDF -->
      <button onclick="downloadPDF()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg mb-6 flex justify-center items-center gap-2 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
        Save / Download Hasil (PDF)
      </button>

      <!-- Petunjuk Kirim Email -->
      <div class="bg-amber-50 border-l-4 border-amber-500 p-4 rounded text-amber-900 text-sm">
        <p class="font-bold mb-1">⚠️ PETUNJUK PENGIRIMAN:</p>
        <p>1. Silakan unduh hasil tes di atas dengan menekan tombol <strong>"Save / Download Hasil (PDF)"</strong>.</p>
        <p>2. Kirimkan file PDF tersebut melalui email ke: <a href="mailto:hr@1000daysfund.org" class="font-bold underline text-indigo-700">hr@1000daysfund.org</a></p>
        <p>3. Gunakan subjek email: <strong>Hasil Tes Papikostik - [Nama Anda]</strong></p>
      </div>
    </div>

  </main>

  <footer class="text-center py-4 text-xs text-gray-400">
    &copy; 2026 Assessment System. All rights reserved.
  </footer>

  <!-- Logic JavaScript -->
  <script>
    // Sample Data 90 Pertanyaan Papikostik (Placeholder/Format Standar)
    // Silakan disesuaikan teks pernyataannya jika diperlukan
    const questions = [];
    for(let i = 1; i <= 90; i++) {
      questions.push({
        id: i,
        optionA: `Saya adalah seorang pekerja keras (Soal ${i}A)`,
        optionB: `Saya tidak mudah murung (Soal ${i}B)`
      });
    }

    let currentStep = 1;
    let currentQuestionIndex = 0;
    let userAnswers = new Array(90).fill(null);
    let timerInterval;
    let timeRemaining = 35 * 60; // 35 menit dalam detik

    function goToStep(step) {
      document.getElementById(`step-${currentStep}`).classList.add('hidden-step');
      document.getElementById(`step-${step}`).classList.remove('hidden-step');
      currentStep = step;
    }

    function startTest() {
      goToStep(3);
      document.getElementById('timer-box').classList.remove('hidden');
      startTimer();
      renderQuestion();
    }

    function startTimer() {
      timerInterval = setInterval(() => {
        timeRemaining--;
        let minutes = Math.floor(timeRemaining / 60);
        let seconds = timeRemaining % 60;
        document.getElementById('timer').innerText = 
          `${minutes < 10 ? '0' : ''}${minutes}:${seconds < 10 ? '0' : ''}${seconds}`;

        if (timeRemaining <= 0) {
          clearInterval(timerInterval);
          alert('Waktu pengerjaan telah habis!');
          finishTest();
        }
      }, 1000);
    }

    function renderQuestion() {
      const q = questions[currentQuestionIndex];
      document.getElementById('question-number-text').innerText = `Soal ${q.id} dari 90`;
      document.getElementById('text-option-a').innerText = q.optionA;
      document.getElementById('text-option-b').innerText = q.optionB;

      // Update progress bar
      const progress = ((currentQuestionIndex + 1) / 90) * 100;
      document.getElementById('progress-bar').style.width = `${progress}%`;
      document.getElementById('progress-percentage').innerText = `${Math.round(progress)}%`;

      // Disable/Enable Tombol Prev
      document.getElementById('btn-prev').disabled = currentQuestionIndex === 0;
    }

    function selectAnswer(choice) {
      userAnswers[currentQuestionIndex] = choice;

      if (currentQuestionIndex < 89) {
        currentQuestionIndex++;
        renderQuestion();
      } else {
        finishTest();
      }
    }

    function prevQuestion() {
      if (currentQuestionIndex > 0) {
        currentQuestionIndex--;
        renderQuestion();
      }
    }

    function finishTest() {
      clearInterval(timerInterval);
      document.getElementById('timer-box').classList.add('hidden');

      // Populate Data ke Step 4
      const nama = document.getElementById('nama').value;
      const nohp = document.getElementById('nohp').value;
      const now = new Date().toLocaleString('id-ID');

      document.getElementById('res-nama').innerText = nama;
      document.getElementById('res-nohp').innerText = nohp;
      document.getElementById('res-waktu').innerText = now;
      document.getElementById('res-jawaban-summary').innerText = userAnswers.map((ans, idx) => `${idx+1}:${ans || '-'}`).join(', ');

      goToStep(4);
    }

    function downloadPDF() {
      const element = document.getElementById('pdf-content');
      const namaKandidat = document.getElementById('nama').value || 'Kandidat';
      
      const opt = {
        margin:       0.5,
        filename:     `Hasil_Papikostik_${namaKandidat.replace(/\s+/g, '_')}.pdf`,
        image:        { type: 'jpeg', quality: 0.98 },
        html2canvas:  { scale: 2 },
        jsPDF:        { unit: 'in', format: 'letter', orientation: 'portrait' }
      };

      html2pdf().set(opt).from(element).save();
    }
  </script>
</body>
</html>

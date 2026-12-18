<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>เช็คลิสต์รายการขาย — ร้านวัยรุ่นสร้างตัว (โปรไฟล์ • ไฟล์แนบ • TTS)</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap');
    :root {
      font-family: 'Noto Sans Thai', 'Inter', system-ui, -apple-system, sans-serif;
    }
    body {
      background-color: #f1f5f9;
      color: #0f172a;
    }
    .tab-btn-active {
      background-color: #059669;
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(5, 150, 105, 0.25);
    }
    .check-row {
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }
    .check-row.is-checked {
      background-color: #f0fdf4;
      border-color: #a7f3d0;
    }
    .check-row.is-checked .item-title {
      text-decoration: line-through;
      color: #475569;
    }
    .tts-speaking {
      animation: ttsPulse 1.1s infinite ease-in-out;
      background-color: #fef3c7 !important;
      color: #92400e !important;
      border-color: #f59e0b !important;
    }
    @keyframes ttsPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @media print {
      body {
        background: #ffffff !important;
      }
      .no-print {
        display: none !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="min-h-screen antialiased pb-16">

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed top-4 right-4 z-[70] flex flex-col gap-2 max-w-xs w-full pointer-events-none no-print"></div>

  <!-- Add Item Modal -->
  <div id="addModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-5 border border-slate-200">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-base font-bold text-slate-900">เพิ่มรายการเช็คลิสต์ใหม่</h3>
        <button id="closeAddModalBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 transition" aria-label="ปิดหน้าต่าง">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <form id="addItemForm" class="space-y-3">
        <div>
          <label for="newTitle" class="block text-xs font-semibold text-slate-700 mb-1">ชื่อรายการ *</label>
          <input id="newTitle" type="text" required placeholder="เช่น น้ำแข็งหลอด 2 กระสอบ" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div>
          <label for="newDetail" class="block text-xs font-semibold text-slate-700 mb-1">รายละเอียด / หมายเหตุ</label>
          <input id="newDetail" type="text" placeholder="เช่น ซื้อเพิ่มช่วงเย็น / ลูกค้าประจำ" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="newAmount" class="block text-xs font-semibold text-slate-700 mb-1">จำนวนเงิน (บาท)</label>
            <input id="newAmount" type="number" min="0" step="1" placeholder="0" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          </div>
          <div>
            <label for="newTab" class="block text-xs font-semibold text-slate-700 mb-1">หมวดหมู่ (แท็บ)</label>
            <select id="newTab" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 bg-white">
              <option value="dec5">ขาย &amp; สต็อก (5 ธ.ค. 69)</option>
              <option value="daily810">บิลขายรายวัน (8–10 ธ.ค.)</option>
              <option value="debts">ลูกค้าค้างชำระ</option>
              <option value="template">เช็กลิสต์ประจำวัน</option>
            </select>
          </div>
        </div>
        <div>
          <label for="newProfileSelect" class="block text-xs font-semibold text-slate-700 mb-1">ผูกโปรไฟล์ที่เกี่ยวข้อง</label>
          <select id="newProfileSelect" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 bg-white"></select>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button id="cancelAddBtn" type="button" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-100 hover:bg-slate-200 text-slate-700 transition">ยกเลิก</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-sm font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow transition">บันทึกรายการ</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Profile Modal (Manage / Add / Assign Profile) -->
  <div id="profileModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full max-h-[90vh] flex flex-col border border-slate-200 overflow-hidden">
      <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
        <div>
          <h3 id="profileModalTitle" class="text-base font-bold text-slate-900">จัดการโปรไฟล์ &amp; ผูกข้อมูล</h3>
          <p id="profileModalSub" class="text-xs text-slate-500 mt-0.5">เลือกโปรไฟล์ที่มีอยู่ หรือเพิ่มโปรไฟล์ใหม่พร้อมรูปภาพ</p>
        </div>
        <button id="closeProfileModalBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 transition" aria-label="ปิดหน้าต่างโปรไฟล์">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="p-5 overflow-y-auto space-y-4 flex-1">
        <div>
          <div class="text-xs font-semibold text-slate-700 mb-2">โปรไฟล์ทั้งหมด (กดเลือกเพื่อผูก/สลับ หรือกด 🔊 เพื่ออ่านออกเสียง)</div>
          <div id="profileListContainer" class="space-y-2"></div>
        </div>
        <form id="addProfileForm" class="bg-slate-50 rounded-xl p-4 border border-slate-200 space-y-3">
          <div class="text-xs font-bold text-slate-800">+ เพิ่มโปรไฟล์ใหม่</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div>
              <label for="profName" class="block text-[11px] font-semibold text-slate-600 mb-1">ชื่อโปรไฟล์ *</label>
              <input id="profName" type="text" required placeholder="เช่น ร้านวัยรุ่นสร้างตัว สาขา 2" class="w-full px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label for="profRole" class="block text-[11px] font-semibold text-slate-600 mb-1">บทบาท / ประเภท</label>
              <select id="profRole" class="w-full px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
                <option value="ร้านค้า / สาขา">ร้านค้า / สาขา</option>
                <option value="ผู้ดูแล / พนักงาน">ผู้ดูแล / พนักงาน</option>
                <option value="ลูกค้าประจำ">ลูกค้าประจำ</option>
                <option value="ซัพพลายเออร์">ซัพพลายเออร์</option>
                <option value="บัญชี / การเงิน">บัญชี / การเงิน</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div>
              <label for="profNote" class="block text-[11px] font-semibold text-slate-600 mb-1">รายละเอียด / เบอร์โทร / พิกัด</label>
              <input id="profNote" type="text" placeholder="เช่น โทร 061-345-1173 / นาทวี" class="w-full px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label for="profColor" class="block text-[11px] font-semibold text-slate-600 mb-1">สีประจำโปรไฟล์</label>
              <select id="profColor" class="w-full px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
                <option value="emerald">เขียว (Emerald)</option>
                <option value="indigo">น้ำเงินคราม (Indigo)</option>
                <option value="amber">ทองอำพัน (Amber)</option>
                <option value="rose">ชมพูแดง (Rose)</option>
                <option value="sky">ฟ้า (Sky)</option>
              </select>
            </div>
          </div>
          <div>
            <label for="profAvatarFile" class="block text-[11px] font-semibold text-slate-600 mb-1">อัปโหลดรูปโปรไฟล์ (ไม่บังคับ)</label>
            <input id="profAvatarFile" type="file" accept="image/*" class="w-full text-xs text-slate-600 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-emerald-100 file:text-emerald-800 hover:file:bg-emerald-200" />
          </div>
          <div class="flex justify-end">
            <button type="submit" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition shadow-sm">บันทึกโปรไฟล์ใหม่</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- Attachment / File Data Modal -->
  <div id="fileModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full max-h-[90vh] flex flex-col border border-slate-200 overflow-hidden">
      <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
        <div class="min-w-0">
          <h3 id="fileModalTitle" class="text-base font-bold text-slate-900 truncate">ไฟล์ข้อมูลแนบ</h3>
          <p id="fileModalSub" class="text-xs text-slate-500 mt-0.5 truncate">อัปโหลดไฟล์ (รูปภาพ, CSV, JSON, TXT, PDF) หรือเพิ่มลิงก์ Google Drive</p>
        </div>
        <button id="closeFileModalBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 transition shrink-0" aria-label="ปิดหน้าต่างไฟล์">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="p-5 overflow-y-auto space-y-4 flex-1">
        <!-- Upload file box -->
        <div class="bg-emerald-50/70 rounded-xl p-4 border border-dashed border-emerald-300 space-y-3">
          <label for="attachFileInput" class="block text-xs font-bold text-emerald-900">1. อัปโหลดไฟล์จากเครื่อง (รองรับหลายไฟล์)</label>
          <input id="attachFileInput" type="file" multiple accept="image/*,.csv,.json,.txt,.md,.pdf,.xlsx,.xls" class="w-full text-xs text-slate-700 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-emerald-600 file:text-white hover:file:bg-emerald-700 cursor-pointer" />
          <p class="text-[11px] text-emerald-800/80">หากอัปโหลดไฟล์ .CSV / .JSON / .TXT สามารถกดดูตัวอย่างหรือดึงเป็นรายการเช็คลิสต์เพิ่มได้ทันที</p>
        </div>

        <!-- Add link form -->
        <form id="addLinkFileForm" class="bg-slate-50 rounded-xl p-3.5 border border-slate-200 space-y-2.5">
          <div class="text-xs font-bold text-slate-800">2. หรือเพิ่มลิงก์ไฟล์ข้อมูล (Google Drive / เว็บไซต์)</div>
          <input id="linkFileName" type="text" required placeholder="ชื่อไฟล์ เช่น บิลเงินสด 5 ธ.ค. 69" class="w-full px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          <div class="flex gap-2">
            <input id="linkFileUrl" type="url" required placeholder="https://drive.google.com/..." class="flex-1 px-3 py-2 text-xs rounded-lg border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            <button type="submit" class="px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-semibold shrink-0 transition">เพิ่มลิงก์</button>
          </div>
        </form>

        <!-- Attached files list -->
        <div>
          <div class="text-xs font-semibold text-slate-700 mb-2">ไฟล์ที่แนบไว้ในหัวข้อนี้</div>
          <div id="attachedFilesList" class="space-y-2"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Add Custom Column Modal -->
  <div id="columnModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-5 border border-slate-200">
      <div class="flex items-center justify-between mb-3">
        <h3 class="text-base font-bold text-slate-900">จัดการคอลัมน์ข้อมูล</h3>
        <button id="closeColumnModalBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 transition" aria-label="ปิดหน้าต่างคอลัมน์">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="columnListContainer" class="space-y-2 mb-4 max-h-56 overflow-y-auto"></div>
      <form id="addColumnForm" class="flex gap-2 pt-2 border-t border-slate-100">
        <input id="newColumnName" type="text" required placeholder="ชื่อคอลัมน์ใหม่ เช่น ช่องทางโอน, เลขบิล" class="flex-1 px-3 py-2 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        <button type="submit" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition shrink-0">เพิ่มคอลัมน์</button>
      </form>
    </div>
  </div>

  <!-- File Preview Modal -->
  <div id="previewModal" class="fixed inset-0 z-[60] hidden items-center justify-center bg-slate-900/75 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-xl w-full max-h-[85vh] flex flex-col overflow-hidden">
      <div class="flex items-center justify-between px-5 py-3.5 border-b border-slate-200">
        <h3 id="previewTitle" class="text-sm font-bold text-slate-900 truncate">ตัวอย่างไฟล์</h3>
        <button id="closePreviewBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-700 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="previewBody" class="p-4 overflow-y-auto flex-1 bg-slate-50"></div>
    </div>
  </div>

  <!-- Confirm Reset Modal -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-2xl max-w-sm w-full p-5 border border-slate-200">
      <h3 id="confirmTitle" class="text-base font-bold text-slate-900 mb-2">ยืนยันการดำเนินการ</h3>
      <p id="confirmMessage" class="text-sm text-slate-600 mb-5">คุณต้องการดำเนินการนี้ใช่หรือไม่?</p>
      <div class="flex justify-end gap-2">
        <button id="confirmCancelBtn" type="button" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-100 hover:bg-slate-200 text-slate-700 transition">ยกเลิก</button>
        <button id="confirmOkBtn" type="button" class="px-4 py-2 rounded-xl text-sm font-semibold bg-rose-600 hover:bg-rose-700 text-white transition">ยืนยัน</button>
      </div>
    </div>
  </div>

  <!-- Header -->
  <header class="bg-gradient-to-r from-emerald-900 via-emerald-800 to-teal-700 text-white sticky top-0 z-30 shadow-md">
    <div class="max-w-6xl mx-auto px-4 py-3">
      <div class="flex flex-wrap items-center justify-between gap-2.5">
        <div class="flex items-center gap-3 min-w-0">
          <button id="headerTtsBtn" type="button" title="อ่านชื่อร้านและหัวข้อ" class="w-10 h-10 rounded-xl bg-white/15 hover:bg-white/25 border border-white/25 flex items-center justify-center shrink-0 transition">
            <span class="text-lg">🔊</span>
          </button>
          <div class="min-w-0">
            <div class="flex items-center gap-2 flex-wrap">
              <h1 class="text-base sm:text-lg font-bold tracking-tight truncate">เช็คลิสต์รายการขาย — ร้านวัยรุ่นสร้างตัว</h1>
              <span class="px-2 py-0.5 text-[10px] font-medium bg-emerald-500/30 border border-emerald-300/30 rounded-full">Google Drive + TTS + โปรไฟล์</span>
            </div>
            <p class="text-xs text-emerald-100/90 mt-0.5 truncate">หน้าดินทองรีสอร์ท อ.นาทวี จ.สงขลา • ผู้ดูแล: นายฮะซัล หลงสลำ (ช่างซัน)</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-1.5 no-print">
          <button id="manageProfileBtn" type="button" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs transition border border-white/20 flex items-center gap-1.5">
            <span>👤</span>
            <span id="activeProfileLabel">โปรไฟล์</span>
          </button>
          <button id="globalFilesBtn" type="button" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs transition border border-white/20 flex items-center gap-1.5">
            <span>📎</span>
            <span>ไฟล์ข้อมูล</span>
            <span id="globalFilesCount" class="px-1.5 py-0.2 rounded-full bg-emerald-500/40 text-[10px]">0</span>
          </button>
          <button id="copyLineBtn" type="button" class="px-3 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-semibold text-xs transition flex items-center gap-1 shadow-sm">
            <span>คัดลอกส่ง LINE</span>
          </button>
          <button id="printBtn" type="button" class="px-2.5 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-white font-medium text-xs transition border border-white/20">
            พิมพ์
          </button>
        </div>
      </div>

      <!-- TTS Control Strip -->
      <div class="mt-2.5 pt-2 border-t border-white/15 flex flex-wrap items-center gap-2 text-xs no-print">
        <button id="readAllTabBtn" type="button" class="px-2.5 py-1 rounded-lg bg-amber-400/95 hover:bg-amber-300 text-slate-950 font-bold transition flex items-center gap-1">
          <span>🔊</span><span>อ่านทั้งแท็บ</span>
        </button>
        <button id="stopTtsBtn" type="button" class="px-2.5 py-1 rounded-lg bg-rose-500/85 hover:bg-rose-500 text-white font-semibold transition flex items-center gap-1">
          <span>⏹</span><span>หยุดอ่าน</span>
        </button>
        <label class="flex items-center gap-1.5 text-emerald-100">
          <span>ความเร็ว</span>
          <select id="ttsRateSelect" class="px-2 py-1 rounded-lg bg-white text-slate-900 font-semibold border border-emerald-300 text-xs focus:outline-none">
            <option value="0.8">0.8x</option>
            <option value="1" selected>1.0x</option>
            <option value="1.2">1.2x</option>
            <option value="1.4">1.4x</option>
          </select>
        </label>
        <label class="flex items-center gap-1.5 text-emerald-100 max-w-[200px]">
          

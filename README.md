# sipades-transparan.
Tamper-evident village budget transparency web prototype using SHA-256 audit chain, anomaly detection, anonymous whistleblowing, and Cloud Firestore.
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SIPADES Transparan - Firestore &amp; SHA-256</title>
  <style>
    :root {
      --bg: #f4f6f8;
      --card: #ffffff;
      --ink: #17202a;
      --muted: #5d6d7e;
      --primary: #0f5132;
      --primary-light: #e8f5ee;
      --danger: #b42318;
      --danger-bg: #fef3f2;
      --warn: #b54708;
      --warn-bg: #fffaeb;
      --border: #dce3ea;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.5;
      padding-bottom: 48px;
    }
    header {
      background: var(--primary);
      color: #fff;
      padding: 16px;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    header h1 { font-size: 1.1rem; }
    header p { font-size: 0.78rem; opacity: 0.92; }
    .sync-pill {
      display: inline-block;
      margin-top: 6px;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      background: rgba(255,255,255,0.18);
    }
    nav {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      background: #fff;
      padding: 10px 16px;
      border-bottom: 1px solid var(--border);
    }
    nav button {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--ink);
      padding: 8px 12px;
      border-radius: 8px;
      font-size: 0.85rem;
      font-weight: 600;
      white-space: nowrap;
      cursor: pointer;
    }
    nav button.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    main { max-width: 720px; margin: 16px auto; padding: 0 16px; }
    .tab { display: none; }
    .tab.active { display: block; }
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 14px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 13px;
      margin-bottom: 12px;
    }
    .label { font-size: 0.76rem; color: var(--muted); }
    .val { font-size: 0.98rem; font-weight: 700; margin-top: 4px; word-break: break-word; }
    .badge {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
    }
    .ok { background: var(--primary-light); color: var(--primary); }
    .anomali { background: var(--danger-bg); color: var(--danger); }
    .proses { background: var(--warn-bg); color: var(--warn); }
    .bar-wrap {
      background: #e5e7eb;
      height: 8px;
      border-radius: 999px;
      overflow: hidden;
      margin: 6px 0 10px;
    }
    .bar-cair { background: #2563eb; height: 100%; }
    .bar-fisik { background: var(--primary); height: 100%; }
    label { display: block; font-size: 0.85rem; font-weight: 600; margin: 10px 0 4px; }
    input, select, textarea {
      width: 100%;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.9rem;
      background: #fff;
    }
    button.btn {
      margin-top: 12px;
      width: 100%;
      padding: 11px;
      border: none;
      border-radius: 8px;
      background: var(--primary);
      color: #fff;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
    }
    button.btn-sm {
      margin-top: 6px;
      width: auto;
      padding: 6px 10px;
      font-size: 0.78rem;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #f8fafc;
      color: var(--ink);
      font-weight: 600;
      cursor: pointer;
    }
    button.btn-danger { background: var(--danger); color: #fff; border: none; }
    button.btn-secondary { background: #475569; color: #fff; border: none; }
    .alert {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.84rem;
    }
    .alert-ok { background: var(--primary-light); color: var(--primary); }
    .alert-err { background: var(--danger-bg); color: var(--danger); }
    .small { font-size: 0.8rem; color: var(--muted); }
    .row-top { display: flex; justify-content: space-between; gap: 8px; align-items: center; }
    .flex-row { display: flex; gap: 8px; align-items: center; }
    .flex-row input { margin: 0; }
    .flex-row button { margin: 0; width: auto; padding: 10px 14px; }
    .hash-box {
      margin-top: 6px;
      padding: 6px 8px;
      background: #f8fafc;
      border: 1px dashed #cbd5e1;
      border-radius: 6px;
      font-family: ui-monospace, monospace;
      font-size: 0.72rem;
      word-break: break-all;
      color: #334155;
    }
  </style>
</head>
<body>
  <header>
    <h1>SIPADES Transparan</h1>
    <p>APBDes, Progres Proyek, Pelaporan &amp; Jejak SHA-256</p>
    <span class="sync-pill" id="statusKoneksi">Menghubungkan ke Firestore...</span>
  </header>

  <nav>
    <button class="active" data-tab="ringkasan">Ringkasan</button>
    <button data-tab="proyek">Proyek &amp; Anomali</button>
    <button data-tab="lapor">Lapor &amp; Tiket</button>
    <button data-tab="admin">Input Belanja</button>
    <button data-tab="audit">Jejak Hash</button>
  </nav>

  <main>
    <section id="ringkasan" class="tab active">
      <div class="grid">
        <div class="card">
          <div class="label">Total Pendapatan Desa</div>
          <div class="val" id="totPendapatan">Rp 0</div>
        </div>
        <div class="card">
          <div class="label">Total Belanja (Pagu)</div>
          <div class="val" id="totBelanja">Rp 0</div>
        </div>
        <div class="card">
          <div class="label">Dana Sudah Cair</div>
          <div class="val" id="totCair">Rp 0</div>
        </div>
        <div class="card">
          <div class="label">Sisa Kas Dianggarkan</div>
          <div class="val" id="sisaKas">Rp 0</div>
        </div>
      </div>
      <div class="card">
        <strong>Aturan Deteksi Anomali Awal</strong>
        <p class="small" style="margin-top:4px;">
          Jika selisih <b>% Dana Cair - % Progres Fisik &ge; 15%</b>, proyek ditandai <b>ANOMALI</b> agar segera dicek bersama BPD dan warga.
        </p>
      </div>
    </section>

    <section id="proyek" class="tab">
      <div id="daftarProyek"></div>
    </section>

    <section id="lapor" class="tab">
      <div class="card">
        <strong>Cek Status Tiket Laporan</strong>
        <p class="small">Masukkan kode tiket (contoh: <code>WBS-2026-1042</code>) untuk melihat status penanganan.</p>
        <div class="flex-row" style="margin-top:8px;">
          <input id="cariTiket" placeholder="Ketik kode tiket WBS-2026-..." />
          <button class="btn" id="btnCariTiket" type="button">Cek</button>
        </div>
        <div id="hasilCekTiket"></div>
      </div>

      <div class="card">
        <strong>Kirim Laporan Anonim</strong>
        <p class="small">Tidak wajib mencantumkan nama. Setiap laporan tercatat ke rantai hash SHA-256.</p>
        <form id="formLapor">
          <label for="katLapor">Jenis Temuan</label>
          <select id="katLapor">
            <option>Selisih dana cair &amp; progres fisik</option>
            <option>Harga barang/material tidak wajar</option>
            <option>Kegiatan tidak sesuai lokasi/rencana</option>
            <option>Bantuan sosial / pungutan</option>
          </select>
          <label for="isiLapor">Uraian Singkat</label>
          <textarea id="isiLapor" rows="3" required placeholder="Contoh: Paving jalan RT 02 baru dikerjakan sebagian namun pencairan sudah tinggi."></textarea>
          <button class="btn" type="submit">Kirim &amp; Kunci ke Jejak Hash</button>
        </form>
        <div id="hasilLapor"></div>
      </div>

      <div class="card">
        <strong>Daftar Tiket &amp; Simulasi Status Pengawas</strong>
        <p class="small">Klik tombol ubah status untuk menguji alur tindak lanjut BPD/Pengawas.</p>
        <div id="daftarTiket" style="margin-top:8px;"></div>
      </div>
    </section>

    <section id="admin" class="tab">
      <div class="card">
        <strong>Input Belanja &amp; Validasi Harga (+5% Acuan)</strong>
        <form id="formBelanja">
          <label for="namaItem">Nama Barang / Material</label>
          <input id="namaItem" required placeholder="Contoh: Semen Portland 50 kg" />
          <label for="hargaAcuan">Harga Acuan Standar (Rp)</label>
          <input id="hargaAcuan" type="number" min="1" required value="65000" />
          <label for="hargaUsulan">Harga Satuan Diinput (Rp)</label>
          <input id="hargaUsulan" type="number" min="1" required placeholder="Contoh: 67000" />
          <button class="btn" type="submit">Periksa &amp; Simpan ke Rantai Hash</button>
        </form>
        <div id="hasilBelanja"></div>
      </div>
    </section>

    <section id="audit" class="tab">
      <div class="card">
        <div class="row-top">
          <strong>Status Rantai Integritas (SHA-256)</strong>
          <span id="statusRantai" class="badge ok">TERVERIFIKASI</span>
        </div>
        <p class="small" style="margin-top:6px;">
          Setiap blok mengunci <b>Prev Hash</b> dan <b>Hash</b> SHA-256. Data tersinkron ke Firestore saat terhubung.
        </p>
        <button class="btn btn-danger" id="btnSimulasiUbah" type="button">Uji Coba: Ubah Diam-Diam Catatan #2 (Lokal)</button>
        <button class="btn btn-secondary" id="btnResetData" type="button">Reset Data ke Awal</button>
        <div id="pesanAudit"></div>
      </div>
      <div id="daftarAudit"></div>
    </section>
  </main>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc
    } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyC0NyDhuFWD1ES1zpFAd56-0aHAM5383V0",
      authDomain: "sipades-transparan.firebaseapp.com",
      projectId: "sipades-transparan",
      storageBucket: "sipades-transparan.firebasestorage.app",
      messagingSenderId: "485375668395",
      appId: "1:485375668395:web:ffbdcdd8a83de57ffc47ee",
      measurementId: "G-ZL4Z70N5QN"
    };

    const STORAGE_KEY = "sipades_transparan_firestore_v1";
    const STATUS_URUTAN = ["Diterima", "Dalam Verifikasi", "Tindak Lanjut", "Selesai"];

    const dataDefault = {
      pendapatan: 1450000000,
      proyek: [
        { id: 0, nama: "Pavingisasi Jalan RT 02", lokasi: "Dusun Krajan", pagu: 220000000, cair: 85, fisik: 50 },
        { id: 1, nama: "Pembangunan Drainase RT 05", lokasi: "Dusun Wetan", pagu: 160000000, cair: 60, fisik: 55 },
        { id: 2, nama: "Rehab Posyandu Melati", lokasi: "Dusun Kidul", pagu: 120000000, cair: 90, fisik: 65 }
      ],
      tiketList: [
        { kode: "WBS-2026-1042", kat: "Selisih dana cair & progres fisik", isi: "Pencairan tinggi namun pekerjaan belum merata.", status: "Dalam Verifikasi" }
      ],
      rantaiAudit: []
    };

    let db = null;
    let firestoreAktif = false;
    let state = null;

    function setStatusKoneksi(teks) {
      const el = document.getElementById("statusKoneksi");
      if (el) el.textContent = teks;
    }

    function simpanLokal() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (_) {}
    }

    function muatLokal() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.proyek) && Array.isArray(parsed.rantaiAudit)) {
            return parsed;
          }
        }
      } catch (_) {}
      return null;
    }

    async function simpanState(simpanKeCloud = true) {
      simpanLokal();
      if (simpanKeCloud && firestoreAktif && db) {
        try {
          await setDoc(doc(db, "sipades", "utama"), state);
          setStatusKoneksi("Firestore Terhubung");
        } catch (err) {
          setStatusKoneksi("Mode Lokal (Cek Firestore Rules)");
        }
      }
    }

    const rp = (n) => "Rp " + Number(n || 0).toLocaleString("id-ID");

    async function buatHashSHA256(teks) {
      if (window.crypto && window.crypto.subtle) {
        const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(teks));
        return Array.from(new Uint8Array(buf)).map((b) => b.toString(16).padStart(2, "0")).join("");
      }
      let h = 2166136261;
      for (let i = 0; i < teks.length; i++) {
        h ^= teks.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return ("00000000" + (h >>> 0).toString(16)).slice(-8).repeat(8);
    }

    async function tambahBlokAudit(aksi, detail, nilaiRp) {
      const indeks = state.rantaiAudit.length + 1;
      const waktu = new Date().toLocaleString("id-ID");
      const prevHash = state.rantaiAudit.length === 0 ? "0".repeat(64) : state.rantaiAudit[state.rantaiAudit.length - 1].hash;
      const bahan = `${indeks}|${waktu}|${aksi}|${detail}|${nilaiRp}|${prevHash}`;
      const hash = await buatHashSHA256(bahan);
      state.rantaiAudit.push({ indeks, waktu, aksi, detail, nilaiRp, prevHash, hash });
      await simpanState(true);
      await renderAudit();
    }

    async function renderAudit() {
      let semuaValid = true;
      let html = "";
      for (let i = 0; i < state.rantaiAudit.length; i++) {
        const b = state.rantaiAudit[i];
        const prevSeharusnya = i === 0 ? "0".repeat(64) : state.rantaiAudit[i - 1].hash;
        const hitungUlang = await buatHashSHA256(`${b.indeks}|${b.waktu}|${b.aksi}|${b.detail}|${b.nilaiRp}|${prevSeharusnya}`);
        const valid = b.prevHash === prevSeharusnya && b.hash === hitungUlang;
        if (!valid) semuaValid = false;

        html += `
          <div class="card">
            <div class="row-top">
              <strong>Blok #${b.indeks} &bull; ${b.aksi}</strong>
              <span class="badge ${valid ? "ok" : "anomali"}">${valid ? "VALID" : "TERMANIPULASI"}</span>
            </div>
            <div class="small">${b.waktu} &bull; Nilai: <b>${rp(b.nilaiRp)}</b></div>
            <div class="small" style="margin-top:4px;">${b.detail}</div>
            <div class="hash-box"><b>Prev:</b> ${b.prevHash.slice(0, 24)}...<br><b>Hash:</b> ${b.hash.slice(0, 24)}...</div>
          </div>
        `;
      }
      document.getElementById("daftarAudit").innerHTML = html;
      const st = document.getElementById("statusRantai");
      st.className = "badge " + (semuaValid ? "ok" : "anomali");
      st.textContent = semuaValid ? "TERVERIFIKASI" : "RANTAI RUSAK";
    }

    function renderRingkasan() {
      const paguTotal = state.proyek.reduce((a, b) => a + b.pagu, 0);
      const cairTotal = state.proyek.reduce((a, b) => a + (b.pagu * b.cair) / 100, 0);
      document.getElementById("totPendapatan").textContent = rp(state.pendapatan);
      document.getElementById("totBelanja").textContent = rp(paguTotal);
      document.getElementById("totCair").textContent = rp(cairTotal);
      document.getElementById("sisaKas").textContent = rp(state.pendapatan - paguTotal);
    }

    function renderProyek() {
      document.getElementById("daftarProyek").innerHTML = state.proyek.map((p, idx) => {
        const selisih = p.cair - p.fisik;
        const isAnomali = selisih >= 15;
        return `
          <div class="card">
            <div class="row-top">
              <strong>${p.nama}</strong>
              <span class="badge ${isAnomali ? "anomali" : "ok"}">${isAnomali ? "ANOMALI +" + selisih + "%" : "WAJAR"}</span>
            </div>
            <div class="small">${p.lokasi} &bull; Pagu ${rp(p.pagu)}</div>
            <div class="small" style="margin-top:8px;">Dana Cair: <b>${p.cair}%</b></div>
            <div class="bar-wrap"><div class="bar-cair" style="width:${p.cair}%"></div></div>
            <div class="small">Progres Fisik: <b>${p.fisik}%</b></div>
            <div class="bar-wrap"><div class="bar-fisik" style="width:${p.fisik}%"></div></div>
            <button class="btn-sm" type="button" onclick="tambahFisik(${idx})">+10% Progres Fisik</button>
          </div>
        `;
      }).join("");
    }

    window.tambahFisik = async function (idx) {
      const p = state.proyek[idx];
      if (!p) return;
      p.fisik = Math.min(100, p.fisik + 10);
      renderProyek();
      await tambahBlokAudit("UPDATE FISIK", `${p.nama} progres fisik naik menjadi ${p.fisik}% (cair ${p.cair}%)`, p.pagu);
    };

    function renderTiket() {
      document.getElementById("daftarTiket").innerHTML = state.tiketList.map((t, idx) => {
        const badgeClass = t.status === "Selesai" ? "ok" : "proses";
        return `
          <div class="card" style="margin:8px 0 0;padding:10px;">
            <div class="row-top">
              <b>${t.kode}</b>
              <span class="badge ${badgeClass}">${t.status}</span>
            </div>
            <div class="small"><b>${t.kat}</b></div>
            <div class="small" style="margin-top:2px;">${t.isi || ""}</div>
            <button class="btn-sm" type="button" onclick="majukanStatusTiket(${idx})">Ubah Status Berikutnya</button>
          </div>
        `;
      }).join("");
    }

    window.majukanStatusTiket = async function (idx) {
      const t = state.tiketList[idx];
      if (!t) return;
      const i = STATUS_URUTAN.indexOf(t.status);
      t.status = STATUS_URUTAN[(i + 1) % STATUS_URUTAN.length];
      renderTiket();
      await tambahBlokAudit("STATUS TIKET", `${t.kode} diperbarui menjadi "${t.status}"`, 0);
    };

    document.getElementById("btnCariTiket").addEventListener("click", () => {
      const kodeCari = document.getElementById("cariTiket").value.trim().toUpperCase();
      const box = document.getElementById("hasilCekTiket");
      if (!kodeCari) {
        box.innerHTML = `<div class="alert alert-err">Masukkan kode tiket terlebih dahulu.</div>`;
        return;
      }
      const temu = state.tiketList.find((x) => x.kode.toUpperCase() === kodeCari);
      if (temu) {
        box.innerHTML = `<div class="alert alert-ok">Tiket <b>${temu.kode}</b> (${temu.kat}) saat ini berstatus: <b>${temu.status}</b>.</div>`;
      } else {
        box.innerHTML = `<div class="alert alert-err">Kode tiket <b>${kodeCari}</b> tidak ditemukan.</div>`;
      }
    });

    document.querySelectorAll("nav button").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("nav button").forEach((b) => b.classList.remove("active"));
        document.querySelectorAll(".tab").forEach((t) => t.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      });
    });

    document.getElementById("formLapor").addEventListener("submit", async (e) => {
      e.preventDefault();
      const kode = "WBS-2026-" + Math.floor(1000 + Math.random() * 9000);
      const kat = document.getElementById("katLapor").value;
      const isi = document.getElementById("isiLapor").value.trim();
      state.tiketList.unshift({ kode, kat, isi, status: "Diterima" });
      await tambahBlokAudit("LAPORAN WARGA", `${kode} - ${kat}: ${isi}`, 0);
      document.getElementById("hasilLapor").innerHTML =
        `<div class="alert alert-ok">Laporan terkirim &amp; dikunci ke rantai hash. Kode tiket Anda: <b>${kode}</b></div>`;
      e.target.reset();
      renderTiket();
    });

    document.getElementById("formBelanja").addEventListener("submit", async (e) => {
      e.preventDefault();
      const nama = document.getElementById("namaItem").value.trim();
      const acuan = Number(document.getElementById("hargaAcuan").value);
      const usulan = Number(document.getElementById("hargaUsulan").value);
      const selisihPersen = ((usulan - acuan) / acuan) * 100;
      const box = document.getElementById("hasilBelanja");
      if (selisihPersen > 5) {
        await tambahBlokAudit("PERINGATAN HARGA", `${nama} (+${selisihPersen.toFixed(1)}% dari acuan)`, usulan);
        box.innerHTML = `<div class="alert alert-err"><b>Peringatan Harga:</b> "${nama}" lebih tinggi <b>${selisihPersen.toFixed(1)}%</b> dari acuan (+5%). Kejadian ini tetap dicatat ke Jejak Hash.</div>`;
      } else {
        await tambahBlokAudit("BELANJA TERCATAT", `${nama} (${selisihPersen.toFixed(1)}% dari acuan)`, usulan);
        box.innerHTML = `<div class="alert alert-ok"><b>Lolos Batas Acuan:</b> "${nama}" tersimpan dan dikunci dengan SHA-256.</div>`;
      }
      e.target.reset();
    });

    document.getElementById("btnSimulasiUbah").addEventListener("click", async () => {
      if (state.rantaiAudit.length < 2) return;
      state.rantaiAudit[1].nilaiRp = 999000000;
      await renderAudit();
      document.getElementById("pesanAudit").innerHTML =
        `<div class="alert alert-err"><b>Terdeteksi!</b> Nominal Blok #2 diubah lokal menjadi Rp 999.000.000. Sidik jari SHA-256 langsung tidak cocok (tidak disimpan ke cloud agar data asli aman).</div>`;
    });

    document.getElementById("btnResetData").addEventListener("click", async () => {
      localStorage.removeItem(STORAGE_KEY);
      state = JSON.parse(JSON.stringify(dataDefault));
      await tambahBlokAudit("PENETAPAN APBDES", "Pagu awal APBDes Tahun Anggaran 2026 disahkan", state.pendapatan);
      await tambahBlokAudit("PENCAIRAN TAHAP I", "Pencairan Pavingisasi Jalan RT 02 Dusun Krajan", 187000000);
      renderRingkasan();
      renderProyek();
      renderTiket();
      document.getElementById("pesanAudit").innerHTML =
        `<div class="alert alert-ok">Data direset ke awal dan disinkronkan ulang.</div>`;
    });

    (async function init() {
      try {
        const app = initializeApp(firebaseConfig);
        db = getFirestore(app);
        const snap = await getDoc(doc(db, "sipades", "utama"));
        if (snap.exists()) {
          state = snap.data();
          firestoreAktif = true;
          setStatusKoneksi("Firestore Terhubung");
        } else {
          state = muatLokal() || JSON.parse(JSON.stringify(dataDefault));
          firestoreAktif = true;
          if (state.rantaiAudit.length === 0) {
            await tambahBlokAudit("PENETAPAN APBDES", "Pagu awal APBDes Tahun Anggaran 2026 disahkan", state.pendapatan);
            await tambahBlokAudit("PENCAIRAN TAHAP I", "Pencairan Pavingisasi Jalan RT 02 Dusun Krajan", 187000000);
          } else {
            await simpanState(true);
          }
          setStatusKoneksi("Firestore Terhubung");
        }
      } catch (err) {
        state = muatLokal() || JSON.parse(JSON.stringify(dataDefault));
        setStatusKoneksi("Mode Lokal (Aktifkan Firestore di Console)");
      }

      renderRingkasan();
      renderProyek();
      renderTiket();
      if (state.rantaiAudit.length === 0) {
        await tambahBlokAudit("PENETAPAN APBDES", "Pagu awal APBDes Tahun Anggaran 2026 disahkan", state.pendapatan);
        await tambahBlokAudit("PENCAIRAN TAHAP I", "Pencairan Pavingisasi Jalan RT 02 Dusun Krajan", 187000000);
      } else {
        await renderAudit();
      }
    })();
  </script>
</body>
</html>

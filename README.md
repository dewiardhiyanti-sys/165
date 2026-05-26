import streamlit as st
import pandas as pd
import datetime
import sqlite3
import io

# --- 1. INISIALISASI DATABASE LOKAL (SQLITE) ---
def init_db():
    conn = sqlite3.connect('database_ikhbb.db')
    cursor = conn.cursor()
    # Membuat tabel utama jika belum ada
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS responden (
            no_responden TEXT PRIMARY KEY,
            nama_kk TEXT,
            nik TEXT,
            alamat TEXT,
            desa TEXT,
            kecamatan TEXT,
            kabupaten TEXT,
            jml_anggota INTEGER,
            enumerator TEXT,
            tgl_survei TEXT,
            skor_ekonomi REAL,
            skor_sosial REAL,
            skor_budaya REAL,
            skor_ikhbb REAL,
            kategori TEXT,
            raw_data_ekonomi TEXT,
            raw_data_sosial TEXT,
            raw_data_budaya TEXT
        )
    ''')
    conn.commit()
    conn.close()

init_db()

# --- KONFIGURASI HALAMAN STREAMLIT ---
st.set_page_config(page_title="Sistem Survey IKHBB", layout="wide", page_icon="🏛️")

st.title("🏛️ Sistem Pendataan Lapangan IKHBB")
st.markdown("### *Indeks Kemiskinan Holistik Berbasis Budaya (Model Integrasi VS Studio)*")
st.write("Aplikasi ini menyimpan data secara lokal ke dalam database SQLite. Sangat aman untuk kondisi *offline* di lapangan.")
st.markdown("---")

# --- 2. DATA INDIKATOR (165 LENGKAP) ---
ekonomi_indicators = [
    ("E1", "Pendapatan per kapita di bawah garis kemiskinan", "Pendapatan rumah tangga di bawah GKN"),
    ("E2", "Pendapatan tidak tetap", "Penghasilan berubah drastis tiap bulan"),
    ("E3", "Tidak memiliki pekerjaan tetap", "Tidak memiliki pekerjaan utama permanen"),
    ("E4", "Penghasilan musiman", "Bergantung pada musim tertentu"),
    ("E5", "Ketergantungan bantuan sosial", "Pendapatan utama berasal dari bansos"),
    ("E6", "Tidak memiliki usaha sampingan", "Tidak memiliki sumber pendapatan tambahan"),
    ("E7", "Tidak memiliki tabungan", "Tidak memiliki simpanan tunai/non tunai"),
    ("E8", "Tidak memiliki dana darurat", "Tidak memiliki cadangan biaya krisis"),
    ("E9", "Hutang konsumtif tinggi", "Beban hutang melebihi kapasitas pendapatan"),
    ("E10", "Tidak memiliki akses kredit formal", "Tidak terhubung lembaga keuangan resmi"),
    ("E11", "Tidak memiliki rekening bank", "Tidak memiliki rekening aktif"),
    ("E12", "Tidak memiliki dompet digital", "Tidak menggunakan sistem pembayaran digital"),
    ("E13", "Tidak memiliki aset produktif", "Tidak memiliki alat produksi"),
    ("E14", "Tidak memiliki lahan produktif", "Tidak memiliki lahan usaha"),
    ("E15", "Tidak memiliki alat kerja", "Tidak memiliki alat kerja dasar"),
    ("E16", "Anak gizi buruk", "Balita dengan IMT < -3 SD"),
    ("E17", "Anak stunting", "Balita dengan tinggi badan < -2 SD"),
    ("E18", "Konsumsi protein rendah", "Protein hewani <3 kali/minggu"),
    ("E19", "Konsumsi buah dan sayur rendah", "Asupan gizi tidak seimbang"),
    ("E20", "Konsumsi kalori rendah", "Konsumsi <2100 kkal/hari"),
    ("E21", "Tidak memiliki BPJS", "Tidak memiliki jaminan kesehatan"),
    ("E22", "Tidak pernah periksa kesehatan", "Tidak akses layanan kesehatan 12 bulan"),
    ("E23", "Tidak memiliki akses puskesmas", "Tidak ada fasilitas kesehatan terjangkau"),
    ("E24", "Jarak kesehatan >5 km", "Akses kesehatan terlalu jauh"),
    ("E25", "Tidak memiliki akses obat dasar", "Kesulitan memperoleh obat umum"),
    ("E26", "Tidak memiliki sanitasi layak", "Tidak memiliki jamban sehat"),
    ("E27", "Tidak memiliki air minum layak", "Air dari sumber tidak terlindungi"),
    ("E28", "Terpapar asap dapur", "Ventilasi dapur buruk"),
    ("E29", "Tidak memiliki ventilasi rumah", "Sirkulasi udara buruk"),
    ("E30", "Tidak memiliki tempat sampah rumah tangga", "Tidak ada pengelolaan sampah dasar"),
    ("E31", "Kepala keluarga tidak tamat SD", "Pendidikan kepala keluarga rendah"),
    ("E32", "Anak tidak sekolah", "Anak usia sekolah tidak belajar"),
    ("E33", "Putus sekolah dini", "Berhenti sekolah sebelum tamat"),
    ("E34", "Anggota dewasa buta huruf", "Tidak mampu membaca/menulis"),
    ("E35", "Tidak memiliki bahan bacaan", "Tidak tersedia media literasi"),
    ("E36", "Tidak memiliki akses perpustakaan", "Tidak ada fasilitas literasi publik"),
    ("E37", "Tidak bisa isi formulir", "Tidak mampu administrasi dasar"),
    ("E38", "Tidak bisa membuat CV", "Tidak memiliki keterampilan kerja formal"),
    ("E39", "Tidak memahami literasi keuangan", "Tidak memahami pengelolaan keuangan"),
    ("E40", "Tidak memahami literasi digital", "Tidak memahami penggunaan teknologi"),
    ("E41", "Tidak memahami penggunaan ATM", "Tidak mampu akses sistem perbankan"),
    ("E42", "Tidak memahami aplikasi digital", "Tidak mampu gunakan aplikasi transaksi"),
    ("E43", "Tidak memiliki akses internet", "Tidak tersedia koneksi internet"),
    ("E44", "Tidak memiliki perangkat digital", "Tidak punya HP/laptop"),
    ("E45", "Tidak memiliki email aktif", "Tidak memiliki identitas digital"),
    ("E46", "Rumah tidak layak huni", "Kondisi rumah rusak berat"),
    ("E47", "Atap bocor", "Atap tidak melindungi rumah"),
    ("E48", "Dinding rapuh", "Dinding membahayakan penghuni"),
    ("E49", "Lantai tanah", "Rumah belum berlantai permanen"),
    ("E50", "Hunian sempit", "Luas rumah <8m² per kapita"),
    ("E51", "Tidak memiliki listrik", "Tidak terhubung energi listrik"),
    ("E52", "Tidak memiliki dapur layak", "Fasilitas memasak tidak sehat"),
    ("E53", "Tidak memiliki saluran limbah", "Limbah dibuang terbuka"),
    ("E54", "Tidak memiliki drainase", "Tidak ada saluran air lingkungan"),
    ("E55", "Tidak memiliki kendaraan dasar", "Tidak memiliki sarana mobilitas minimum")
]

sosial_indicators = [
    ("S56", "Tidak aktif organisasi sosial", "Tidak tergabung organisasi warga"),
    ("S57", "Tidak ikut gotong royong", "Tidak ikut kerja sosial komunitas"),
    ("S58", "Tidak ikut musyawarah desa", "Tidak hadir forum warga"),
    ("S59", "Tidak hadir kegiatan banjar", "Tidak aktif dalam komunitas adat"),
    ("S60", "Tidak ikut kegiatan pemuda", "Tidak terlibat karang taruna"),
    ("S61", "Tidak ikut kelompok perempuan", "Tidak aktif PKK/forum perempuan"),
    ("S62", "Tidak ikut kelompok tani", "Tidak tergabung kelompok produktif"),
    ("S63", "Tidak ikut koperasi", "Tidak terlibat ekonomi kolektif"),
    ("S64", "Tidak ikut forum warga", "Tidak memiliki ruang partisipasi"),
    ("S65", "Tidak pernah jadi panitia", "Tidak memiliki peran sosial aktif"),
    ("S66", "Tidak pernah menyampaikan aspirasi", "Pasif dalam ruang publik"),
    ("S67", "Tidak ikut pemilu", "Tidak menggunakan hak politik"),
    ("S68", "Tidak terdaftar pemilih", "Eksklusi administrasi politik"),
    ("S69", "Tidak ikut kegiatan lingkungan", "Tidak aktif menjaga lingkungan"),
    ("S70", "Tidak ikut kegiatan kesehatan", "Tidak aktif posyandu/kegiatan kesehatan"),
    ("S71", "Tidak memiliki teman dekat", "Relasi sosial sangat rendah"),
    ("S72", "Tidak memiliki bantuan darurat", "Tidak ada jaringan pertolongan"),
    ("S73", "Tidak memiliki kontak darurat", "Tidak punya kontak krisis"),
    ("S74", "Tidak memiliki jaringan kerja", "Tidak punya relasi pekerjaan"),
    ("S75", "Tidak dipercaya komunitas", "Rendahnya kepercayaan sosial"),
    ("S76", "Mengalami diskriminasi sosial", "Mengalami perlakuan tidak adil"),
    ("S77", "Mengalami konflik keluarga", "Relasi keluarga tidak harmonis"),
    ("S78", "Mengalami konflik lingkungan", "Konflik sosial dengan warga"),
    ("S79", "Mengalami keterasingan sosial", "Terisolasi dari masyarakat"),
    ("S80", "Tidak pernah dikunjungi tetangga", "Hubungan sosial lemah"),
    ("S81", "Tidak pernah diundang kegiatan", "Tidak dilibatkan komunitas"),
    ("S82", "Tidak punya relasi lintas komunitas", "Jaringan sosial sempit"),
    ("S83", "Tidak memiliki solidaritas sosial", "Tidak ada saling bantu"),
    ("S84", "Individualisme tinggi", "Tidak peduli kehidupan sosial"),
    ("S85", "Tidak memiliki rasa aman sosial", "Merasa tidak aman bermasyarakat"),
    ("S86", "Tidak memiliki KTP", "Tidak memiliki identitas hukum"),
    ("S87", "Tidak memiliki KK", "Tidak tercatat administrasi keluarga"),
    ("S88", "Tidak memiliki akta lahir", "Anak tidak tercatat negara"),
    ("S89", "Tidak memiliki sertifikat tanah", "Aset tidak legal"),
    ("S90", "Tidak memiliki dokumen usaha", "Usaha informal tanpa izin"),
    ("S91", "Tidak memahami administrasi", "Tidak mampu urus dokumen"),
    ("S92", "Tidak mengetahui layanan hukum", "Tidak mengenal akses bantuan hukum"),
    ("S93", "Tidak mengetahui layanan pengaduan", "Tidak tahu mekanisme pengaduan"),
    ("S94", "Tidak memiliki akses bantuan hukum", "Tidak dapat menjangkau LBH"),
    ("S95", "Tidak terdaftar bansos", "Tidak masuk program bantuan"),
    ("S96", "Tidak masuk DTKS", "Tidak tercatat sistem sosial"),
    ("S97", "Tidak mengetahui hak sosial", "Tidak memahami hak warga"),
    ("S98", "Tidak memiliki alamat jelas", "Administrasi tempat tinggal lemah"),
    ("S99", "Tidak ada layanan disabilitas", "Fasilitas disabilitas tidak tersedia"),
    ("S100", "Tidak ada layanan lansia", "Lansia tidak memperoleh dukungan"),
    ("S101", "Tidak memiliki kepemimpinan", "Tidak punya kemampuan memimpin"),
    ("S102", "Tidak pernah ikut pelatihan", "Tidak meningkatkan kapasitas diri"),
    ("S103", "Tidak memiliki keterampilan kerja", "Tidak punya skill produktif"),
    ("S104", "Tidak memiliki kemampuan negosiasi", "Lemah dalam interaksi ekonomi"),
    ("S105", "Tidak percaya diri ruang publik", "Tidak berani berpartisipasi"),
    ("S106", "Tidak punya komunikasi sosial", "Sulit berinteraksi sosial"),
    ("S107", "Tidak akses pendidikan nonformal", "Tidak ikut pelatihan warga"),
    ("S108", "Tidak akses forum perempuan", "Perempuan tidak berdaya"),
    ("S109", "Tidak akses kegiatan remaja", "Pemuda tidak berkembang"),
    ("S110", "Tidak akses konseling psikologis", "Tidak ada layanan kesehatan mental")
]

budaya_indicators = [
    ("B111", "Tidak memiliki perlindungan sosial komunitas", "Tidak ada mekanisme adat membantu warga"),
    ("B112", "Tidak ada dukungan komunitas saat krisis", "Komunitas tidak responsif krisis"),
    ("B113", "Rentan kekerasan domestik", "Terdapat kekerasan rumah tangga"),
    ("B114", "Rentan eksploitasi kerja", "Pekerja tidak terlindungi"),
    ("B115", "Anak rentan putus sekolah", "Risiko pendidikan antargenerasi"),
    ("B116", "Lansia hidup sendiri", "Tidak mendapat dukungan keluarga"),
    ("B117", "Disabilitas tidak terlayani", "Akses sosial disabilitas buruk"),
    ("B118", "Tidak ada evakuasi bencana", "Lingkungan tidak siap bencana"),
    ("B119", "Tidak ada informasi darurat", "Tidak ada sistem informasi krisis"),
    ("B120", "Tidak ada solidaritas pangan", "Tidak ada bantuan pangan komunitas"),
    ("B121", "Tidak memiliki tempat ibadah layak", "Fasilitas spiritual tidak tersedia"),
    ("B122", "Tidak pernah sembahyang bersama", "Minim praktik spiritual kolektif"),
    ("B123", "Tidak ikut kegiatan keagamaan", "Pasif dalam kehidupan religius"),
    ("B124", "Tidak memiliki ruang meditasi", "Tidak ada ruang refleksi spiritual"),
    ("B125", "Tidak memahami nilai spiritual lokal", "Tidak mengenal nilai religius budaya"),
    ("B126", "Tidak mengetahui hari raya adat", "Tidak memahami kalender budaya"),
    ("B127", "Tidak memiliki akses ruang spiritual", "Tidak ada ruang ibadah bersama"),
    ("B128", "Tidak punya waktu refleksi spiritual", "Tidak melakukan kontemplasi"),
    ("B129", "Tidak ikut dharma wacana", "Tidak ikut pendidikan spiritual"),
    ("B130", "Tidak memahami Tri Hita Karana", "Tidak memahami filosofi harmoni"),
    ("B131", "Tidak punya perlengkapan upacara", "Tidak mampu melaksanakan ritual"),
    ("B132", "Tidak ikut ritual bersama", "Tidak terlibat upacara komunitas"),
    ("B133", "Tidak memahami makna yadnya", "Tidak memahami nilai pengorbanan suci"),
    ("B134", "Tidak mengenal simbol budaya", "Tidak mengenal simbol sakral"),
    ("B135", "Tidak punya keterhubungan spiritual", "Terasing dari kehidupan spiritual"),
    ("B136", "Tidak menggunakan bahasa daerah", "Bahasa ibu mulai hilang"),
    ("B137", "Tidak memahami bahasa ibu", "Tidak memahami bahasa lokal"),
    ("B138", "Tidak mengenal sejarah desa", "Tidak tahu sejarah komunitas"),
    ("B139", "Tidak mengenal leluhur lokal", "Tidak tahu asal-usul keluarga/desa"),
    ("B140", "Tidak mengenal cerita rakyat", "Tidak memahami folklore lokal"),
    ("B141", "Tidak mengenal seni tradisional", "Tidak memahami seni budaya"),
    ("B142", "Tidak pernah ikut sanggar seni", "Tidak aktif dalam pelestarian seni"),
    ("B143", "Tidak ikut festival budaya", "Tidak berpartisipasi budaya lokal"),
    ("B144", "Tidak memiliki pakaian adat", "Tidak punya busana budaya dasar"),
    ("B145", "Tidak akses pelatihan budaya", "Tidak ada transfer pengetahuan budaya"),
    ("B146", "Tidak akses pelatihan tari", "Tidak ada pendidikan seni tari"),
    ("B147", "Tidak akses pelatihan gamelan", "Tidak ada pendidikan musik tradisional"),
    ("B148", "Tidak akses pelatihan bahasa Bali", "Tidak ada pelestarian bahasa"),
    ("B149", "Tidak akses pelatihan upakara", "Tidak memahami ritual adat"),
    ("B150", "Tidak akses pelatihan kuliner tradisional", "Tidak memahami warisan kuliner"),
    ("B151", "Tidak memiliki ruang hijau", "Lingkungan minim vegetasi"),
    ("B152", "Air limbah dibuang ke sungai", "Pencemaran lingkungan"),
    ("B153", "Tidak memiliki drainase lingkungan", "Lingkungan rawan genangan"),
    ("B154", "Tidak memahami sampah adat", "Tidak memahami pengelolaan berbasis adat"),
    ("B155", "Tidak memahami awig-awig lingkungan", "Tidak mengenal aturan ekologis adat"),
    ("B156", "Tidak mengenal sistem subak", "Tidak memahami budaya irigasi Bali"),
    ("B157", "Tidak ikut penghijauan", "Tidak berpartisipasi pelestarian alam"),
    ("B158", "Tidak ikut kebersihan adat", "Tidak menjaga kesucian lingkungan"),
    ("B159", "Tidak memiliki akses udara bersih", "Lingkungan tercemar polusi"),
    ("B160", "Tinggal di kawasan rawan bencana", "Kerentanan ekologis tinggi"),
    ("B161", "Tidak ada pengelolaan sampah rumah tangga", "Sampah tidak terkelola"),
    ("B162", "Tidak ada sistem daur ulang", "Tidak ada ekonomi sirkular"),
    ("B163", "Tidak ada akses air berkelanjutan", "Krisis sumber air bersih"),
    ("B164", "Tidak ada ruang publik budaya hijau", "Tidak tersedia taman budaya"),
    ("B165", "Tidak ada keterhubungan ekologis", "Terputus dari harmoni alam")
]

# --- 3. INPUT FORM IDENTITAS ---
st.header("👤 Identitas Responden")
col1, col2 = st.columns(2)

with col1:
    no_resp = st.text_input("Nomor Responden*", placeholder="Misal: RESP-001")
    nama_kk = st.text_input("Nama Kepala Keluarga*")
    nik = st.text_input("NIK*", max_chars=16)
    alamat = st.text_area("Alamat Lengkap")

with col2:
    desa = st.text_input("Desa Adat / Kelurahan*")
    kecamatan = st.text_input("Kecamatan*")
    kabupaten = st.text_input("Kabupaten*")
    jml_anggota = st.number_input("Jumlah Anggota Keluarga", min_value=1, step=1, value=1)
    enumerator = st.text_input("Nama Petugas / Enumerator")
    tgl_survei = st.date_input("Tanggal Survey", datetime.date.today())

st.markdown("---")

# --- 4. FORM DEPRIVASI (165 INDIKATOR) ---
st.header("📝 Pengisian 165 Indikator")
st.info("Centang kotak jika responden MENGALAMI DEPRIVASI/KEMISKINAN (Skor 1). Kosongkan jika TIDAK (Skor 0).")

tab_e, tab_s, tab_b = st.tabs(["💰 Ekonomi (1-55)", "🤝 Sosial (56-110)", "🕉️ Budaya (111-165)"])

skor_ekonomi = []
with tab_e:
    st.subheader("Dimensi Ekonomi (Bobot 35%)")
    for code, ind, def_op in ekonomi_indicators:
        val = st.checkbox(f"**{code}** - {ind} *({def_op})*", key=f"chk_{code}")
        skor_ekonomi.append(1 if val else 0)

skor_sosial = []
with tab_s:
    st.subheader("Dimensi Sosial (Bobot 30%)")
    for code, ind, def_op in sosial_indicators:
        val = st.checkbox(f"**{code}** - {ind} *({def_op})*", key=f"chk_{code}")
        skor_sosial.append(1 if val else 0)

skor_budaya = []
with tab_b:
    st.subheader("Dimensi Budaya (Bobot 35%)")
    for code, ind, def_op in budaya_indicators:
        val = st.checkbox(f"**{code}** - {ind} *({def_op})*", key=f"chk_{code}")
        skor_budaya.append(1 if val else 0)

# --- 5. LOGIKA SAVE DAN KALKULASI ---
st.markdown("---")
if st.button("💾 Simpan Data ke Database & Hitung IKHBB", type="primary"):
    if not no_resp or not nama_kk or not nik or not desa:
        st.warning("⚠️ Mohon lengkapi kolom bertanda bintang (*) sebelum menyimpan.")
    else:
        # Hitung skor indeks
        se = sum(skor_ekonomi) / 55
        ss = sum(skor_sosial) / 55
        sb = sum(skor_budaya) / 55
        
        # Formula Alkire-Foster tertimbang
        score_ikhbb = (0.35 * se) + (0.30 * ss) + (0.35 * sb)
        
        # Klasifikasi status berdasarkan threshold
        if score_ikhbb >= 0.33:
            kategori = "Miskin Multidimensi"
        elif 0.20 <= score_ikhbb <= 0.32:
            kategori = "Rentan"
        else:
            kategori = "Sejahtera"
            
        # Ubah list list biner menjadi string agar mudah disimpan ke database sederhana
        str_e = ",".join(map(str, skor_ekonomi))
        str_s = ",".join(map(str, skor_sosial))
        str_b = ",".join(map(str, skor_budaya))
        
        # Simpan ke SQLite
        try:
            conn = sqlite3.connect('database_ikhbb.db')
            cursor = conn.cursor()
            cursor.execute('''
                INSERT OR REPLACE INTO responden 
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            ''', (no_resp, nama_kk, nik, alamat, desa, kecamatan, kabupaten, int(jml_anggota), 
                  enumerator, str(tgl_survei), se, ss, sb, score_ikhbb, kategori, str_e, str_s, str_b))
            conn.commit()
            conn.close()
            
            st.success(f"🎉 Data untuk {nama_kk} berhasil disimpan ke database!")
            
            # Tampilkan Ringkasan Instan
            c1, c2, c3, c4 = st.columns(4)
            c1.metric("Skor Ekonomi", f"{se:.3f}")
            c2.metric("Skor Sosial", f"{ss:.3f}")
            c3.metric("Skor Budaya", f"{sb:.3f}")
            c4.metric("Indeks IKHBB Final", f"{score_ikhbb:.3f}", delta=kategori, delta_color="inverse" if score_ikhbb >= 0.33 else "normal")
            
        except Exception as e:
            st.error(f"Gagal menyimpan data: {e}")

# --- 6. VIEW & EXPORT DATA ---
st.markdown("---")
st.header("📊 Database Responden Terdata (Real-time)")

conn = sqlite3.connect('database_ikhbb.db')
df_view = pd.read_sql_query("SELECT no_responden, nama_kk, nik, desa, skor_ekonomi, skor_sosial, skor_budaya, skor_ikhbb, kategori FROM responden", conn)
conn.close()

if not df_view.empty:
    st.dataframe(df_view, use_container_width=True)
    
    # Tombol Ekspor Seluruh Database ke Excel sesuai petunjuk format kolom dokumen
    conn = sqlite3.connect('database_ikhbb.db')
    df_full = pd.read_sql_query("SELECT * FROM responden", conn)
    conn.close()
    
    # Rekonstruksi struktur kolom sesuai petunjuk dokumen (A sampai HE)
    reconstructed_rows = []
    for _, row in df_full.iterrows():
        base_info = {
            "Nomor Responden (A)": row['no_responden'],
            "Nama Kepala Keluarga (B)": row['nama_kk'],
            "NIK (C)": row['nik'],
            "Alamat (D)": row['alamat'],
            "Desa (E)": row['desa'],
            "Kecamatan (F)": row['kecamatan'],
            "Kabupaten (G)": row['kabupaten'],
        }
        
        # Ekstrak data biner 165 indikator
        list_e = row['raw_data_ekonomi'].split(',')
        list_s = row['raw_data_sosial'].split(',')
        list_b = row['raw_data_budaya'].split(',')
        
        for idx, val in enumerate(list_e, start=1):
            base_info[f"E{idx}"] = int(val)
        for idx, val in enumerate(list_s, start=56):
            base_info[f"S{idx}"] = int(val)
        for idx, val in enumerate(list_b, start=111):
            base_info[f"B{idx}"] = int(val)
            
        base_info["Skor Ekonomi (HA)"] = row['skor_ekonomi']
        base_info["Skor Sosial (HB)"] = row['skor_sosial']
        base_info["Skor Budaya (HC)"] = row['skor_budaya']
        base_info["Skor IKHBB (HD)"] = row['skor_ikhbb']
        base_info["Kategori (HE)"] = row['kategori']
        
        reconstructed_rows.append(base_info)
        
    df_excel_final = pd.DataFrame(reconstructed_rows)
    
    # Proses download excel buffer
    buffer = io.BytesIO()
    with pd.ExcelWriter(buffer, engine='xlsxwriter') as writer:
        df_excel_final.to_excel(writer, index=False, sheet_name='MASTER_IKHBB')
    buffer.seek(0)
    
    st.download_button(
        label="📥 Download Seluruh Database (Format Excel Standar Nasional)",
        data=buffer,
        file_name="Master_Database_IKHBB.xlsx",
        mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
    )
else:
    st.info("Belum ada data responden yang dimasukkan ke database lokal.")

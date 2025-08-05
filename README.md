# ARENKA-WEBSITE
ORGANISASI PEMUDA BERSAMA KITA MAJU
      {/* Open Donasi */}
      <section className="bg-red-50 p-6 rounded-xl shadow">
        <h2 className="text-2xl font-bold mb-4">Buka Donasi</h2>
        <form className="grid md:grid-cols-2 gap-4">
          <input placeholder="Nama Donatur" className="p-2 border rounded" />
          <input placeholder="Nominal Donasi (Rp)" className="p-2 border rounded" />
          <textarea placeholder="Pesan" className="col-span-2 p-2 border rounded"></textarea>
          <button className="col-span-2 bg-red-600 text-white p-2 rounded">Kirim Donasi</button>
        </form>
      </section>

      {/* Hasil Program */}
      <section>
        <h2 className="text-2xl font-bold mb-4">Hasil Program</h2>
        <ul className="list-disc list-inside ml-4">
          <li>Pemanfaatan dana donasi untuk pelatihan 50 warga</li>
          <li>Pengadaan alat daur ulang sampah</li>
          <li>Pemberian modal usaha kecil</li>
        </ul>
      </section>

      {/* Proyek Kedepan */}
      <section>
        <h2 className="text-2xl font-bold mb-4">Proyek Mendatang</h2>
        <ul className="list-disc list-inside ml-4">
          <li>Pembangunan rumah kreatif pemuda</li>
          <li>Program pelatihan digital marketing untuk UMKM</li>
          <li>Pembuatan perpustakaan mini desa</li>
        </ul>
      </section>

      {/* Kritik dan Saran */}
      <section className="bg-gray-100 p-6 rounded-xl">
        <h2 className="text-2xl font-bold mb-4">Kritik & Saran</h2>
        <form className="grid md:grid-cols-2 gap-4">
          <input placeholder="Nama (opsional)" className="p-2 border rounded" />
          <input placeholder="Email (opsional)" className="p-2 border rounded" />
          <textarea placeholder="Tulis pesan Anda..." className="col-span-2 p-2 border rounded"></textarea>
          <button className="col-span-2 bg-blue-600 text-white p-2 rounded">Kirim</button>
        </form>
      </section>

      <footer className="text-center text-sm text-gray-500 mt-10">
        &copy; 2025 Arenka. Bersama Kita Maju.
      </footer>
    </div>
  );
}

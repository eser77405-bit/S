export default function DonationPlatform() { const donations = [ { month: 'Ocak', amount: '₺45.000' }, { month: 'Şubat', amount: '₺62.000' }, { month: 'Mart', amount: '₺88.000' }, { month: 'Nisan', amount: '₺110.000' }, ]

const students = [ { id: 1, name: 'Ayşe Yılmaz', age: 21, city: 'İstanbul', school: 'İstanbul Üniversitesi', department: 'Bilgisayar Mühendisliği', need: 'Laptop ve eğitim desteği', amount: '₺18.000', progress: 75, image: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=400' }, { id: 2, name: 'Mehmet Kaya', age: 22, city: 'Ankara', school: 'Boğaziçi Üniversitesi', department: 'Makine Mühendisliği', need: 'Yurt ve yemek desteği', amount: '₺12.000', progress: 48, image: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?q=80&w=400' }, { id: 3, name: 'Zeynep Demir', age: 20, city: 'İzmir', school: 'ODTÜ', department: 'Tıp Fakültesi', need: 'Kitap ve laboratuvar giderleri', amount: '₺25.000', progress: 90, image: 'https://images.unsplash.com/photo-1438761681033-6461ffad8d80?q=80&w=400' } ]

return ( <div className="min-h-screen bg-gray-50 text-gray-800"> {/* NAVBAR */} <header className="sticky top-0 z-50 bg-white/90 backdrop-blur border-b border-gray-200"> <div className="max-w-7xl mx-auto flex justify-between items-center px-6 py-4"> <div> <h1 className="text-2xl font-bold text-blue-700">EduDonate</h1> </div>

<nav className="hidden md:flex gap-8 font-medium text-gray-700">
        <a href="#">Anasayfa</a>
        <a href="#students">Öğrenciler</a>
        <a href="#about">Hakkımızda</a>
        <a href="#donate">Bağış Yap</a>
        <a href="#contact">İletişim</a>
      </nav>

      <button className="bg-blue-700 text-white px-5 py-2 rounded-2xl shadow-lg hover:bg-blue-800 transition">
        Giriş Yap
      </button>
    </div>
  </header>

  {/* HERO */}
  <section className="bg-gradient-to-r from-blue-700 to-indigo-800 text-white py-24 px-6">
    <div className="max-w-7xl mx-auto grid lg:grid-cols-2 gap-14 items-center">
      <div>
        <span className="bg-white/20 px-4 py-2 rounded-full text-sm">
          Eğitim İçin Dayanışma Platformu
        </span>

        <h1 className="text-6xl font-extrabold leading-tight mt-6 mb-6">
          Bir Öğrencinin
          <span className="block text-yellow-300">Hayatını Değiştir</span>
        </h1>

        <p className="text-lg text-blue-100 leading-relaxed mb-8">
          Yardımsever bağışçılar ile eğitim desteğine ihtiyaç duyan öğrencileri güvenli,
          şeffaf ve hızlı şekilde buluşturuyoruz.
        </p>

        <div className="flex flex-wrap gap-4">
          <button className="bg-white text-blue-700 px-8 py-4 rounded-2xl font-bold shadow-lg hover:scale-105 transition">
            Hemen Bağış Yap
          </button>

          <button className="border border-white px-8 py-4 rounded-2xl font-semibold hover:bg-white hover:text-blue-700 transition">
            Öğrencileri Gör
          </button>
        </div>
      </div>

      <div className="bg-white/10 backdrop-blur-lg rounded-3xl p-10 shadow-2xl border border-white/20">
        <h2 className="text-3xl font-bold mb-8">Canlı Bağış İstatistikleri</h2>

        <div className="grid grid-cols-2 gap-6 mb-8">
          <div className="bg-white/10 rounded-2xl p-6 text-center">
            <h3 className="text-4xl font-bold">₺360K</h3>
            <p className="text-blue-100 mt-2">Toplanan Bağış</p>
          </div>

          <div className="bg-white/10 rounded-2xl p-6 text-center">
            <h3 className="text-4xl font-bold">1.245</h3>
            <p className="text-blue-100 mt-2">Aktif Destekçi</p>
          </div>
        </div>

        <div className="space-y-5">
          {donations.map((item, index) => (
            <div key={index} className="bg-white/10 rounded-2xl p-4 flex justify-between items-center">
              <span>{item.month}</span>
              <span className="font-bold">{item.amount}</span>
            </div>
          ))}
        </div>
      </div>
    </div>
  </section>

  {/* ABOUT */}
  <section id="about" className="py-24 px-6 bg-white">
    <div className="max-w-7xl mx-auto grid lg:grid-cols-2 gap-16 items-center">
      <div>
        <img
          src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?q=80&w=1200"
          alt="Students"
          className="rounded-3xl shadow-2xl"
        />
      </div>

      <div>
        <h2 className="text-5xl font-bold mb-8">Hakkımızda</h2>

        <p className="text-lg text-gray-600 leading-relaxed mb-6">
          EduDonate; maddi desteğe ihtiyaç duyan üniversite öğrencileri ile yardımseverleri bir araya getiren sosyal sorumluluk platformudur.
        </p>

        <p className="text-lg text-gray-600 leading-relaxed mb-10">
          Tüm bağış süreçleri şeffaf şekilde takip edilir. Öğrencilerin ihtiyaçları doğrulanır ve bağışlar güvenli ödeme altyapısı ile iletilir.
        </p>

        <div className="grid grid-cols-2 gap-6">
          <div className="bg-gray-100 p-6 rounded-3xl">
            <h3 className="text-3xl font-bold text-blue-700">500+</h3>
            <p className="text-gray-600 mt-2">Destek Alan Öğrenci</p>
          </div>

          <div className="bg-gray-100 p-6 rounded-3xl">
            <h3 className="text-3xl font-bold text-blue-700">100%</h3>
            <p className="text-gray-600 mt-2">Şeffaf Bağış Sistemi</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* STUDENTS */}
  <section id="students" className="py-24 px-6 bg-gray-100">
    <div className="max-w-7xl mx-auto">
      <div className="text-center mb-16">
        <h2 className="text-5xl font-bold mb-4">Destek Bekleyen Öğrenciler</h2>
        <p className="text-gray-600 text-lg">
          Gerçek öğrenciler, doğrulanmış ihtiyaçlar ve şeffaf bağış sistemi.
        </p>
      </div>

      <div className="grid lg:grid-cols-3 gap-10">
        {students.map((student) => (
          <div
            key={student.id}
            className="bg-white rounded-3xl overflow-hidden shadow-xl hover:-translate-y-2 transition duration-300"
          >
            <img
              src={student.image}
              alt={student.name}
              className="w-full h-72 object-cover"
            />

            <div className="p-7">
              <div className="flex justify-between items-center mb-4">
                <h3 className="text-2xl font-bold">{student.name}</h3>
                <span className="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-sm">
                  {student.age} Yaş
                </span>
              </div>

              <div className="space-y-2 text-gray-600 mb-6">
                <p><strong>Şehir:</strong> {student.city}</p>
                <p><strong>Üniversite:</strong> {student.school}</p>
                <p><strong>Bölüm:</strong> {student.department}</p>
                <p><strong>İhtiyaç:</strong> {student.need}</p>
              </div>

              <div className="mb-6">
                <div className="flex justify-between text-sm mb-2">
                  <span>Toplanan Destek</span>
                  <span>%{student.progress}</span>
                </div>

                <div className="w-full bg-gray-200 rounded-full h-3">
                  <div
                    className="bg-green-500 h-3 rounded-full"
                    style={{ width: `${student.progress}%` }}
                  ></div>
                </div>

                <p className="mt-2 text-sm text-gray-500">
                  Hedef: {student.amount}
                </p>
              </div>

              <button className="w-full bg-indigo-700 text-white py-4 rounded-2xl font-bold hover:bg-indigo-800 transition">
                Öğrenciye Destek Ol
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* DONATION FORM */}
  <section id="donate" className="py-24 px-6 bg-white">
    <div className="max-w-5xl mx-auto bg-gradient-to-r from-indigo-700 to-blue-700 rounded-[40px] p-12 shadow-2xl text-white">
      <div className="text-center mb-12">
        <h2 className="text-5xl font-bold mb-4">Online Bağış Sistemi</h2>
        <p className="text-blue-100 text-lg">
          Güvenli ödeme altyapısı ile hızlı bağış yapabilirsiniz.
        </p>
      </div>

      <div className="grid md:grid-cols-2 gap-6">
        <input
          type="text"
          placeholder="Ad Soyad"
          className="bg-white/10 border border-white/20 px-5 py-4 rounded-2xl outline-none placeholder:text-blue-100"
        />

        <input
          type="email"
          placeholder="E-posta"
          className="bg-white/10 border border-white/20 px-5 py-4 rounded-2xl outline-none placeholder:text-blue-100"
        />

        <input
          type="number"
          placeholder="Bağış Miktarı"
          className="bg-white/10 border border-white/20 px-5 py-4 rounded-2xl outline-none placeholder:text-blue-100 md:col-span-2"
        />

        <select className="bg-white/10 border border-white/20 px-5 py-4 rounded-2xl outline-none md:col-span-2">
          <option className="text-black">Desteklenecek Öğrenci Seçin</option>
          <option className="text-black">Ayşe Yılmaz</option>
          <option className="text-black">Mehmet Kaya</option>
          <option className="text-black">Zeynep Demir</option>
        </select>
      </div>

      <button className="mt-8 w-full bg-white text-blue-700 py-5 rounded-2xl font-bold text-xl hover:scale-[1.01] transition">
        Güvenli Ödeme Yap
      </button>
    </div>
  </section>

  {/* ADMIN PANEL PREVIEW */}
  <section className="py-24 px-6 bg-gray-900 text-white">
    <div className="max-w-7xl mx-auto">
      <div className="text-center mb-14">
        <h2 className="text-5xl font-bold mb-4">Admin Paneli</h2>
        <p className="text-gray-400 text-lg">
          Öğrenci yönetimi, bağış takibi ve içerik kontrol sistemi.
        </p>
      </div>

      <div className="grid lg:grid-cols-3 gap-8">
        <div className="bg-white/5 border border-white/10 rounded-3xl p-8">
          <h3 className="text-2xl font-bold mb-4">Öğrenci Yönetimi</h3>
          <ul className="space-y-3 text-gray-300">
            <li>• Yeni öğrenci ekleme</li>
            <li>• Öğrenci onay sistemi</li>
            <li>• İhtiyaç düzenleme</li>
            <li>• Evrak doğrulama</li>
          </ul>
        </div>

        <div className="bg-white/5 border border-white/10 rounded-3xl p-8">
          <h3 className="text-2xl font-bold mb-4">Bağış Yönetimi</h3>
          <ul className="space-y-3 text-gray-300">
            <li>• Canlı bağış takibi</li>
            <li>• Ödeme geçmişi</li>
            <li>• Destekçi raporları</li>
            <li>• Finansal analiz</li>
          </ul>
        </div>

        <div className="bg-white/5 border border-white/10 rounded-3xl p-8">
          <h3 className="text-2xl font-bold mb-4">Sistem Özellikleri</h3>
          <ul className="space-y-3 text-gray-300">
            <li>• Firebase entegrasyonu</li>
            <li>• Mobil uyumlu tasarım</li>
            <li>• Güvenli ödeme sistemi</li>
            <li>• SEO optimizasyonu</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  {/* FOOTER */}
  <footer id="contact" className="bg-black text-gray-400 py-16 px-6">
    <div className="max-w-7xl mx-auto grid lg:grid-cols-4 gap-10">
      <div>
        <h3 className="text-3xl font-bold text-white mb-4">EduDonate</h3>
        <p className="leading-relaxed">
          Öğrencilere umut olan dijital bağış platformu.
        </p>
      </div>

      <div>
        <h4 className="text-white font-semibold text-lg mb-4">Menü</h4>
        <ul className="space-y-2">
          <li>Anasayfa</li>
          <li>Öğrenciler</li>
          <li>Bağış Yap</li>
          <li>Hakkımızda</li>
        </ul>
      </div>

      <div>
        <h4 className="text-white font-semibold text-lg mb-4">İletişim</h4>
        <ul className="space-y-2">
          <li>info@edudonate.org</li>
          <li>+90 555 555 55 55</li>
          <li>İstanbul / Türkiye</li>
        </ul>
      </div>

      <div>
        <h4 className="text-white font-semibold text-lg mb-4">Sosyal Medya</h4>
        <div className="flex gap-4 text-2xl">
          <span>📘</span>
          <span>📸</span>
          <span>🐦</span>
          <span>▶️</span>
        </div>
      </div>
    </div>

    <div className="border-t border-white/10 mt-12 pt-6 text-center text-sm text-gray-500">
      © 2026 EduDonate - Tüm hakları saklıdır.
    </div>
  </footer>
</div>

) }

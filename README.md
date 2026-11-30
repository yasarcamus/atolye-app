# Distil — Parfüm Atölyesi

Küçük ölçekli parfüm üreticileri için üretim takip uygulaması. Esans, alkol ve diğer hammaddelerin stoğunu,
reçeteleri ve her üretim partisinin maserasyon (olgunlaşma) sürecini tek yerden yönetmeyi sağlar.

## Özellikler

- **Atölye:** üretim partileri, maserasyon takibi, parti detay sayfası
- **Hammadde yönetimi:** esans, alkol ve diğer malzemelerin stok takibi
- **Reçete bankası:** tekrar kullanılabilir formüller
- **Raporlar ve analiz:** üretim ve hammadde kullanım özetleri
- Karanlık / aydınlık tema, Google ile giriş (Firebase), çevrimdışı yerel veritabanı (IndexedDB)

## Teknoloji

React 18 + TypeScript, Vite, Tailwind CSS, Radix UI, Zustand, Dexie (IndexedDB), Firebase Authentication.
Netlify'a `npm run build` → `dist/` olarak dağıtılır.

## Çalıştırma

```bash
npm install
npm run dev
```

Firebase kurulumu için [FIREBASE_SETUP.md](FIREBASE_SETUP.md), mobil kurulum (PWA) için [PWA_SETUP.md](PWA_SETUP.md).

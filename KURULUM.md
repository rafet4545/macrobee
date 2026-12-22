# Macrobee kurulumu

## 1. Firebase projesi (tarayıcıdan, bir kez)
1. https://console.firebase.google.com adresine git, **Proje ekle** de, adını `macrobee` koy. Analytics gerekmiyor.
2. **Build → Authentication → Başlayın**. Sağlayıcılardan **Google**'ı aç ve destek e-postanı seç, sonra kaydet.
3. **Build → Firestore Database → Veritabanı oluştur**. Konum olarak `eur3 (Europe)` seç, **üretim modu** ile başlat.
4. **Proje ayarları (⚙) → Uygulamalarınız → Web (</>)**. Takma ad olarak `Macrobee` yaz, **Firebase Hosting** kutusunu işaretle, kaydet.
5. Ekranda çıkan `firebaseConfig` değerlerini `public/firebase-config.js` dosyasına yapıştır. İstersen değerleri Claude'a gönder, dosyayı o doldursun.

## 2. Yayınlama (bilgisayarda, PowerShell)
1. Node.js LTS kur: https://nodejs.org
2. PowerShell'i aç ve şunları sırayla çalıştır:
```
npm install -g firebase-tools
firebase login
cd <bu klasörün yolu>
firebase deploy
```
Proje ayarı hazır, ayrıca proje seçmen gerekmiyor.

Windows `firebase` komutunu engellerse, aynı komutu şu şekilde çalıştır:
```
node "$env:APPDATA\npm\node_modules\firebase-tools\lib\bin\firebase.js" deploy
```

Deploy bitince ekranda `https://macrobee-xxxx.web.app` gibi bir adres çıkar.

## 3. Telefona yükleme
1. Adresi telefonda Chrome ile aç.
2. **Yükle** butonuna bas. Buton yoksa Chrome menüsünden (⋮) **Uygulamayı yükle**'yi seç.
3. Ana ekrandaki Macrobee ikonundan aç ve **Google ile giriş yap**.

Uygulama tarayıcıda yüklenmeden açılmaz. Test için adresin sonuna `?dev` eklersen tarayıcıda da açılır.

## 4. Eski verileri taşıma
1. Eski uygulamada **Ben → Yedek → Yedeği Kopyala**'ya bas.
2. Macrobee'de **Ben → Ayarlar ve Yedek**'e git, kopyaladığını yapıştır ve **İçe Aktar**'a bas.

## Güncelleme
Dosyalar değişince `firebase deploy` komutunu tekrar çalıştırman yeterli.

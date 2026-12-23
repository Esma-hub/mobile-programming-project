# StudyFlow

**StudyFlow**, öğrencilerin derslerini, görevlerini ve çalışma sürelerini planlamalarına yardımcı olmak amacıyla **Flutter ve Dart** kullanılarak geliştirilmiş bir mobil uygulamadır.

Uygulama, ortak bir kod tabanı üzerinden **iOS ve Android** platformlarını destekleyecek şekilde tasarlanmıştır. Proje iki kişilik bir geliştirme ekibi tarafından yürütülmüştür.

## Özellikler

- **Çoklu dil desteği:** Türkçe ve İngilizce arayüz. Dil tercihi uygulama içerisinden değiştirilebilir ve cihazda saklanır.
- **Ders yönetimi:** Ders oluşturma, derslere renk atama ve dersleri ilişkili görevleriyle birlikte silme.
- **Görev yönetimi:** Son tarih ve öncelik belirleyerek görev oluşturma; görevleri arama, filtreleme, tamamlama ve silme.
- **Odak sayacı:** 15, 25 ve 45 dakikalık çalışma oturumları; duraklatma, sıfırlama ve tamamlanan oturumları kaydetme.
- **İlerleme takibi:** Son 7 güne ait çalışma sürelerini gösteren animasyonlu grafikler ve ders bazlı tamamlanma göstergeleri.
- **Yerel veri saklama:** Hive kullanılarak ders, görev ve çalışma verilerinin cihazda saklanması. Temel özellikler çevrimdışı kullanılabilir.
- **Resmî tatil takvimi:** HTTP ve JSON aracılığıyla Türkiye resmî tatillerini görüntüleme.
- **Bulut yedekleme:** Firebase yapılandırıldığında e-posta/parola ile hesap oluşturma, giriş yapma, planı buluta yedekleme ve geri yükleme.
- **Canlı yedekleme durumu:** Firestore StreamBuilder aracılığıyla bulut yedeğinin varlığını takip etme.

## Kullanılan Teknolojiler

- Flutter
- Dart
- Provider
- MVVM Architecture
- Hive
- Firebase Authentication
- Cloud Firestore
- HTTP / JSON

## Mimari

Uygulama, **MVVM (Model-View-ViewModel)** mimarisi ve Provider durum yönetimi yaklaşımıyla geliştirilmiştir.

- `models`: Veri modelleri.
- `data`: Hive, Firebase ve veri erişim işlemleri.
- `viewmodels`: Uygulama durumu ve iş mantığı.
- `views`: Kullanıcı arayüzü ve ekranlar.

```mermaid
flowchart LR
  V[Flutter Screens] --> VM[StudyViewModel / Provider]
  VM --> R[StudyRepository]
  R --> H[(Hive)]
  C[Account Screen] --> F[CloudService]
  F --> A[Firebase Auth]
  F --> D[(Cloud Firestore)]
```

Yerel plan verileri JSON formatında Hive içerisinde saklanır. Bulut işlemleri kullanıcı tarafından başlatılan tam plan yedekleme ve geri yükleme işlemleridir; otomatik iki yönlü senkronizasyon bu sürümde bulunmamaktadır.

Odak sayacı, uygulama arka plana alındığında geçen gerçek zamanı hesaba katar. Ancak uygulama tamamen sonlandırıldığında aktif sayaç oturumu korunmaz.

## Kurulum ve Çalıştırma

### Gereksinimler

- Flutter SDK
- Dart SDK
- Android için Android Studio ve Android SDK
- iOS için macOS, Xcode ve CocoaPods
- VS Code (önerilir)

### Projeyi Çalıştırma

Depoyu bilgisayarınıza klonladıktan sonra proje klasöründe terminal açın:

```bash
flutter pub get
flutter devices
flutter run
```

`flutter devices` komutuyla bağlı cihazları ve kullanılabilir simülatörleri görüntüleyebilirsiniz.

Uygulamayı Android emülatöründe, Android cihazda, iOS simülatöründe veya USB ile bağlı bir iPhone üzerinde çalıştırabilirsiniz.

### Test ve Kod Kontrolü

```bash
flutter test
flutter analyze
```

### Android APK Oluşturma

```bash
flutter build apk --debug
```

Oluşturulan test APK dosyasının konumu:

`build/app/outputs/flutter-apk/app-debug.apk`

Bu APK test amaçlıdır. Google Play Store dağıtımı için release imzalama ve yayınlama ayarları ayrıca yapılmalıdır.

### iOS Üzerinde Çalıştırma

iOS geliştirmesi için macOS ve Xcode gereklidir. Xcode kurulumu ve iOS imzalama ayarları tamamlandıktan sonra:

```bash
flutter run
```

Komutuyla bağlı iOS cihazında veya simülatörde uygulama çalıştırılabilir. App Store dağıtımı için ayrıca Apple Developer ve yayınlama ayarları gerekir.

## Firebase Yapılandırması

Firebase özelliklerini kullanmak için kendi Firebase projenizin yapılandırılması gerekir.

1. Firebase Console üzerinden bir proje oluşturun.
2. Authentication bölümünde Email/Password giriş yöntemini etkinleştirin.
3. Cloud Firestore veritabanını oluşturun.
4. `firestore.rules` dosyasındaki güvenlik kurallarını Firebase projenize uygulayın.
5. `firebase.example.json` dosyasını `firebase.local.json` adıyla kopyalayın.
6. Firebase proje bilgilerinizi ilgili yapılandırma dosyasına girin.

Uygulamayı Firebase ayarlarıyla çalıştırmak için:

```bash
flutter run --dart-define-from-file=firebase.local.json
```

Firebase yapılandırması yapılmadığında uygulamanın yerel özellikleri kullanılabilir; bulut özellikleri için geçerli Firebase ayarları gereklidir.

**Güvenlik notu:** Gerçek API yapılandırma dosyalarını, servis hesabı dosyalarını veya özel anahtarları GitHub deposuna yüklemeyin. `firebase.local.json` gibi yerel yapılandırma dosyaları sürüm kontrolünün dışında tutulmalıdır.

Resmî Firebase Flutter rehberi:  
https://firebase.google.com/docs/flutter/setup

## Veri Modelleri

| Model | Alanlar |
|---|---|
| `Course` | id, name, color |
| `StudyTask` | id, title, courseId, due, done, priority |
| `FocusSession` | date, minutes |

Görevler, `courseId` alanı aracılığıyla ilgili dersle ilişkilendirilir. Çalışma oturumları ise derslerden bağımsız olarak kaydedilir.

Firebase bulut yedekleme yolu:

`users/{uid}/backups/planner`

Kullanıcılar yalnızca kendi hesaplarına ait yedeklere erişebilecek şekilde güvenlik kuralları tanımlanmıştır.

## Kullanılan Harici API

Türkiye resmî tatil bilgileri Nager.Date API üzerinden alınır.

https://date.nager.at/api/v3/PublicHolidays/{year}/TR

Tatil takviminin görüntülenmesi internet bağlantısı gerektirir. API isteğinin başarısız olması yerel ders ve görev verilerini etkilemez.

## Demo Akışı

StudyFlow'un temel kullanım senaryosu:

1. Yeni bir ders oluşturma.
2. Derse bağlı bir görev ekleme.
3. Görevi tamamlama.
4. İlerleme ekranından çalışma istatistiklerini görüntüleme.
5. Odak sayacını kullanarak çalışma oturumu tamamlama.
6. Çalışma oturumunu kaydetme.
7. Uygulamayı yeniden açarak yerel verilerin korunduğunu gösterme.
8. Resmî tatil takvimini görüntüleme.
9. Firebase yapılandırması tamamlandığında hesap ve bulut yedekleme özelliklerini gösterme.

## Geliştirme Ekibi

StudyFlow, iki kişilik bir ekip tarafından geliştirilmiştir.
Ayşe Nur Arslanoğlu
Esma Çılgınoğlu 

**Platformlar:** iOS & Android  
**Proje:** Mobile Programming

## Contributors

- **Esma-hub** – Team member
- **Arslanoglu14** – Team member

## AI Assistance

- **ChatGPT (OpenAI)** – Assistance with documentation, development guidance, and problem-solving.
- **Claude AI (Anthropic)** – Assistance with project development and technical support.

AI tools were used as supporting resources during the project. The team remains responsible for the project's development, decisions, and final submission.

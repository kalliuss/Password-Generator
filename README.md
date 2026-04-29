# Password Generator | Şifre Üretici

---

## 📋 Table of Contents | İçindekiler

- [English](#-english)
- [Türkçe](#-türkçe)

---

# 🇬🇧 English

## 📌 Overview

**Password Generator** is a lightweight, fast, and secure password generation tool built with vanilla JavaScript. It uses the `crypto.getRandomValues()` API for cryptographically secure random number generation and implements the **Fisher-Yates shuffle algorithm** to ensure character distribution randomness.

The application features a modern, minimalist dark-themed UI inspired by terminal aesthetics, built entirely in a single HTML file with embedded CSS and JavaScript.

## ✨ Features

✅ **Cryptographically Secure** - Uses `crypto.getRandomValues()` instead of `Math.random()`  
✅ **Multiple Character Sets** - Lowercase, Uppercase, Digits, Symbols  
✅ **Customizable Length** - Password length from 8 to 64 characters  
✅ **Strength Indicator** - Visual 4-level password strength bar  
✅ **Guaranteed Character Inclusion** - Ensures at least one character from each selected set  
✅ **One-Click Copy** - Copy-to-clipboard functionality with visual feedback  
✅ **Auto-Clear Clipboard** - Generated password clears after 15 seconds  
✅ **Fisher-Yates Shuffle** - True randomization algorithm for character distribution  
✅ **Responsive Design** - Works on desktop and mobile devices  
✅ **Dark Theme** - Modern terminal-inspired aesthetic  

## 🛠️ Technology Stack

- **HTML5** - Semantic structure
- **CSS3** - Modern styling with CSS variables and flexbox/grid
- **Vanilla JavaScript** - No frameworks or dependencies
- **Crypto API** - Browser's native cryptographic randomness
- **JetBrains Mono Font** - Beautiful monospace typography

## 📁 Project Structure

```
password-generate/
├── password-generator.html    # Main HTML file (all-in-one)
├── script.js                  # External JavaScript logic
└── README.md                  # This file
```

### File Details

#### 📄 password-generator.html
- **Size**: ~15KB
- **Language**: HTML5 + embedded CSS + external JS link
- **Contains**:
  - Complete semantic HTML structure
  - Embedded CSS styling (342 lines)
  - DOM element references for JavaScript
  - Layout: Header → Card (Options, Length, Output, Strength) → Footer
  - Font: JetBrains Mono (Google Fonts)

#### 📜 script.js
- **Size**: ~4KB
- **Language**: Vanilla JavaScript (ES6+)
- **Contains**:
  - Character set definitions (CHARSET object)
  - `randomInt()` - Cryptographically secure random number generation
  - `shuffle()` - Fisher-Yates shuffle implementation
  - `generate()` - Password generation logic with guaranteed inclusion
  - `buildPool()` - Character set pool builder
  - `getOptions()` - UI state reader
  - Event handlers for user interactions
  - Countdown timer functionality (15-second auto-clear)
  - Clipboard API integration

## 🎨 UI Components

### Header
- Branding: "~/ kallius · tools"
- Title: "# Password Generator"
- Subtitle: Security description

### Main Card
1. **Character Set Options** (2x2 grid)
   - Lowercase (a-z)
   - Uppercase (A-Z)
   - Digits (0-9)
   - Symbols (!@#$%^&*...) - unchecked by default

2. **Length Slider**
   - Range: 8-64 characters
   - Default: 16 characters
   - Real-time display

3. **Password Output**
   - Read-only input field
   - Copy button (hidden until password generated)
   - Countdown timer display

4. **Strength Indicator**
   - 4-segment bar showing password strength
   - Levels: Weak → Fair → Good → Strong
   - Based on character set diversity + length

5. **Generate Button**
   - Full-width action button
   - Hover effects with accent color

### Footer
- Technology credits
- Algorithm descriptions

## 🔐 Security Architecture

### Cryptographic Security
```javascript
// Uses OS-provided randomness
crypto.getRandomValues(arr)  // ✅ Secure
// NOT Math.random()          // ❌ Predictable
```

### Algorithm: Fisher-Yates Shuffle
- Ensures true randomization of character positions
- Time complexity: O(n)
- Space complexity: O(1)

### Guaranteed Character Inclusion
- Ensures at least ONE character from each enabled character set
- Prevents "weak" passwords missing required character types
- Example: If "Lowercase" + "Digits" are enabled, generated password will have both

### 15-Second Auto-Clear
- Password clears from output field after 15 seconds
- Copy button hides
- Security feature to prevent shoulder surfing

## 📖 How to Use

1. **Open** `password-generator.html` in a modern web browser
2. **Select Character Sets**:
   - Check boxes for character types you want
   - Default: Lowercase, Uppercase, Digits (Symbols disabled)
3. **Set Length**:
   - Use slider to select password length (8-64)
   - Default: 16 characters
4. **Generate Password**:
   - Click "→ GENERATE" button
   - Password appears in the output field
   - Strength level displays below
5. **Copy to Clipboard**:
   - Click "copy" button
   - Shows "Copied!" confirmation for 1.5 seconds
   - Password clears after 15 seconds

## 🎯 Password Strength Levels

| Level  | Condition                          | Color  |
|--------|-------------------------------------|--------|
| Weak   | 1-2 sets + any length              | Red    |
| Fair   | 2 sets + ≥10 chars OR 3 sets + any | Orange |
| Good   | 3 sets + ≥14 chars                 | Blue   |
| Strong | 4 sets + ≥20 chars                 | Green  |

## 🌐 Browser Compatibility

✅ Chrome/Chromium 37+  
✅ Firefox 57+  
✅ Safari 11+  
✅ Edge 79+  
✅ Opera 24+  

**Requirements**: `crypto.getRandomValues()` support

## 💾 Storage & Data

- **No data storage** - Everything runs client-side
- **No network requests** - Except Google Fonts
- **No cookies or local storage** - Pure client-side computation
- **No tracking** - Completely private

## 🎨 Color Scheme

| Variable       | Value      | Purpose        |
|---|---|---|
| `--bg`         | #0a0a0a    | Main background |
| `--bg-card`    | #111111    | Card background |
| `--accent`     | #00ff88    | Primary action (bright green) |
| `--text`       | #e0e0e0    | Main text |
| `--muted`      | #555555    | Secondary text |
| `--border`     | #222222    | Borders |

## 📝 Code Quality Notes

✅ **Well-commented** - Inline comments explaining logic in Turkish  
✅ **Semantic HTML** - Proper heading hierarchy and element usage  
✅ **CSS Organization** - Logical grouping by component  
✅ **No external dependencies** - Pure vanilla implementation  
✅ **Responsive design** - Mobile-friendly layout  
✅ **Accessibility** - Proper labels and semantic elements  

## 🚀 Performance

- **First Load**: <100ms
- **Password Generation**: <1ms
- **Bundle Size**: ~19KB total (HTML + JS)
- **Fonts**: Lazy-loaded from Google Fonts

## 🔄 How It Works: Step-by-Step

### 1. Character Set Selection
```
User checks: [Lowercase] [Uppercase] [Digits]
```

### 2. Pool Building
```
buildPool() concatenates all selected character sets
Pool = "abcdefgh...ABCDEFGH...0123456789"
```

### 3. Guaranteed Inclusion
```
For each enabled set, randomly pick 1 character:
required = ['a', 'Z', '5']  // One from each
```

### 4. Fill Remaining
```
Length = 16, required.length = 3
Remaining = 16 - 3 = 13 characters from full pool
```

### 5. Shuffle
```
Combine required + remaining = [a, Z, 5, k, m, 3, ...]
Fisher-Yates shuffle for true randomization
```

### 6. Output
```
Password = "m5kaZkl3k9m2j1o5"
Strength analyzed and displayed
```

---

# 🇹🇷 Türkçe

## 📌 Genel Bakış

**Şifre Üretici** (Password Generator), saf JavaScript ile yazılmış, hafif, hızlı ve güvenli bir şifre üretim aracıdır. `crypto.getRandomValues()` API'sini kullanarak kriptografik olarak güvenli rastgele sayı üretimi gerçekleştirir ve **Fisher-Yates shuffle algoritmasını** uygulayarak karakter dağılımı rastgeleliğini sağlar.

Uygulama, terminal estetiklerinden ilham alan, modern minimalist koyu tema kullanıcı arayüzüne sahip ve tamamen tek bir HTML dosyasında gömülü CSS ve JavaScript ile oluşturulmuştur.

## ✨ Özellikler

✅ **Kriptografik Güvenlik** - `Math.random()` yerine `crypto.getRandomValues()` kullanır  
✅ **Çoklu Karakter Setleri** - Küçük harf, Büyük harf, Rakamlar, Semboller  
✅ **Özelleştirilebilir Uzunluk** - 8 ile 64 karakter arasında şifre uzunluğu  
✅ **Güç Göstergesi** - Görsel 4 seviyeli şifre güç göstergesi  
✅ **Garantili Karakter Dahil Etme** - Her seçilen setten en az bir karakter sağlar  
✅ **Tek Tıkla Kopyala** - Panoya kopyalama işlevselliği görsel dönütü ile  
✅ **Otomatik Temizleme** - Oluşturulan şifre 15 saniye sonra temizlenir  
✅ **Fisher-Yates Shuffle** - Karakter dağılımı için gerçek rastgeleleştirme algoritması  
✅ **Responsive Tasarım** - Masaüstü ve mobil cihazlarda çalışır  
✅ **Koyu Tema** - Modern terminal estetiğine sahip  

## 🛠️ Teknoloji Yığını

- **HTML5** - Semantik yapı
- **CSS3** - CSS değişkenleri ve flexbox/grid ile modern stil
- **Vanilla JavaScript** - Framework veya bağımlılık yok
- **Crypto API** - Tarayıcının yerel kriptografik rastgeleliği
- **JetBrains Mono Yazı Tipi** - Güzel monospace tipografi

## 📁 Proje Yapısı

```
password-generate/
├── password-generator.html    # Ana HTML dosyası (hepsi-bir-arada)
├── script.js                  # Harici JavaScript mantığı
└── README.md                  # Bu dosya
```

### Dosya Detayları

#### 📄 password-generator.html
- **Boyut**: ~15KB
- **Dil**: HTML5 + gömülü CSS + harici JS bağlantısı
- **İçerir**:
  - Tam semantik HTML yapısı
  - Gömülü CSS stil (342 satır)
  - JavaScript için DOM öğeleri referansları
  - Düzen: Başlık → Kart (Seçenekler, Uzunluk, Çıktı, Güç) → Altbilgi
  - Yazı Tipi: JetBrains Mono (Google Fonts)

#### 📜 script.js
- **Boyut**: ~4KB
- **Dil**: Vanilla JavaScript (ES6+)
- **İçerir**:
  - Karakter seti tanımları (CHARSET nesnesi)
  - `randomInt()` - Kriptografik olarak güvenli rastgele sayı üretimi
  - `shuffle()` - Fisher-Yates shuffle uygulaması
  - `generate()` - Garantili dahil etme ile şifre üretim mantığı
  - `buildPool()` - Karakter seti havuzu oluşturucusu
  - `getOptions()` - UI durum okuyucusu
  - Kullanıcı etkileşimleri için olay işleyicileri
  - Geri sayım zamanlayıcı işlevselliği (15 saniye otomatik temizleme)
  - Clipboard API entegrasyonu

## 🎨 Kullanıcı Arayüzü Bileşenleri

### Başlık
- Marka: "~/ kallius · tools"
- Başlık: "# Password Generator"
- Alt başlık: Güvenlik açıklaması

### Ana Kart
1. **Karakter Seti Seçenekleri** (2x2 ızgara)
   - Küçük harf (a-z)
   - Büyük harf (A-Z)
   - Rakamlar (0-9)
   - Semboller (!@#$%^&*...) - varsayılan olarak işaretsiz

2. **Uzunluk Kaydırıcısı**
   - Aralık: 8-64 karakter
   - Varsayılan: 16 karakter
   - Gerçek zamanlı görüntü

3. **Şifre Çıktısı**
   - Yalnızca oku giriş alanı
   - Kopyala düğmesi (şifre oluşturulana kadar gizli)
   - Geri sayım zamanlayıcı görüntüsü

4. **Güç Göstergesi**
   - Şifre gücünü gösteren 4 segmentli bar
   - Seviyeler: Zayıf → Orta → İyi → Güçlü
   - Karakter seti çeşitliliği + uzunluğa dayanır

5. **Generate Düğmesi**
   - Tam genişlikli işlem düğmesi
   - Vurgu rengiyle hover efektleri

### Altbilgi
- Teknoloji kredileri
- Algoritma açıklamaları

## 🔐 Güvenlik Mimarisi

### Kriptografik Güvenlik
```javascript
// İşletim sistemi tarafından sağlanan rastgeleliği kullanır
crypto.getRandomValues(arr)  // ✅ Güvenli
// NOT Math.random()          // ❌ Tahmin edilebilir
```

### Algoritma: Fisher-Yates Shuffle
- Karakter konumlarının gerçek rastgeleştirilmesini sağlar
- Zaman karmaşıklığı: O(n)
- Uzay karmaşıklığı: O(1)

### Garantili Karakter Dahil Etme
- Her etkinleştirilen karakter setinden en az BİR karakter sağlar
- "Zayıf" şifrelerin gerekli karakter türlerini kaçırmasını önler
- Örnek: "Küçük harf" + "Rakamlar" etkinleştirilmişse, oluşturulan şifrenin her ikisi de vardır

### 15 Saniye Otomatik Temizleme
- Şifre 15 saniye sonra çıktı alanından temizlenir
- Kopyala düğmesi gizlenir
- Omuz sörfünü önlemek için güvenlik özelliği

## 📖 Nasıl Kullanılır

1. **Açın** `password-generator.html` dosyasını modern web tarayıcısında
2. **Karakter Setlerini Seçin**:
   - İstediğiniz karakter türleri için kutuları işaretleyin
   - Varsayılan: Küçük harf, Büyük harf, Rakamlar (Semboller devre dışı)
3. **Uzunluğu Ayarlayın**:
   - Şifre uzunluğunu seçmek için kaydırıcıyı kullanın (8-64)
   - Varsayılan: 16 karakter
4. **Şifre Oluşturun**:
   - "→ GENERATE" düğmesini tıklayın
   - Şifre çıktı alanında görünür
   - Güç seviyesi aşağıda görüntülenir
5. **Panoya Kopyalayın**:
   - "kopyala" düğmesini tıklayın
   - 1,5 saniye boyunca "Kopyalandı!" onayı gösterir
   - Şifre 15 saniye sonra temizlenir

## 🎯 Şifre Güç Seviyeleri

| Seviye   | Koşul                              | Renk   |
|----------|-----------------------------------|--------|
| Zayıf    | 1-2 set + herhangi uzunluk        | Kırmızı|
| Orta     | 2 set + ≥10 kar VEYA 3 set + any  | Turuncu|
| İyi      | 3 set + ≥14 karakter              | Mavi   |
| Güçlü    | 4 set + ≥20 karakter              | Yeşil  |

## 🌐 Tarayıcı Uyumluluğu

✅ Chrome/Chromium 37+  
✅ Firefox 57+  
✅ Safari 11+  
✅ Edge 79+  
✅ Opera 24+  

**Gereksinimler**: `crypto.getRandomValues()` desteği

## 💾 Depolama & Veriler

- **Veri depolaması yok** - Her şey istemci tarafında çalışır
- **Ağ istekleri yok** - Google Fonts hariç
- **Çerezler veya yerel depolama yok** - Saf istemci tarafı hesaplama
- **Takip yok** - Tamamen özel

## 🎨 Renk Şeması

| Değişken   | Değer      | Amaç           |
|---|---|---|
| `--bg`     | #0a0a0a    | Ana arka plan  |
| `--bg-card`| #111111    | Kart arka planı|
| `--accent` | #00ff88    | Birincil eylem |
| `--text`   | #e0e0e0    | Ana metin      |
| `--muted`  | #555555    | İkincil metin  |
| `--border` | #222222    | Sınırlar       |

## 📝 Kod Kalitesi Notları

✅ **İyi Yorumlanmış** - Türkçe inline açıklamalar  
✅ **Semantik HTML** - Uygun başlık hiyerarşisi ve öğe kullanımı  
✅ **CSS Organizasyonu** - Bileşene göre mantıksal gruplandırma  
✅ **Harici bağımlılık yok** - Saf vanilla uygulaması  
✅ **Responsive tasarım** - Mobil-dostu düzen  
✅ **Erişilebilirlik** - Uygun etiketler ve semantik öğeler  

## 🚀 Performans

- **İlk Yükleme**: <100ms
- **Şifre Oluşturma**: <1ms
- **Paket Boyutu**: ~19KB toplam (HTML + JS)
- **Yazı Tipleri**: Google Fonts'tan tembel yükleme

## 🔄 Nasıl Çalışır: Adım Adım

### 1. Karakter Seti Seçimi
```
Kullanıcı işaretler: [Küçük harf] [Büyük harf] [Rakamlar]
```

### 2. Havuz Oluşturma
```
buildPool() tüm seçili karakter setlerini birleştirir
Havuz = "abcdefgh...ABCDEFGH...0123456789"
```

### 3. Garantili Dahil Etme
```
Her etkinleştirilen set için rastgele 1 karakter seç:
gerekli = ['a', 'Z', '5']  // Her birinden bir tane
```

### 4. Kalanı Doldur
```
Uzunluk = 16, gerekli.length = 3
Kalan = 16 - 3 = 13 karakter tam havuzdan
```

### 5. Shuffle
```
Gerekli + kalan birleştir = [a, Z, 5, k, m, 3, ...]
Gerçek rastgeleleştirme için Fisher-Yates shuffle
```

### 6. Çıktı
```
Şifre = "m5kaZkl3k9m2j1o5"
Güç analiz edilir ve gösterilir
```

---

## 📊 Karşılaştırma Tablosu

| Özellik | Bilgi |
|---|---|
| **Dosya Sayısı** | 3 (HTML, JS, README) |
| **Toplam Boyut** | ~19KB |
| **Bağımlılıklar** | 0 (Harici yazı tipi hariç) |
| **Güvenlik** | crypto.getRandomValues() |
| **Algoritma** | Fisher-Yates Shuffle |
| **Tarayıcı Desteği** | Chrome 37+, Firefox 57+, Safari 11+ |
| **Dil Desteği** | İngilizce/Türkçe arayüz |

---

## 📞 Support | Destek

For issues or suggestions | Sorunlar veya öneriler için:
- Review the code documentation | Kod belgelerini inceleyin
- Check browser console for errors | Hata konsolu kontrol edin
- Ensure JavaScript is enabled | JavaScript'in etkinleştirildiğinden emin olun

---

**Created by** | **Tarafından Oluşturuldu**: Kallius  
**License** | **Lisans**: MIT  
**Version** | **Sürüm**: 1.0.0

---

*Last Updated | Son Güncelleme: April 2026*

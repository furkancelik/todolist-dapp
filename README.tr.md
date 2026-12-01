# todolist-dapp

[English](README.md) · **Türkçe**

Ethereum Sepolia'daki zincir üstü bir yapılacaklar listesinin ön yüzü — Next.js, ethers.js, MetaMask.

> **Durum:** Arşivlendi. 2024 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

Mart 2024'te yazdım. Görevler Sepolia'daki bir akıllı sözleşmede tutuluyor; sayfa MetaMask'ı bağlıyor, Sepolia'ya geçiriyor, görevleri `getTasks()` ile yüklüyor ve listeyi sayfayı yenilemeden sözleşme event'leriyle güncelliyor. Arayüz Türkçe.

**Sözleşmenin kaynak kodu bu repoda yok.** `src/utils/contractInfo.js`'te yalnız adresi ve ABI'si var. `0x1132e127eA13a1B679FDEC2E0DfF61CBBCf06CdF` adresindeki sözleşme hâlâ Sepolia'da duruyor (Aralık 2026'da kontrol edildi). Fonksiyonları `createTask`, `editContent`, `toggleCompleted`, `getTask` ve `getTasks`; event'leri `TaskCreated`, `TaskContentEdited` ve `TaskStatusToggled`.

## Özellikler

- MetaMask bağlama; Sepolia'ya geçiş ya da ağı ekleme
- Görev ekleme, metnini düzenleme, yapıldı / yapılmadı olarak işaretleme
- Filtre: yapılacaklar / tamamlananlar / tümü
- Liste, yalnız bağlı adres için gelen sözleşme event'leriyle güncelleniyor (`useContractEvent` hook'u)

## Dallar

- `main` — burada anlatılan Sepolia sürümü.
- `quai` — aynı ön yüzün Pelagus cüzdanıyla Quai Network'ün Colosseum testnet'ine uyarlanmış hâli (`quais` 0.1, işlem makbuzlarını beklemek için `quais-polling`). Netlify'daki canlı önizlemesi ve Colosseum RPC uç noktaları artık çevrimiçi değil.

## Kullanılan teknolojiler

- Next.js 14.1.3 (App Router), React 18
- ethers 6.11
- Tailwind CSS 3.3

## Proje yapısı

```text
src/app/page.js                 görev listesi, filtreler ve giriş alanı
src/context/EthereumContext.js  cüzdan bağlantısı ve ağ değiştirme
src/hooks/useContractEvent.js   sözleşme event'lerini dinler
src/components/                 Header (ağ durumu ve geçiş), Item (düzenleme), CheckBox (işaretleme), Button, Loading
src/utils/contractInfo.js       sözleşme adresi ve ABI
next.config.mjs                 ağ ayarları (Sepolia; yerel Ganache bloğu yorum satırında)
```

## Yerelde çalıştırma

```bash
npm install
npm run dev
```

MetaMask kurulu bir tarayıcıda http://localhost:3000 adresini aç; görev eklemek ya da değiştirmek için gas ödeyecek kadar Sepolia ETH'si gerekir.

> 2024'te Next.js 14 ve ethers 6 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler

- [quai-dapp-boilerplate](https://github.com/furkancelik/quai-dapp-boilerplate) — iki ay sonra hazırladığım Quai Network başlangıç şablonu
- [gmover-dapps](https://github.com/furkancelik/gmover-dapps) — aynı cüzdan context'i ve event hook'u üzerine kurulmuş, daha sonraki ve daha büyük bir dApp

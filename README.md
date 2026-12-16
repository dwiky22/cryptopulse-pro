# CryptoPulse Pro

Panel live skor kecenderungan arah BTC, ETH, dan SOL — versi publik statis, bisa diakses semua orang.

**Live:** https://dwiky22.github.io/cryptopulse-pro/

by [dwiky22](https://github.com/dwiky22)

## Fitur

- Harga live BTC/ETH/SOL (USD + IDR) dan perubahan 24 jam, grafik mini 15 menit
- Skor arah gabungan −100..+100 per horizon: 15 detik, 1/2/5/15/30 menit, 1/2/3/6/12/24 jam
- Komponen live dari API publik: momentum multi-timeframe, EMA, RSI, taker buy ratio, volume,
  order book imbalance (Binance), funding rate, open interest, long/short ratio (OKX),
  Fear & Greed (Alternative.me), dominasi BTC & harga IDR (CoinGecko),
  suplai stablecoin (DefiLlama), DVOL (Deribit, BTC/ETH)
- Panel rencana trade: area entry, stop loss (ATR + support/resistance), target 1/2,
  ukuran posisi aman dari modal dan persen risiko, vonis jangan entry bila skor lemah
- Update otomatis tiap 20 detik; sumber yang gagal tampil "tidak tersedia", tidak dikarang

## Catatan jujur

Skor adalah rangkuman **kecenderungan** data, bukan jaminan harga naik/turun.
Horizon detik sangat berisik. Ini bukan nasihat keuangan. Kelola risiko, jangan FOMO.

Versi ini adalah versi publik statis (tanpa server/database). Fitur versi penuh
(riwayat sinyal, backtest bobot, alert, heatmap likuidasi, ETF/makro, dll.)
tidak termasuk di sini karena membutuhkan backend.

## Teknologi

Satu file `index.html`, tanpa build step. Semua data diambil langsung dari browser
pengunjung ke API publik yang mendukung CORS. Di-hosting gratis di GitHub Pages.

# HASCAD

**İstinat yapıları analiz ve çizim programı** — konsol, nervürlü, taş duvar, kuyu temel, fore kazıklı perde (ankrajlı), ahşap iksa ve toprak arme. TBDY 2018 ve TS 500'e göre stabilite, donatı, toptan göçme, PDF/Word hesap raporu ve DXF pafta.

Windows ve Linux'ta çalışır. Yeni sürüm çıktığında program açılışta haber verir ve kendini günceller.

---

## 📥 İndir

| İşletim sistemi | İndirme bağlantısı |
|---|---|
| 🪟 **Windows** (10 / 11, 64 bit) | **[➡ HASCAD_Windows.zip](https://github.com/proohasann/HASCAD/releases/download/kurulum/HASCAD_Windows.zip)** (~110 MB) |
| 🐧 **Linux** (64 bit) | **[➡ HASCAD_Linux.zip](https://github.com/proohasann/HASCAD/releases/download/kurulum/HASCAD_Linux.zip)** |

> ⚠️ Releases sayfasındaki `HASCAD_app_vX.X.zip` dosyaları programın kendisi değil, otomatik güncelleme paketidir. Yeşil **Code → Download ZIP** düğmesi de programı **içermez**. Programı yukarıdaki bağlantılardan indirin.

---

## 🪟 Windows'a kurulum

1. **HASCAD_Windows.zip** dosyasını indirin.
2. ZIP'e **sağ tık → Tümünü ayıkla** ile kalıcı bir klasöre çıkarın (ör. `Belgeler\HASCAD`).
   **ZIP'in içinden doğrudan çalıştırmayın**, yoksa program açılmaz ve güncellenemez.
3. Klasördeki **HASCAD.exe** dosyasına çift tıklayın.
4. Mavi **"Windows bilgisayarınızı korudu"** uyarısı çıkarsa: **Ek bilgi** → **Yine de çalıştır**.
   *(Program ücretsiz olduğu için dijital imza sertifikası yok; bu uyarı bu yüzden çıkar.)*

**Masaüstüne simge koymak için:** HASCAD.exe'ye sağ tık → **Diğer seçenekleri göster** → **Gönder** → **Masaüstü (kısayol oluştur)**.

**Açılmazsa:** Aynı klasördeki **HASCAD_SorunGiderme.bat** dosyasını çalıştırın. Ekrandaki hata mesajını veya klasördeki `hata_kaydi.txt` dosyasını bize gönderin.

**Kaldırmak için:** HASCAD klasörünü silmeniz yeterli.

---

## 🐧 Linux'a kurulum

1. **HASCAD_Linux.zip** dosyasını indirip bir klasöre çıkarın.
2. Çıkan **HASCAD_Linux** klasöründe boş bir yere **sağ tık → Terminalde Aç** deyin ve şunu yazın:

```bash
./kur.sh
```

3. Kurulum bitince HASCAD'i **uygulama menüsünden** veya **masaüstündeki simgeden** açın.

İlk kurulumda gerekli kütüphaneler internetten indirilir (birkaç dakika sürebilir). Kurulumdan sonra indirdiğiniz klasörü silebilirsiniz.

**Gerekenler:** Python 3.10 veya daha yeni (çoğu Linux'ta hazır gelir) ve internet bağlantısı.

### Kurulum ya da açılış hata verirse

| Belirti | Ubuntu / Mint / Debian | Fedora | Arch / CachyOS / Manjaro |
|---|---|---|---|
| "venv modülü eksik" | `sudo apt install python3-venv` | `sudo dnf install python3` | `sudo pacman -S python` |
| Program açılmıyor, "xcb" hatası | `sudo apt install libxcb-cursor0` | `sudo dnf install xcb-util-cursor` | `sudo pacman -S xcb-util-cursor` |

Komutu çalıştırdıktan sonra `./kur.sh` komutunu tekrar çalıştırın.

**Kaldırmak için:** `~/.local/share/hascad/kaldir.sh` (kaydettiğiniz proje dosyalarına dokunmaz).

---

## 🔄 Güncelleme

Yeni sürüm çıktığında program açılışta **"Yeni güncelleme var"** diye sorar. **Güncelle** demeniz yeterli; program yeniden açılır ve yeni sürümde neler değiştiği gösterilir.

Windows'ta program klasörünü kurulumdan sonra başka yere taşımayın.

---

## 💬 Geri bildirim

Programdaki **Geri Bildirim** düğmesini kullanabilir ya da **[Issues](https://github.com/proohasann/HASCAD/issues)** sayfasından yazabilirsiniz.

---

Hasan Karadağ — Çukurova Üniversitesi İnşaat Mühendisliği

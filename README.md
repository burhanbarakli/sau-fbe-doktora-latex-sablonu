# SAÜ FBE Doktora Tezi LaTeX Şablonu

[![Şablonla hazırlanmış örnek tezden sayfalar: dış kapak, onay sayfası, içindekiler, bölüm başlangıcı, şekiller ve denklemler](docs/img/vitrin.png)](docs/ornek_tez.pdf)

<p align="center"><sub>Şablonla hazırlanmış örnek tez (<code>notsuz</code>). Tamamı: <a href="docs/ornek_tez.pdf">örnek PDF</a> ·
<a href="https://burhanbarakli.github.io/sau-fbe-doktora-latex-sablonu/">resimli kullanım kılavuzu</a></sub></p>

Sakarya Üniversitesi Fen Bilimleri Enstitüsü'nün (SAÜ FBE) resmi **Word doktora/yüksek lisans tez şablonunun**
ve **Lisansüstü Tez Yazım Kılavuzu**'nun (Senato 04.08.2022, 621-9) LaTeX karşılığıdır.

Şablon Word çıktısı ölçülerek hazırlanmış ve kılavuzun bütün kurallarıyla tek tek denetlenmiştir:
kenar boşlukları, başlık aralıkları, satır yükseklikleri, satır sonları, tablo/şekil başlıkları,
denklem numaraları, içindekiler ve listeler, sayfa numaraları.

**İlke: kılavuz esastır.** Kılavuzun açıkça belirlediği her konuda LaTeX kılavuza uyar; kılavuzun
belirlemediği konularda Word şablonu izlenir. Word şablonunun kılavuza aykırı olduğu yerlerde (aşağıda)
LaTeX çıktısı bilerek Word'den ayrılır.

> **Not:** Bu çalışma enstitünün resmi bir ürünü değildir. Tez tesliminden önce güncel kılavuzu ve
> enstitünün duyurularını kontrol ediniz. Word şablonu ve kılavuzun hakları SAÜ FBE'ye aittir.

**📖 Resimli kullanım kılavuzu:** <https://burhanbarakli.github.io/sau-fbe-doktora-latex-sablonu/>.
Kılavuz, neyin hangi dosyada ve hangi komutla değiştirildiğini numaralı ekran görüntüleriyle anlatır.
Kaynağı [`docs/`](docs/) klasöründedir.

**🖥️ Kendi bilgisayarınızda Overleaf benzeri editörle:** [`sau-fbe-ayakaleaf`](https://github.com/burhanbarakli/sau-fbe-ayakaleaf) deposu, bu şablon
gömülü olarak AyakaLeaf Pro'yu tek komutla kurar ([kurulum kılavuzu](https://burhanbarakli.github.io/sau-fbe-ayakaleaf/)).

## Word ve LaTeX karşılaştırması

| Dosya | İçerik |
|---|---|
| [`karsilastirma/yan_yana_word_latex.pdf`](karsilastirma/yan_yana_word_latex.pdf) | Her sayfada solda Word, sağda LaTeX çıktısı (79 sayfa) |
| [`word/SAU_FBE_Doktora_Tez_Sablonu.docx`](word/SAU_FBE_Doktora_Tez_Sablonu.docx) | Enstitünün resmi Word şablonu (karşılaştırmanın kaynağı) |
| [`word/SAU_FBE_Doktora_Tez_Sablonu_Word_ciktisi.pdf`](word/SAU_FBE_Doktora_Tez_Sablonu_Word_ciktisi.pdf) | Word şablonunun Word'den alınmış PDF'i |
| [`karsilastirma/latex_ciktisi.pdf`](karsilastirma/latex_ciktisi.pdf) | Bu şablonun LaTeX çıktısı |
| [`karsilastirma/SONUC_RAPORU.md`](karsilastirma/SONUC_RAPORU.md) | Denetim raporu: yöntem, ölçümler, Word şablonundaki hatalar, bilinçli farklar |

Özet sonuç: Kılavuza aykırı olmayan yerlerde çıktı Word ile örtüşür; farkların tamamı Word şablonunun
kılavuza aykırı noktalarından kaynaklanır (ayrıntılar raporda). Örneğin bölümler kılavuz gereği sağ (tek)
sayfadan başlar, Word şablonunda 3. bölüm çift sayfada başlar.

> **Denklem aralıkları (sonradan değişti):** Kılavuz 3.7 ve teslim kontrol formu (madde 15) denklemlerden
> önce ve sonra 6 nk ister. Word şablonu denklemleri tabloya koyduğu için çıktısında bu aralık ~12 bp daha
> geniştir (metin → denklem taban çizgisi 38,6 bp; kılavuza göre 26,7 bp). Şablon artık kılavuzu izler.
> Yukarıdaki karşılaştırma dosyaları bu değişiklikten önceki sürüme (79 sayfa) aittir; güncel çıktı 77 sayfadır.

## Gereksinimler

**Tezi derlemek için:**

| Gereksinim | Ayrıntı |
|---|---|
| TeX dağıtımı | [TeX Live](https://tug.org/texlive/) 2022 veya üstü, ya da güncel [MiKTeX](https://miktex.org/) (LaTeX çekirdeği 2021-06 veya üstü) |
| Derleyici | **LuaLaTeX** (pdfLaTeX/XeLaTeX desteklenmez; satır modeli Lua ile yazılmıştır) |
| Derleme aracı | `latexmk` (önerilir; TeX Live ve MiKTeX ile gelir) |
| LaTeX paketleri | `fontspec`, `unicode-math`, `babel` (turkish), `geometry`, `xcolor`, `graphicx`, `float`, `array`, `multirow`, `longtable`, `pdflscape`, `amsmath`, `eso-pic`, `ulem`, `etoolbox`, `titlesec`, `titletoc`, `footmisc`, `caption`, `calc`, `hyperref`, `enumitem` (hepsi standart dağıtımda var; MiKTeX eksikleri kendisi kurar) |
| Yazı tipleri | **Times New Roman** ve **Cambria Math** (Windows ve Microsoft Office ile gelir). Yoksa otomatik olarak **TeX Gyre Termes** ve **STIX Two Math** / TeX Gyre Termes Math kullanılır; bu durumda satır sonları Word'den biraz farklı olabilir. |

Linux'ta Microsoft yazı tipleri için örnek: `sudo apt install ttf-mscorefonts-installer` (Cambria Math bu pakette yoktur; STIX Two Math kullanılır).
Overleaf'te derleyici olarak **LuaLaTeX** seçilmelidir.

**Karşılaştırma araçları için (isteğe bağlı):** Python 3.9+ ve [`requirements.txt`](requirements.txt)
(`pip install -r requirements.txt`).

## Hızlı başlangıç

```bash
cd sablon
latexmk -lualatex tez.tex
```

ya da `lualatex tez.tex` komutunu üç kez çalıştırın (içindekiler ve listeler için). Çıktı: `sablon/tez.pdf`.
`sablon/latexmkrc` dosyası sayesinde yalnızca `latexmk tez.tex` yazmak da LuaLaTeX ile derler; Overleaf ve
VS Code LaTeX Workshop da bu dosyayı okur.

**Masaüstü editörle (solda kod, sağda PDF):** [TeXstudio](https://www.texstudio.org/)'da `sablon/tez.tex`'i açıp
**F5**'e basın. `tez.tex`'in ilk iki satırı (`% !TeX program = lualatex`, `% !BIB program = biber`) derleyiciyi
TeXstudio'ya söyler; ayar gerekmez. Adım adım kurulum: [sau-fbe-ayakaleaf → Kurulum 3](https://github.com/burhanbarakli/sau-fbe-ayakaleaf#kurulum-3-masaüstü-editör-en-basit).

## Kendi Overleaf sunucunuzda (AyakaLeaf Pro)

TeX dağıtımı kurmadan tarayıcıda yazmak isteyenler için ayrı depo: **[sau-fbe-ayakaleaf](https://github.com/burhanbarakli/sau-fbe-ayakaleaf)**.
Overleaf Community Edition tabanlı, ücretsiz [AyakaLeaf Pro](https://ayakaleaf-pro.ayaka.space/)'yu kurar, bu şablonu
şablon galerisine ekler ve proje listenize hazır bir kopyasını (**Tezim**) koyar. Üç yol anlatılır:
**1. Taşınabilir** (Windows/macOS, zip'i açıp çift tıklama; Docker yok), **2. Docker** (sunucu, çok kullanıcı) ve
AyakaLeaf'siz **3. Masaüstü editör** (TeXstudio + MiKTeX/MacTeX, en basit). Sunucuda derlenen PDF yerel LuaLaTeX
çıktısıyla satır satır aynıdır. Resimli kılavuz: <https://burhanbarakli.github.io/sau-fbe-ayakaleaf/>.

## Claude ile kurulum

Kurulumla uğraşmak istemiyorsanız [Claude Code](https://claude.com/claude-code)'u (Claude masaüstü
uygulamasındaki **Code** sekmesi ya da terminaldeki `claude`) açıp aşağıdaki istemi yapıştırın. Claude TeX
dağıtımını kurar (her kurulum komutundan önce onayınızı alır), depoyu indirir, ilk PDF'i derler ve tez
bilgilerinizi sorup `tez.tex`'e yazar.

```text
Bilgisayarıma SAÜ FBE LaTeX tez şablonunu kurmamı ve ilk PDF'i almamı istiyorum.
Şablon: https://github.com/burhanbarakli/sau-fbe-doktora-latex-sablonu
Kılavuz: https://burhanbarakli.github.io/sau-fbe-doktora-latex-sablonu/

1. İşletim sistemimi belirle. `lualatex --version` ve `latexmk --version` ile TeX kurulu mu bak.
2. Kurulu değilse uygun dağıtımı kur. Her kurulum komutunu çalıştırmadan önce bana göster ve onay al:
   - Windows: MiKTeX (`winget install MiKTeX.MiKTeX`) ve latexmk'nin ihtiyaç duyduğu Perl (`winget install StrawberryPerl.StrawberryPerl`). Ardından MiKTeX'in eksik paketleri sormadan kurmasını aç: `initexmf --set-config-value [MPM]AutoInstall=1`
   - macOS: MacTeX (`brew install --cask mactex-no-gui`)
   - Linux: TeX Live (`texlive-full` önerilir)
   - Kurulumdan sonra PATH bu oturumda güncellenmediyse programları tam yoluyla çalıştır.
3. Depoyu nereye kuracağımı sor (önerin: Belgeler/sau-tez) ve oraya klonla; git yoksa ZIP olarak indirip aç.
4. `sablon` klasöründe `latexmk tez.tex` ile derle (şablon yalnızca LuaLaTeX ile derlenir, `latexmkrc` bunu ayarlar). Hata çıkarsa `tez.log`'u oku, eksik paketi ya da yazı tipini kur ve `tez.pdf` oluşana kadar tekrarla. `sauthesis.cls` ve `sauwordline.lua` dosyalarını değiştirme.
5. README'yi ve kılavuzu oku. Sonra tez bilgilerimi bana tek mesajda sor ve `sablon/tez.tex`'in başındaki komutlara yaz: tez türü (doktora / yüksek lisans), tez başlığı (Türkçe ve İngilizce), adım soyadım, öğrenci numaram, anabilim dalı, bilim dalı (varsa), danışman, ortak danışman (varsa), kapak tarihi (AY YIL), savunma tarihi, jüri üyeleri ve kurumları (biliniyorsa). Bilmediğim alanları yorum satırı olarak bırak.
6. Yeniden derle, PDF'i aç ve neleri değiştirdiğini kısaca özetle. Teslimden önce `notsuz` seçeneğine geçmem gerektiğini hatırlat.
```

Word'de yazılmış bir tezi şablona aktarmak için (depo klasöründe Claude Code açıkken):

```text
Word'de yazdığım tezi (DOSYA_YOLU.docx) bu şablona aktar. Kuralları README'den ve https://burhanbarakli.github.io/sau-fbe-doktora-latex-sablonu/ kılavuzundan oku.
- Bölümleri `sablon/bolumler/` altına, özet, summary, teşekkür, kısaltmalar ve simgeleri `sablon/onkisim/` altına yaz; şekilleri `sablon/sekiller/` klasörüne çıkar. `tez.tex`'teki \input listesini kendi bölümlerime göre güncelle, şablondaki örnek bölümleri kaldır.
- Şekil, tablo, denklem, dipnot, atıf ve kaynakları kılavuzdaki örneklerle aynı biçimde yaz (\caption, \label, \ref; tablolar için L/C/R sütunları ve \Ts).
- .docx'i okumak için pandoc ya da python-docx kullanabilirsin. Her bölümden sonra derle ve hataları düzelt.
- `sauthesis.cls` ve `sauwordline.lua` dosyalarını değiştirme. Metnimin içeriğini değiştirme, yalnızca biçimini LaTeX'e çevir; emin olmadığın yerleri sonda bana listele.
```

Claude Code yerine claude.ai sohbetine yapıştırırsanız Claude komutları size verir, siz çalıştırırsınız.
Depo kökündeki [`CLAUDE.md`](CLAUDE.md), Claude Code bu klasörde açıldığında derleme kurallarını ve hangi
dosyaların değiştirilmeyeceğini kendiliğinden okur.

## Dosya yapısı

```
sablon/
  tez.tex            ana dosya: tez bilgileri ve bölümlerin sırası
  sauthesis.cls      biçim kuralları (kenar boşlukları, başlıklar, listeler, sayfa numarası...)
  sauwordline.lua    Word'ün satır kırma ve satır yüksekliği modeli
  bib-ayar.tex       isteğe bağlı: kaynakçayı Zotero/.bib dosyasından üretmek için biblatex ayarı
  onkisim/           teşekkür, kısaltmalar, simgeler, özet, summary
  bolumler/          bölümler, kaynaklar, ekler, özgeçmiş
  sekiller/          görseller
  latexmkrc          latexmk'yi LuaLaTeX'e ayarlar
CLAUDE.md            Claude Code için proje notları
docs/                kullanım kılavuzu (GitHub Pages), görseller ve görsel üretme aracı
word/                resmi Word şablonu ve PDF çıktısı
karsilastirma/       yan yana PDF, LaTeX çıktısı, denetim raporu ve araçlar
```

## Sınıf seçenekleri

```latex
\documentclass[doktora,notlar]{sauthesis}
```

| Seçenek | Anlamı |
|---|---|
| `doktora` / `yukseklisans` | Onay sayfasındaki "Doktora Tezi / Yüksek Lisans Tezi olarak kabul edilmiştir" ifadesi (kapaktaki tür `\teztipi` ile yazılır) |
| `notlar` / `notsuz` | `notlar`: şablondaki kırmızı/mavi açıklamalar, kapaktaki not kutusu ve "(Varsa)", "(Gerekliyse)", "(OCAK 2022)" gibi örnek notlar görünür. `notsuz`: bu notlar hiç basılmaz, metin içindeki renkli yazılar siyaha döner; verilmemiş "varsa" alanları (bilim dalı, ortak danışman, ikinci ve üçüncü jüri üyesi yerleri) kalkar. **Teslimden önce `notsuz` yapın ve şablon metinlerini kendi metninizle değiştirin.** |
| `wordline` (varsayılan) / `texline` | Word satır modeli (açgözlü satır kırma, Word satır yüksekliği) ya da klasik TeX dizgisi |

## Tez bilgileri

`tez.tex` başındaki komutlarla girilir: `\tezbasligi`, `\tezbasligitr`, `\tezbasligien`, `\tezbasligibeyan`,
`\teztipi` (`DOKTORA TEZİ` / `YÜKSEK LİSANS TEZİ`), `\yazar`, `\ogrencino` (iç kapakta yazar adının altına), `\yazarbeyan`, `\anabilimdali`, `\bilimdali`,
`\danisman`, `\ortakdanisman`, `\kapaktarihi`, `\savunmatarihi`, `\tesekkurimza`, `\beyantarihi`.
`\anabilimdali` ve `\bilimdali` boş bırakılırsa gri "Bir öğe seçin." yer tutucusu basılır; `notsuz` çıktıda
verilmemiş bilim dalı ve ortak danışman satırları hiç basılmaz. Etik kurul onayı gerekmiyorsa `\etikonayyok`
beyannamedeki ilgili cümleyi çıkarır.

Onay sayfasındaki metin `\yazar`, `\tezbasligibeyan`, `\savunmatarihi`, `\anabilimdali`, `\bilimdali` ve tez
türünden kendiliğinden oluşur (gerekirse `\onayyazar`, `\onaybaslik`, `\onayteztipi` ile elle verilir). Jüri:

```latex
\juribaskani{Prof. Dr. Ad SOYAD}{Sakarya Üniversitesi}        % 12 cm
\juridanisman{Prof. Dr. Ad SOYAD}{Sakarya Üniversitesi}       % 14 cm (verilmezse \danisman)
\juriortakdanisman{Doç. Dr. Ad SOYAD}{Sakarya Üniversitesi}   % 16 cm (verilmezse \ortakdanisman)
\juriuyesi{Prof. Dr. Ad SOYAD}{Ankara Üniversitesi}          % 18 cm; ikinci ve üçüncü kez: 20 ve 22 cm
```

Ortak danışman yoksa `notsuz` çıktıda 16 cm'deki yer boş kalmaz; jüri üyeleri Word şablonundaki gibi 16, 18 ve 20 cm'ye kayar.

## Yazım komutları

| Amaç | Komut |
|---|---|
| 1.–4. derece başlık | `\chapter{}`, `\section{}`, `\subsection{}`, `\subsubsection{}` |
| 5. derece (numarasız) başlık | `\baslikbes{}` |
| Numarasız 1. derece başlık (İçindekiler'e girer) | `\bolumsuz{}` |
| Şekil (başlık altta) | `\begin{figure}[H] \centering \includegraphics[width=..]{..} \caption{..} \label{..} \end{figure}` |
| Tablo (başlık üstte) | `\begin{table}[H] \caption{..} \centering \begin{tabular}..\end{tabular} \end{table}` |
| Devam eden tablo | `\begin{table}[H] \ContinuedFloat \caption[]{\devami{} Başlık.} ...` |
| Numaralı denklem → (3.1) | `\begin{denklem} ... \label{..} \end{denklem}` |
| Uzun alıntı | `\begin{alinti} ... \end{alinti}` |
| Kısaltma / simge | `\kisaltma{AIC}{Akaike ...}`, `\simge{C}{...}` |
| Kaynak girdisi (yazar-yıl, asılı girinti) | `\kaynak{Yazar, A. (2020). ...}` |
| Numaralı kaynak listesi → [1], [2] | `\begin{kaynaklistesi} \item ... \end{kaynaklistesi}` |
| Kaynakçayı Zotero `.bib` dosyasından üretmek | `\input{bib-ayar}`, `\parencite{}`, `\printbibliography` ([aşağıda](#kaynaklar-ve-atıflar)) |
| Ekler | `\ekler` sonra her ek için `\ek{Ekin adı}` → "EK A. Ekin adı", Şekil A.1, Tablo A.1 |
| Şablon notu (notsuz'da siyah) | `\notrenk{FF0000}{metin}` |
| Yatay sayfa | `\begin{landscape} ... \end{landscape}` |

## Kaynaklar ve atıflar

İki yol var. İkisi de kılavuzdaki biçimi verir: tek satır aralığı, girişler arasında 6 nk, 1,25 cm asılı
girinti, yazarlar arasında "ve", üç ve daha fazla yazarda "ve ark.".

### 1. Elle yazmak (varsayılan)

Kaynakları `bolumler/kaynaklar.tex`'e, metin içi atıfları da metne siz yazarsınız: `(Baran, 2003)`,
`Uyar ve ark. (2018)`, `[1]`, `[3-7]`. Sıralamayı da siz yaparsınız (APA'da soyada göre alfabetik, numaralı
düzende metinde geçiş sırasına göre).

```latex
\bolumsuz{KAYNAKLAR}
% yazar-yıl (APA 7): her giriş bir \kaynak
\kaynak{Tarhan, N. (2012). \textit{Mesnevi terapi}. Timaş Yayınları.}

% numaralı düzen: [1], [2] ... kendiliğinden
\begin{kaynaklistesi}
  \item Abrahart, R. J. ve See, L. (2000). Comparing neural network ... \textit{Hydrological Processes}, \textit{14}(11), 2157--2172.
\end{kaynaklistesi}
```

### 2. Zotero, Mendeley ya da JabRef'ten `.bib` ile (isteğe bağlı)

Kaynak listesi ve metin içi atıflar `.bib` dosyasından biblatex-apa ve biber ile üretilir. Alfabetik
sıralama, "ve ark.", 2008a/2008b ayrımı ve yalnızca atıf yapılan eserlerin listelenmesi kendiliğinden olur.
Ayarlar [`sablon/bib-ayar.tex`](sablon/bib-ayar.tex) dosyasındadır; `sauthesis.cls`'ye dokunmaz.

1. `.bib` dosyanızı `sablon/` klasörüne koyun (aşağıdaki örneklerde adı `zotero.bib`).
2. `tez.tex`'te `\documentclass` satırının altındaki satırların başındaki `%` işaretini silin:
   ```latex
   %\newcommand\kaynakduzeni{numarali}   % numaralı [1] düzen için bunu da açın; APA için kapalı kalsın
   \input{bib-ayar}
   \addbibresource{zotero.bib}
   ```
3. `bolumler/kaynaklar.tex`'in bütün içeriğini şu iki satırla değiştirin:
   ```latex
   \bolumsuz{KAYNAKLAR}
   \printbibliography[heading=none]
   ```
4. Metinde atıf yapın ve derleyin. `latexmk` biber'i kendisi çalıştırır; Overleaf ve AyakaLeaf'te
   **Derle** yeterlidir.

| Yazdığınız | Çıktı |
|---|---|
| `\textcite{tarhan2012}` | Tarhan (2012) |
| `\parencite{tarhan2012}` | (Tarhan, 2012) |
| `\parencite[s.~12]{tarhan2012}` | (Tarhan, 2012, s. 12) |
| `\parencite{abrahart2000,tarhan2012}` | (Abrahart ve See, 2000; Tarhan, 2012) |
| `\textcite{uyar2018}` (üç yazar) | Uyar ve ark. (2018) |
| `\cite{a,b,c}` (numaralı düzen) | [1–3] |
| `\nocite{anahtar}` | Metinde görünmez, eser kaynakçaya girer |

Kaynakçada başlıklar `.bib`'de nasıl yazılıysa öyle basılır. APA İngilizce başlıklarda yalnızca ilk harfi
(ve iki noktadan sonraki ilk harfi) büyük ister; bunu Zotero'da başlığı düzelterek sağlayın.

#### `.bib` dosyasını almak

| Araç | Nasıl |
|---|---|
| **Zotero + Better BibTeX** (önerilen) | Zotero'ya [Better BibTeX](https://retorque.re/zotero-better-bibtex/) eklentisini kurun. Koleksiyona sağ tıklayın → *Koleksiyonu Dışa Aktar…* → biçim **Better BibLaTeX**, **Keep updated** işaretli → `sablon/zotero.bib`. Zotero'daki her değişiklikte dosya kendiliğinden yenilenir ve atıf anahtarları (`tarhan2012` gibi) değişmez. |
| **Zotero** (eklentisiz) | *Dosya → Kütüphaneyi Dışa Aktar…* → **BibLaTeX**. Her değişiklikten sonra yeniden dışa aktarın. |
| **AyakaLeaf Pro** (kendi sunucunuz) | Zotero ve Mendeley bağlantısı ücretsiz: *Yeni Dosya → Zotero'dan*. Sunucu ayarı ve kullanım: [sau-fbe-ayakaleaf → Kaynaklar, Zotero ve Mendeley](https://github.com/burhanbarakli/sau-fbe-ayakaleaf#kaynaklar-zotero-ve-mendeley). |
| **Overleaf.com** | Zotero / Mendeley / Papers bağlantısı ücretli hesaplarda: *Yeni Dosya → Zotero'dan*. Ücretsiz hesapta `.bib`'i yükleyin. |
| **Mendeley, JabRef, EndNote** | BibTeX ya da BibLaTeX olarak dışa aktarın; adımlar aynıdır. |

#### `.bib` kullanmadan Zotero

Zotero'da eserleri seçin, sağ tıklayın → *Seçili Öğelerden Kaynakça Oluştur…* → stil *American
Psychological Association 7th edition*, dil *Türkçe*, çıktı *Panoya kopyala*. Her girişi bir `\kaynak{...}`
içine yapıştırın ve italik kısımları `\textit{}` ile işaretleyin. Zotero'nun APA stili yazarlar arasında "&"
kullanır; kılavuza uymak için bunları "ve" yapın.

## Uygulanan kurallar

- A4, ayna kenar boşlukları: üst 2,5 cm, alt 2,5 cm, iç (cilt) 4 cm, dış 2,5 cm (ön kısım dahil her sayfa).
- Times New Roman 12 pt; ana metin 1,5 satır, paragraf önce/sonra 6 nk, iki yana yaslı; paragraflar arasında boş satır yok.
- 1. derece başlık: büyük harf, koyu, önce 72 / sonra 18 nk, sağ (tek) sayfadan başlar.
  2. derece: önce 18 / sonra 12 nk; 3.–4. derece: önce 12 / sonra 6 nk.
- Teşekkür, içindekiler, listeler, özetler, kaynaklar, ekler, özgeçmiş, tablo/şekil başlıkları ve dipnotlar tek satır aralıklı.
- İçindekiler Teşekkür ile başlar; Tablo ve Şekil listelerinde girişler arasında önce 6 / sonra 6 nk.
- Şekil başlığı altta (önce 6 / sonra 12 nk), tablo başlığı üstte (önce 12 / sonra 6 nk);
  "Şekil 2.1." / "Tablo 2.1." koyu; tek satıra sığarsa ortalı, sığmazsa iki yana yaslı ve 2. satır
  numaradan sonraki metinle aynı hizada; devam eden tabloda "Tablo 2.3. (Devamı): …".
- Denklem 1,5 satır aralıklı, önce ve sonra 6 nk (metin paragrafları gibi; taban çizgileri arası 26,7 bp),
  metin bloğuna ortalı, numara (3.1) sağda, normal yazı, sonunda nokta yok.
- Dış kapak yazıları kapağın dış kenarına göre ortalı, tez başlığı 14 pt; iç kapakta tez başlığı 12 pt ve
  yazar adının altında öğrenci numarası; onay sayfasında jüri yuvaları 12/14/16 (ortak danışman)/18/20/22 cm;
  ortak danışman yoksa 12/14/16/18/20 cm.
- Ekler: "EK A. Ekin adı"; Şekil A.1, Tablo A.1. Özgeçmiş: "TEZDEN TÜRETİLEN YAYINLAR/SUNUMLAR".

### Sayfa numaraları

- Alt-orta, alttan 1,5 cm, Times New Roman 12 pt koyu. Yatay sayfalarda okuma yönündeki alt kenarın
  (uzun kenar) ortasında, alttan 1,5 cm, koyu.
- Dış kapak ve arkası numarasız; iç kapak (i) ve arkası (ii) sayılır ama numara basılmaz.
- Onay sayfasından itibaren aralıksız Roma rakamı (iii, iv, …), boş arka sayfalar dahil.
- Ana metinden itibaren Arap rakamı (1, 2, …). Numaralı bölümlerin (1., 2., 3., …) ilk sayfası
  numarasızdır ama sayılır; KAYNAKLAR, EKLER ve ÖZGEÇMİŞ ilk sayfaları numaralıdır.
  (Kılavuz bu konuda açık hüküm içermez; numaralı bölüm ilk sayfalarında da numara istenirse
  `sauthesis.cls` içindeki `\chapter` tanımında `\thispagestyle{sauempty}` kaldırılır.)
- `\bolumilksayfanosuz` bir sonraki `\chapter*` (ör. `\bolumsuz{...}`) sayfasını da numarasız yapar.

## Word şablonunun kılavuza aykırı noktaları

Denetimde Word şablonunun kılavuzla çelişen ya da kendi içinde tutarsız olduğu noktalar bulundu; LaTeX'te bu
noktalarda kılavuz uygulandı. Tam liste [`karsilastirma/SONUC_RAPORU.md`](karsilastirma/SONUC_RAPORU.md)
dosyasının 6. bölümünde, kılavuzun iki türlü okunabildiği yerler 7. bölümündedir. Örnekler:

- Sayfa numarası üç farklı yükseklikte (alttan ≈2,74 cm, ≈3,47 cm ve ≈1,80 cm); kılavuz 1,5 cm diyor.
- Yatay sayfalarda görünen numara elle konmuş, koyu olmayan dikey metin kutusu ve kısa kenarda.
- 3. bölüm çift sayfadan başlıyor; kılavuz bölümlerin sağ sayfadan başlamasını istiyor.
- Dış kapak yazı bloğuna göre ortalı; iç kapakta tez başlığı 14 pt ve öğrenci numarası yok.
- Onay sayfasında ortak danışman yuvası yok; etik beyanname İçindekiler'de.
- Ekler, özgeçmiş ve dipnotlar 1,5 satır aralıklı; kaynaklar ve özgeçmişte girişler arasında boş paragraflar var.
- 3.3.1.1 başlığından önce fazladan boş paragraf; İçindekiler'de "ÖZET" ve "EKLER" satırlarında noktalı sekme bozuk;
  "Table 2.4." yazım hatası.

## Karşılaştırmayı yeniden üretmek

```bash
pip install -r requirements.txt
python karsilastirma/araclar/compare_pdfs.py word/SAU_FBE_Doktora_Tez_Sablonu_Word_ciktisi.pdf sablon/tez.pdf rapor.txt
python karsilastirma/araclar/yan_yana.py word/SAU_FBE_Doktora_Tez_Sablonu_Word_ciktisi.pdf sablon/tez.pdf yan_yana.pdf
```

`compare_pdfs.py` sayfaları içerik benzerliğine göre eşler ve her sayfa için sayfa numarasını, satır sayılarını,
metin farklarını ve eşleşen satırların dikey/yatay sapmalarını yazar. `yan_yana.py` iki PDF'i tek PDF'te yan yana koyar.

## Katkı

Hata bildirimleri ve öneriler için GitHub Issues kullanabilirsiniz. Kılavuz veya Word şablonu güncellenirse
lütfen bildirin.

## Lisans

LaTeX sınıfı, Lua modülü ve araçlar [MIT lisansı](LICENSE) ile dağıtılır. `word/` klasöründeki Word şablonu ve
şablon metinleri Sakarya Üniversitesi Fen Bilimleri Enstitüsü'ne aittir; karşılaştırma amacıyla, enstitünün
sitesinde herkese açık yayımlanan haliyle konmuştur.

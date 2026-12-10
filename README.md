# 📘 9. Hafta: Fonksiyonlar (Ayrık Matematik)

Bu depo, **9. Hafta Fonksiyonlar** ders notlarını, çözümlü örnekleri, değerlendirme sorularını ve alıştırmaları içermektedir.

---

## 📂 Doküman İçeriği

* **Konu Anlatımı ve Temel Örnekler:** Fonksiyon tanımı, şema gösterimleri ve fonksiyon türleri.
* **Çözümlü Sorular (7 Soru):** Birebirlik, bileşke fonksiyon, mutlak değerli fonksiyon ve ters fonksiyon uygulamaları.
* **Değerlendirme Soruları (4 Soru):** Çoktan seçmeli test soruları ve çözümleri.
* **Alıştırmalar (4 Soru):** Birebirlik/örtenlik ispatları, rasyonel fonksiyonların tersi ve bileşke problemleri.
* **Kısa Konu Özeti ve Çözüm Mantığı:** Sınav ve ödevler için hızlı tekrar notları.

---

## 🧠 Temel Kavramlar

| Kavram | Açıklama |
| :--- | :--- |
| **Fonksiyon ($f: A \to B$)** | Tanım kümesindeki ($A$) her elemanı, değer kümesinde ($B$) **tam olarak bir** elemanla eşleyen bağıntıdır. Açıkta eleman kalmaz ve bir elemandan iki ok çıkmaz. |
| **Birebir Fonksiyon (1-1)** | Her $x, y \in A$ için $f(x) = f(y) \implies x = y$ koşulunu sağlar. Farklı elemanlar farklı görüntülere gider. |
| **Örten Fonksiyon** | Değer kümesindeki her $y \in B$ için $f(x) = y$ olacak en az bir $x \in A$ vardır ($f(A) = B$). |
| **İçine Fonksiyon** | Değer kümesinde açıkta eleman kalan, yani örten olmayan fonksiyondur ($f(A) \subset B$). |
| **Birebir Eşleme** | Hem birebir hem örten olan fonksiyondur. **Yalnızca bu durumda ters fonksiyon ($f^{-1}$) vardır.** |
| **Birim Fonksiyon** | Her elemanı kendisine eşler: $I_A(x) = x$. |
| **Sabit Fonksiyon** | Tüm elemanları tek bir sabit değere eşler: $f(x) = c$. |
| **Kısıtlama** | Bir fonksiyonun, tanım kümesinin daha küçük bir alt kümesi üzerinde tanımlanmasıdır. |

---

## 📐 Temel Formüller

### 1. Bileşke Fonksiyon
$$(f \circ g)(x) = f(g(x))$$

* Genel olarak değişme özelliği yoktur: $f \circ g \neq g \circ f$
* Birleşme özelliği vardır: $f \circ (g \circ h) = (f \circ g) \circ h$

### 2. Ters Fonksiyon
$$f^{-1}(f(x)) = x \quad \text{ve} \quad f(f^{-1}(x)) = x$$

* Ters fonksiyon bulunurken $y = f(x)$ yazılır, $x$ yalnız bırakılır ve ardından $x$ ile $y$ yer değiştirilir.
* $f: A \to B$ ise ters fonksiyonun tanım ve değer kümeleri yer değiştirir: $f^{-1}: B \to A$.

---

## 🛠️ Hızlı Çözüm Stratejileri

1. **Birebirlik İspatı:** $f(x) = f(y)$ eşitliğini kur, sadeleştir ve $x = y$ sonucuna ulaş.
2. **Örtenlik İspatı:** $y = f(x)$ denkleminden $x$'i $y$ cinsinden çek; elde edilen ifadenin tanım kümesinde olup olmadığını kontrol et.
3. **Bileşke Hesabı:** İçteki fonksiyonu dıştaki fonksiyonda $x$ yerine yaz ve sadeleştir.
4. **Bilinmeyen Fonksiyonu Bulma:**
   * $(g \circ f)(x)$ ve $f(x)$ verilmişse $f(x) = t$ dönüşümü yap veya sağdan $f^{-1}$ ile bileşke al.
   * $(f \circ g)(x)$ ve $f(x)$ verilmişse $f(g(x))$ denkleminden doğrudan $g(x)$'i çek.
5. **Yazım ve Kontrol:** Kesirli ifadelerde işlem önceliği için pay ve paydaları parantez içinde yazmayı unutma; bulduğun sonucu küçük bir sayısal değerle test et.

---

## 📄 Dosya

* `9 hafta.pdf` — Ders notları, şemalar ve tüm çözümlü soruların yer aldığı PDF belgesi.

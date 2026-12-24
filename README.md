# PYS mali referans güncellemesi

Personel Yönetimi (PYS) programının **Mali referanslar → İnternetten güncelle** düğmesiyle okuduğu dosya: `mali-referans.json`.

- Yalnız genel mali değerler bulunur (memur katsayıları, asgari ücret, damga ve SGK oranları, Bütçe Kanunu H cetveli gündelikleri, arazi tazminatı oranları). Personel bilgisi yoktur.
- Her değerin yanında resmî dayanağı (genelge, kanun, Resmî Gazete) yazılıdır.
- Program dosyayı indirir, olağan aralık ve kıdem tavanı tutarlılığını denetler, mevcut değerlerle karşılaştırır; kullanıcı onaylamadan hiçbir değer değişmez.
- Dosya her Ocak ve Temmuz'un ilk haftasında, ayrıca asgari ücret ve Bütçe Kanunu yayımlandığında güncellenir.

Biçim: `schema: "PYS-MALI-1"`, `periods["YYYY-H1|H2"][alan] = { v: sayı, src: "dayanak" }`.

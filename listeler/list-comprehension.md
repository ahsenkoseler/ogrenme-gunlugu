# Python'da List Comprehension

## Nerede karşılaştım?
Stajımda Python ile veri işleme ve raporlama otomasyonu üzerine bir proje geliştirirken, elimdeki listelerden belirli koşullara uyan değerleri ayıklayıp yeni listelere aktarmam gerekiyordu. Her seferinde boş bir liste açıp `for` döngüsü ve `append()` kullanmanın kodu gereksiz yere uzattığını fark ettim; aynı işlemi daha kısa ve okunaklı yazmanın yoluna bakarken list comprehension yapısıyla karşılaştım.

## Ne öğrendim?
List comprehension, mevcut bir liste veya yinelenebilir (iterable) bir yapı üzerinden tek satırda yeni bir liste oluşturmamızı sağlayan kısa bir Python yazım şeklidir. Temel kalıbı `[ifade for eleman in koleksiyon]` şeklindedir. İsteğe bağlı olarak sonuna `if` koşulu eklenerek yalnızca şartı sağlayan elemanlarla aynı satırda filtreleme yapılabilir. Çok karmaşık veya iç içe geçen işlemlerde okunabilirliği düşürebildiği için genellikle kısa dönüşüm ve filtreleme adımlarında kullanmak daha pratiktir.

## Örnek
Aşağıdaki örnekte 1'den 6'ya kadar olan sayılardan çift olanların karelerini alıp yeni bir liste oluşturuyoruz:

```python
sayilar = [1, 2, 3, 4, 5, 6]

# Klasik for döngüsü ile
cift_kareler_uzun = []
for x in sayilar:
    if x % 2 == 0:
        cift_kareler_uzun.append(x**2)

# List comprehension ile
cift_kareler = [x**2 for x in sayilar if x % 2 == 0]

print(cift_kareler_uzun)  # Çıktı: [4, 16, 36]
print(cift_kareler)       # Çıktı: [4, 16, 36]
```

## Kaynak
[Python 3 Resmi Dokümantasyonu - Data Structures (List Comprehensions)](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)

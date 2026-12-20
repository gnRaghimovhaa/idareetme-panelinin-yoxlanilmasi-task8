# Internship Müraciət Dashboard Analizi - Summary

## Layihənin məqsədi

Bu layihənin məqsədi internship müraciət məlumatlarını analiz etmək, əsas performans göstəricilərini (KPI) hesablamaq və nəticələri dashboard vasitəsilə vizuallaşdırmaqdır.

Layihə çərçivəsində məlumatların keyfiyyəti yoxlanılmış, təmizlənmiş dataset üzərində analiz aparılmış və istifadəçi yönümlü dashboard hazırlanmışdır.

---

## Dataset haqqında

Analiz üçün `clean_task6.csv` dataset-dən istifadə edilmişdir.

Dataset aşağıdakı məlumatları əhatə edir:

- Müraciət identifikatoru (`application_id`);
- Müraciət tarixi (`created_at`);
- Müraciət statusu (`status`);
- Namizəd balı (`score`);
- Proqram istiqaməti (`program`);
- Namizəd yaşı (`age`).

Dataset 100 internship müraciətindən ibarətdir.

---

## Əsas KPI nəticələri

| KPI | Nəticə |
|---|---|
| Ümumi müraciət sayı | 100 |
| Orta bal | 76.53 |
| Qəbul faizi | 34% |
| Rədd faizi | 36% |
| Gözləmə faizi | 30% |

---

## Analiz nəticələri

### Status analizi

Müraciətlərin status üzrə bölgüsü:

- ACCEPTED: 34 müraciət
- REJECTED: 36 müraciət
- PENDING: 30 müraciət

Nəticələr göstərir ki, müraciətlərin ən böyük hissəsi rədd edilmiş, daha sonra qəbul edilmiş və gözləmədə olan müraciətlərdən ibarətdir.

---

### Proqram analizi

Müraciətlər aşağıdakı proqram istiqamətləri üzrə paylanmışdır:

- Data Analytics
- Backend
- Frontend
- AI Automation

Proqramlar üzrə müraciət sayı və qəbul göstəriciləri müqayisə edilmişdir.

---

### Zaman analizi

Müraciətlərin aylar üzrə dəyişimini izləmək üçün zaman əsaslı analiz aparılmışdır.

Bu analiz vasitəsilə müraciət aktivliyinin dövrlər üzrə dəyişməsi müəyyən edilmişdir.

---

## Dashboard

Hazırlanan dashboard aşağıdakı komponentləri əhatə edir:

- Əsas KPI göstəriciləri;
- Status bölgüsü;
- Proqramlar üzrə müraciət sayı;
- Aylar üzrə müraciət ;
- Proqramlar üzrə qəbul faizi.

Dashboard əsas nəticələri daha rahat izləmək və müqayisə etmək üçün hazırlanmışdır.

---

## Data Keyfiyyəti Yoxlamaları

Analiz zamanı aşağıdakı yoxlamalar aparılmışdır:

- Boş dəyərlərin yoxlanılması;
- Duplicate qeydlərin yoxlanılması;
- Tarix formatlarının yoxlanılması;
- KPI hesablamalarının düzgünlüyünün təsdiqlənməsi.

---

## Nəticə

Layihə nəticəsində internship müraciət dataset-i analiz edilmiş, əsas göstəricilər hesablanmış və məlumatların təqdim edilməsi üçün dashboard hazırlanmışdır.

Aparılan audit nəticəsində dashboard KPI-larının mənbə dataset ilə uyğun olduğu təsdiqlənmişdir.

Bu layihə zamanı data təmizləmə, KPI analizi, dashboard hazırlanması və nəticələrin audit edilməsi üzrə praktiki təcrübə əldə edilmişdir.

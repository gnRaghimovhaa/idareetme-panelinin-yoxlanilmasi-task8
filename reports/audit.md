# Dashboard Audit

## Problem

Bu işdə internship müraciət dashboardunun düzgünlüyü və istifadəçi rahatlığı audit edilmişdir.

Məqsəd:
- Dashboard KPI göstəricilərinin mənbə məlumatları ilə uyğunluğunu yoxlamaq;
- Vizual elementlərin düzgün təqdim olunmasını qiymətləndirmək;
- İstifadəçilər üçün yarana biləcək yanlış interpretasiya və data keyfiyyəti problemlərini müəyyən etmək.

---

## KPI Yoxlanışı

| KPI | Formula | Mənbə | Nəticə | Status |
|---|---|---|---|---|
| Ümumi müraciət sayı | COUNT(application_id) | application.csv | 100 | OK |
| Orta bal | SUM(score) / COUNT(score) | application.csv | 76.53 | OK |
| Qəbul faizi | ACCEPTED / Ümumi müraciətlər * 100 | application.csv | 34% | OK |
| Rədd faizi | REJECTED / Ümumi müraciətlər * 100 | application.csv | 36% | OK |
| Gözləmədə olanlar | PENDING / Ümumi müraciətlər * 100 | application.csv | 30% | OK |

### Nəticə

Dashboard KPI göstəriciləri mənbə dataset ilə müqayisə edildi. Hesablanan nəticələrin dashboard göstəriciləri ilə uyğun olduğu təsdiqləndi.

---

## Vizual Audit

| Vizual | Ölçülən göstərici | Filtr təsiri | Yoxlama nəticəsi |
|---|---|---|---|
| Status bölgüsü | Statuslara görə müraciət sayı | Status seçiminə görə nəticələr dəyişir | Mənbə məlumatları ilə uyğun gəlir |
| Proqramlar üzrə müraciətlər | Proqram sayı | Proqram seçimi nəticələrə təsir edir | Düzgün göstərilir |
| Zaman üzrə müraciətlər | Aylar üzrə müraciət sayı | Tarix aralığı seçimi trendi dəyişə bilər | Mənbə ilə yoxlanıldı |
| Qəbul faizi | Acceptance Rate | Proqram filtrinə görə faiz dəyişir | Formula təsdiqləndi |

---

## Dashboard Tapıntıları

| ID | Problem | Təsir | Həll |
|---|---|---|---|
| F1 | Dashboard-da yenilənmə tarixi göstərilmirdi | Məlumatın nə vaxt yeniləndiyini müəyyən etmək çətin idi | "Son yenilənmə tarixi" məlumatı əlavə edildi |
| F2 | KPI hesablanma formulları göstərilmirdi | Nəticələrin yoxlanılması çətinləşirdi | KPI formulaları audit sənədində qeyd edildi |
| F3 | Aylar üzrə müraciət trendi göstərilmirdi | Müraciət dəyişikliklərini izləmək mümkün deyildi | "Zaman üzrə müraciətlər" qrafiki əlavə edildi |
| F4 | Proqramlar yalnız müraciət sayı ilə müqayisə edilirdi | Proqramların qəbul performansını qiymətləndirmək çətin idi | "Proqramlar üzrə qəbul faizi" vizualı əlavə edildi |
| F5 | Tarixi olmayan müraciətlər ayrıca izlənilmirdi | Data keyfiyyəti problemlərini tapmaq çətin idi | Missing Created Date bölməsi əlavə edildi |

---

## Tətbiq Edilən Təkmilləşdirmələr

### 1. Zaman üzrə müraciət analizi

**Əvvəl:**

Dashboard-da müraciətlərin aylar üzrə dəyişimini göstərən vizual yox idi.

**Sonra:**

Aylar üzrə müraciət sayını göstərən trend qrafiki əlavə edildi.

---

### 2. Proqramlar üzrə qəbul faizi

**Əvvəl:**

Proqramlar yalnız müraciət sayına görə müqayisə edilirdi.

**Sonra:**

Hər proqram üçün qəbul faizini göstərən əlavə vizual yaradıldı.

---

## Audit Yoxlamaları

### 1. Qəbul faizinin düzgün hesablanması

Qəbul faizi aşağıdakı formula ilə yoxlanıldı:
Acceptance Rate = Accepted Applications / Total Applications * 100

Səhv formula nümunəsi:
Acceptance Rate = Accepted Applications / Accepted Applications * 100


Nəticə:

Dashboard-da qəbul faizinin düzgün məxrəc istifadə edilərək hesablandığı təsdiqləndi.

---

---

## Accessibility Yoxlaması

Dashboard istifadə rahatlığı baxımından aşağıdakı kriteriyalar üzrə yoxlanılmışdır:

### 1. Rəng kontrastı

**Yoxlama:**

Dashboard-da istifadə olunan rənglərin bir-birindən fərqlənməsi və məlumatların rahat oxunması yoxlanıldı.

**Nəticə:**

Əsas vizuallarda rənglər kifayət qədər fərqləndirilir və əsas göstəricilər aydın şəkildə təqdim olunur.

---

### 2. Oxunaqlılıq və label yoxlaması

**Yoxlama:**

Qrafik başlıqları, ox adları və göstərici etiketlərinin istifadəçi tərəfindən rahat başa düşülməsi yoxlanıldı.

**Nəticə:**

Vizual elementlərin adlandırılması aydınlaşdırıldı və əsas məlumatların interpretasiyası asanlaşdırıldı.

---

### 3. Müxtəlif ekran ölçülərində görünüş

**Yoxlama:**

Dashboard-un fərqli ekran ölçülərində istifadəsi nəzərdən keçirildi.

**Nəticə:**

Əsas KPI göstəriciləri və qrafiklərin yerləşimi istifadəçi rahatlığı üçün yoxlanıldı. Gələcək inkişaf üçün mobil uyğunluq və əlavə filtr imkanları genişləndirilə bilər.

---


### 2. Data Keyfiyyəti Yoxlaması

Aşağıdakı yoxlamalar həyata keçirildi:

- Boş `created_at` dəyərləri;
- Təkrarlanan qeydlər;
- KPI nəticələrinin düzgünlüyü;
- Dashboard vizuallarının source dataset ilə uyğunluğu.

---

## Məhdudiyyətlər və Öyrənilənlər

Bu layihə zamanı dashboard hazırlanması, KPI yoxlanışı və vizual audit prosesləri praktiki şəkildə tətbiq edildi.

Əsas öyrənilən məqam:

Dashboard yalnız məlumatları göstərmək üçün deyil, istifadəçilərin düzgün qərar verməsinə kömək edən analitik vasitədir.

Dataset sintetik olduğu üçün real istifadəçi davranışlarını tam əks etdirməyə bilər.

Gələcək inkişaf üçün əlavə filtr imkanları, interaktiv seçimlər və daha geniş analitik göstəricilər əlavə edilə bilər.

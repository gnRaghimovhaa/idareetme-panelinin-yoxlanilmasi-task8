# Data Dictionary

## Dataset haqqında

Bu sənəd internship müraciət datasetində istifadə olunan sütunların təsvirini və məlumat strukturu haqqında məlumatı təqdim edir.

Dataset: `clean_task6.csv`

Ümumi qeyd sayı: 100

---

## Sütunların təsviri

| Sütun adı | Məlumat tipi | Təsvir | Nümunə |
|---|---|---|---|
| application_id | Integer | Hər müraciəti unikal şəkildə müəyyən edən identifikator | 1 |
| created_at | Date | Müraciətin yaradıldığı tarix | 2026-07-14 |
| status | String | Müraciətin cari vəziyyəti | ACCEPTED |
| score | Integer | Namizədin qiymətləndirmə balı | 95 |
| program | String | Namizədin müraciət etdiyi proqram istiqaməti | Data Analytics |
| age | Integer | Namizədin yaşı | 21 |

---

## Data Keyfiyyəti Qaydaları

| Yoxlama | Qayda |
|---|---|
| Unikal identifikasiya | application_id təkrarlanmamalıdır |
| Tarix formatı | created_at YYYY-MM-DD formatında olmalıdır |
| Status uyğunluğu | status yalnız müəyyən edilmiş dəyərlərdən ibarət olmalıdır |
| Bal aralığı | score 0-100 arasında olmalıdır |
| Yaş aralığı | age real dəyər olmalıdır |

---

## Qeydlər

Dataset sintetik məlumatlardan ibarətdir və real istifadəçi məlumatlarını əks etdirmir. Data dictionary dashboard analizi və məlumat keyfiyyəti yoxlamaları üçün hazırlanmışdır.
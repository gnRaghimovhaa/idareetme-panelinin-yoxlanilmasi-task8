# Internship Müraciət Dashboard Analizi

## Layihənin məqsədi

Bu layihənin məqsədi internship müraciət məlumatlarını analiz edərək əsas göstəriciləri (KPI) müəyyən etmək, məlumat keyfiyyətini yoxlamaq və istifadəçi üçün anlaşılan dashboard hazırlamaqdır.

Layihə çərçivəsində:
- Data təmizləmə prosesi həyata keçirilmiş;
- Müraciət göstəriciləri analiz edilmiş;
- KPI-lar hesablanmış;
- Vizual dashboard hazırlanmış;
- Dashboard nəticələri audit edilmişdir.

---

## Dataset haqqında

Layihədə internship müraciətlərini əks etdirən sintetik dataset istifadə edilmişdir.

Dataset aşağıdakı sütunlardan ibarətdir:

| Sütun | Təsvir |
|---|---|
| application_id | Müraciət identifikatoru |
| created_at | Müraciət tarixi |
| status | Müraciətin statusu |
| score | Namizəd balı |
| program | Seçilmiş proqram |
| age | Namizəd yaşı |

Dataset ümumilikdə 100 müraciətdən ibarətdir.

---

## Data Təmizləmə

Analizdən əvvəl məlumat keyfiyyətinin artırılması üçün aşağıdakı əməliyyatlar həyata keçirilmişdir:

- Boş dəyərlərin yoxlanılması;
- Tarix formatlarının standartlaşdırılması;
- Status dəyərlərinin uyğun formata gətirilməsi;
- Duplicate qeydlərin yoxlanılması;
- Data strukturunun yoxlanılması.

Təmizlənmiş dataset sonrakı analiz və dashboard hazırlanması üçün istifadə edilmişdir.

---

## KPI Analizi

Dashboard üçün əsas performans göstəriciləri hesablanmışdır:

| KPI | Nəticə |
|---|---|
| Ümumi müraciət sayı | 100 |
| Orta bal | 76.53 |
| Qəbul faizi | 34% |
| Rədd faizi | 36% |
| Gözləmə faizi | 30% |

Əlavə analizlər:

- Status üzrə müraciət bölgüsü;
- Proqramlar üzrə müraciət sayı;
- Aylar üzrə müraciət trendi;
- Proqramlar üzrə qəbul faizi.

---

## Dashboard

Hazırlanan dashboard vasitəsilə aşağıdakı göstəricilər vizuallaşdırılmışdır:

- Ümumi müraciət sayı;
- Orta bal;
- Status bölgüsü;
- Proqramlar üzrə müraciət sayı;
- Aylar üzrə müraciət dəyişimi;
- Proqramlar üzrə qəbul faizi.

Dashboard məqsədi müraciət məlumatlarını daha rahat analiz etmək və əsas nəticələri sürətli şəkildə təqdim etməkdir.

---

## Dashboard Audit

Dashboard hazırlandıqdan sonra nəticələrin düzgünlüyünü yoxlamaq üçün audit aparılmışdır.

Audit zamanı aşağıdakılar yoxlanılmışdır:

- KPI göstəricilərinin source dataset ilə uyğunluğu;
- Hesablama formulalarının düzgünlüyü;
- Vizual elementlərin oxunaqlılığı;
- Data keyfiyyəti problemləri.

Audit nəticəsində dashboard göstəricilərinin mənbə məlumatları ilə uyğun olduğu təsdiqlənmişdir.

Ətraflı audit sənədi:

[Dashboard Audit](audit.md)

---

## İstifadə olunan alətlər

- Google Sheets
- Jupyter Notebook
- GitHub
- Visual Studio

---

## Nəticələr

Bu layihə nəticəsində internship müraciət məlumatları analiz edilmiş və istifadəçi yönümlü dashboard hazırlanmışdır.

Əsas nəticələr:

- 100 müraciət analiz edilmişdir;
- Əsas KPI göstəriciləri hesablanmışdır;
- Data keyfiyyəti problemləri müəyyən edilmişdir;
- Dashboard nəticələrinin düzgünlüyü audit edilmişdir.

Layihə zamanı data analizi, vizuallaşdırma və dashboard yoxlanışı üzrə praktiki təcrübə əldə edilmişdir.

---

## Layihə strukturu
task-8/
│
├── data/
│   └── clean_task6.csv
│
├── dashboard/
│   └── internship_dashboard.xlsx
│
├── reports/
│   ├── audit.md
│   ├── kpi_validation.md
│   └── summary.md
│
├── screenshots/
│   │
│   ├── before/
│   │   ├── dashboard_before.png
│   │   ├── status_distribution_before.png
│   │   └── applications_by_program_before.png
│   │
│   ├── after/
│   │   ├── applications_over_time_after.png
│   │   └── acceptance_rate_by_program_after.png
│   │   
│   │
│   └── audit/
│       ├── data_quality_kpi.png
│       ├── dashboard_information_last_updated.png
│       ├── missing_created_date_records.png
│       └── findings_table.png
│
├── Data_Dictionary.md
│
└── README.md
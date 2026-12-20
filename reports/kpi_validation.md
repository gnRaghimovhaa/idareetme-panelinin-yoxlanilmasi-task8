# KPI Validation

| KPI | Formula | Mənbə | Nəticə | Status |
|-|-|-|-|-|
| Total Applications | COUNT(application_id) | application.csv | 100 | OK |
| Average Score | SUM(score) / COUNT(score) | application.csv | 76.53 | OK |
| Acceptance Rate | ACCEPTED / Total Applications * 100 | application.csv | 34% | OK |
| Rejection Rate | REJECTED / Total Applications * 100 | application.csv | 36% | OK |
| Pending Rate | PENDING / Total Applications * 100 | application.csv | 30% | OK |

## Yoxlama nəticəsi

Dashboard göstəriciləri source dataset ilə müqayisə edildi. Bütün KPI nəticələri hesablanmış dəyərlərlə uyğunlaşdırıldı.

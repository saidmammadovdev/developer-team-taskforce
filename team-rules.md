# Komanda qaydaları (Task Force)

## Ünsiyyət

- Əsas ünsiyyət kanalımız Discord qrupudur.
- Mesajlara ən geci 24 saat ərzində cavab veririk.
- Tapşırığı vaxtında edə bilməyəcəyiksə (imtahan, iş və s.), əvvəlcədən xəbər veririk.
- Problemlə üzləşəndə 30 dəqiqədən çox tək ilişib qalmırıq, komandadan kömək istəyirik.

## Git qaydaları

- `main` branch-inə birbaşa commit və push etmək olmaz.
- Hər kəs öz branch-ində işləyir: `feature/ad-soyad`.
- İşə başlamazdan əvvəl `main`-i yeniləyirik: `git switch main` və `git pull origin main`.
- Hər üzv minimum 2 mənalı commit edir.
- Commit mesajı nə edildiyini aydın göstərir, məsələn: `docs: members.md faylına üzvlərin siyahısını əlavə et`.
- Parol, token və digər gizli məlumatları repo-ya yazmırıq.

## Pull Request və yoxlama

- `main`-ə dəyişiklik yalnız Pull Request ilə daxil olur.
- Hər PR-ə müəllifdən başqa ən azı bir üzv baxır, rəy yazır və təsdiqləyir (Approve).
- Təsdiq olmadan merge etmirik.
- Rəylər hörmətli və konkret olur.
- Merge-dən sonra hər kəs `main`-ə keçib `git pull origin main` edir.

## Rollar

- **Team Lead:** repo-nu idarə edir, tapşırıqları bölür, prosesə nəzarət edir.
- **Developer:** öz faylını hazırlayır, PR açır və komanda yoldaşının PR-inə rəy yazır.

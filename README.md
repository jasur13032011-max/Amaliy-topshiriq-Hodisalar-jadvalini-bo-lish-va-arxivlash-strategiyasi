# Amaliy-topshiriq-Hodisalar-jadvalini-bo-lish-va-arxivlash-strategiyasi
[hodisalar_partition_arxiv.sql](https://github.com/user-attachments/files/36893425/hodisalar_partition_arxiv.sql)
-- ============================================================================
-- AMALIY TOPSHIRIQ: HODISALAR JADVALINI BO'LISH VA ARXIVLASH STRATEGIYASI
-- ============================================================================
-- 1-TALAB: YOZMA QAROR (TANLANGAN STRATEGIYA, MUQOBILLAR VA PARTITIONINGSIZ HOLAT)
-- ----------------------------------------------------------------------------
-- * Tanlangan strategiya: RANGE partitioning (vaqt/sana ustuni `sodir_bolgan_vaqt`
--   bo'yicha). Nega? Mobil ilova telemetriyasi vaqt o'qida o'sib boradi,
--   so'rovlarning ~95% i oxirgi 30 kunlik sana diapazoni bo'yicha filtrlaydi
--   (partition pruning ishlashi uchun sana/vaqt bo'yicha RANGE eng tabiiy),
--   hamda 12 oydan eski bo'limlarni har oy `DETACH PARTITION` bilan uzib,
--   arxivlash (yoki o'chirish) juda tez va yengil bajariladi.
-- * Nega LIST mos emas? LIST aniq diskret qiymatlar to'plami (masalan, viloyat,
--   ijarachi/tenant yoki hodisa turi) uchun mo'ljallangan; vaqt o'tishi bilan
--   har oy/chorak yangilanadigan uzluksiz sana diapazonlarini va eski davrni
--   arxivdan ajratishni boshqarishda RANGE kabi tabiiy emas.
-- * Nega HASH mos emas? HASH qatorlarni modullar/xesh bo'yicha deyarli teng
--   bo'lib tashlaydi — bunda oxirgi 30 kunlik so'rov barcha xesh bo'limlarga
--   murojaat qiladi (sana diapazonida pruning ishlamaydi) va "12 oydan eski
--   ma'lumotni bitta bo'lim sifatida arxivga chiqarish" imkonsiz bo'ladi, chunki
--   eski va yangi yozuvlar barcha xesh bo'limlarga aralashib ketgan.
-- * Partitioning O'RNIGA nima qilish mumkin edi?
--   1) To'g'ri kompozit/qisman B-tree yoki BRIN indekslar (masalan, `(sodir_bolgan_vaqt)`
--      yoki BRIN `sodir_bolgan_vaqt` indeksi);
--   2) So'rovlarni sargable diapazon shartlariga qayta yozish;
--   3) Muntazam batch arxivlash (`INSERT INTO arxiv ... SELECT ... WHERE ... < ...; DELETE ...`)
--      yoki jadvalni yil/oy bo'yicha alohida jadvallarga + `UNION ALL` VIEW ga bo'lish.
--   Qachon partitioning bo'lmasa ham yetarli bo'lardi? Agar umumiy qatorlar soni
--   bir necha o'n milliongacha bo'lib, apparat resurslari (RAM/SSD) yetarli
--   bo'lsa, eski ma'lumotni arxivlash talabi bo'lmasa yoki indekslar/arxivlash
--   kutilgan kechikish va texnik xizmat (VACUUM/bloat) talablarini to'liq qoplasa.
-- ----------------------------------------------------------------------------
-- 10-TALAB: AGAR BO'LISH LIST BO'YICHA (MASALAN, IJARACHI / TENANT_ID) BO'LGANIDA
-- Sxemada partition kaliti `sodir_bolgan_vaqt` o'rniga `tenant_id` bo'lib,
-- bo'limlar sana oraliqlari emas, balki `FOR VALUES IN ('tenant_a', ...)`
-- ro'yxatlari bilan tuzilar edi; so'rovlar esa sana diapazoni bo'yicha vaqt
-- bo'limlarini qisqartirish o'rniga `WHERE tenant_id = ...` orqali tegishli
-- ijarachi bo'limiga yo'naltirilar edi.
-- ============================================================================

DROP TABLE IF EXISTS hodisalar;

-- 2-TALAB: RANGE bo'yicha bo'lingan jadval, >= 4 bo'lim, DEFAULT bo'lim
-- va PRIMARY KEY tarkibida partition kaliti (`sodir_bolgan_vaqt`).
CREATE TABLE hodisalar (
    id                BIGSERIAL   NOT NULL,
    foydalanuvchi_id  BIGINT      NOT NULL,
    hodisa_nomi       VARCHAR(64) NOT NULL,
    sodir_bolgan_vaqt TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (id, sodir_bolgan_vaqt)
) PARTITION BY RANGE (sodir_bolgan_vaqt);

-- Kamida 4 ta bo'lim (2025-yil 4 ta chorak: Q1, Q2, Q3, Q4) + DEFAULT bo'lim
CREATE TABLE hodisalar_2025_q1 PARTITION OF hodisalar
    FOR VALUES FROM ('2025-01-01 00:00:00+05') TO ('2025-04-01 00:00:00+05');

CREATE TABLE hodisalar_2025_q2 PARTITION OF hodisalar
    FOR VALUES FROM ('2025-04-01 00:00:00+05') TO ('2025-07-01 00:00:00+05');

CREATE TABLE hodisalar_2025_q3 PARTITION OF hodisalar
    FOR VALUES FROM ('2025-07-01 00:00:00+05') TO ('2025-10-01 00:00:00+05');

CREATE TABLE hodisalar_2025_q4 PARTITION OF hodisalar
    FOR VALUES FROM ('2025-10-01 00:00:00+05') TO ('2026-01-01 00:00:00+05');

CREATE TABLE hodisalar_default PARTITION OF hodisalar DEFAULT;

-- 4-TALAB: Indeks ONA jadvalda (`hodisalar`) yaratiladi va mavjud hamda
-- kelajakdagi barcha bo'limlarga avtomatik tarqaladi.
CREATE INDEX idx_hodisalar_vaqt_foydalanuvchi
    ON hodisalar (sodir_bolgan_vaqt, foydalanuvchi_id);

-- 3-TALAB: Kamida 200 000 qator (240 000 qator) generate_series bilan yuklash
INSERT INTO hodisalar (foydalanuvchi_id, hodisa_nomi, sodir_bolgan_vaqt)
SELECT
    ((g - 1) % 50000) + 1 AS foydalanuvchi_id,
    CASE (g % 4)
        WHEN 0 THEN 'app_open'
        WHEN 1 THEN 'screen_view'
        WHEN 2 THEN 'button_click'
        ELSE 'session_end'
    END AS hodisa_nomi,
    TIMESTAMPTZ '2025-01-01 00:00:00+05'
        + (((g - 1) % 365) || ' days')::INTERVAL
        + (((g * 19) % 86400) || ' seconds')::INTERVAL AS sodir_bolgan_vaqt
FROM generate_series(1, 240000) AS g;

-- Bitta qatorni DEFAULT bo'limga tushirish uchun 2026-yil sanasi bilan qo'shamiz
INSERT INTO hodisalar (foydalanuvchi_id, hodisa_nomi, sodir_bolgan_vaqt)
VALUES (999, 'future_ping', TIMESTAMPTZ '2026-06-15 12:00:00+05');

ANALYZE hodisalar;

-- 3-TALAB: tableoid orqali qatorlarning bo'limlar bo'yicha taqsimoti
SELECT
    tableoid::regclass AS bolim_nomi,
    COUNT(*)           AS qator_soni
FROM hodisalar
GROUP BY tableoid::regclass
ORDER BY bolim_nomi;

-- ============================================================================
-- 5-TALAB: PRUNING ISHLAGAN HOLAT (FILTR PARTITION KALITINING O'ZIGA)
-- ============================================================================
-- Filtr bevosita `sodir_bolgan_vaqt` ustuniga qo'yilganda planner faqat
-- `hodisalar_2025_q4` bo'limini tanlaydi (Subplans Removed / faqat bitta bo'lim).
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, foydalanuvchi_id, hodisa_nomi, sodir_bolgan_vaqt
FROM hodisalar
WHERE sodir_bolgan_vaqt >= TIMESTAMPTZ '2025-11-01 00:00:00+05'
  AND sodir_bolgan_vaqt <  TIMESTAMPTZ '2025-12-01 00:00:00+05';

-- ============================================================================
-- 6-TALAB: PRUNING BUZILGAN HOLAT (EXTRACT) VA QAYTA YOZILGAN TUZATILGAN VARIANT
-- ============================================================================
-- 6.1) Kalitga `EXTRACT(...)` qo'llanganda pruning buziladi: barcha bo'limlar
-- (q1, q2, q3, q4, default) skanerlanadi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, foydalanuvchi_id, hodisa_nomi, sodir_bolgan_vaqt
FROM hodisalar
WHERE EXTRACT(MONTH FROM sodir_bolgan_vaqt) = 11
  AND EXTRACT(YEAR  FROM sodir_bolgan_vaqt) = 2025;

-- 6.2) Tuzatilgan variant: to'g'ridan-to'g'ri sana/vaqt diapazoni filtri bilan
-- partition pruning qayta ishlaydi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, foydalanuvchi_id, hodisa_nomi, sodir_bolgan_vaqt
FROM hodisalar
WHERE sodir_bolgan_vaqt >= TIMESTAMPTZ '2025-11-01 00:00:00+05'
  AND sodir_bolgan_vaqt <  TIMESTAMPTZ '2025-12-01 00:00:00+05';

-- ============================================================================
-- 7-TALAB: DEFAULT BO'LIMSIZ INSERT XATOSI (IZOH)
-- ============================================================================
-- Agar `hodisalar_default` bo'limi mavjud bo'lmasa va jadvalga hech bir
-- bo'lim diapazoniga tushmaydigan sana (masalan, '2026-06-15') bilan `INSERT`
-- qilinsa, PostgreSQL quyidagi xatoni qaytaradi:
--   ERROR:  no partition of relation "hodisalar" found for row
--   DETAIL:  Partition key of the failing row contains (sodir_bolgan_vaqt) = (2026-06-15 12:00:00+05).

-- ============================================================================
-- 8-TALAB: ARXIVLASH — DETACH PARTITION, QATOR SONLARI VA ATTACH BILAN QAYTARISH
-- ============================================================================
-- 8.1) Ajratishdan OLDINGI umumiy qator soni va eng eski bo'lim (`hodisalar_2025_q1`) qator soni:
SELECT COUNT(*) AS ajratishdan_oldingi_jami_qator FROM hodisalar;
SELECT COUNT(*) AS q1_ajratishdan_oldingi_qator   FROM hodisalar_2025_q1;

-- 8.2) Eng eski bo'limni ajratib olish (arxivlash):
ALTER TABLE hodisalar DETACH PARTITION hodisalar_2025_q1;

-- 8.3) Ajratishdan KEYINGI qator sonlari va ma'lumot yo'qolmagani isboti:
SELECT COUNT(*) AS ajratishdan_keyingi_hodisalar_qator FROM hodisalar;
SELECT COUNT(*) AS alohida_arxiv_jadvalidagi_qator     FROM hodisalar_2025_q1;

-- 8.4) Bo'limni `ATTACH PARTITION` bilan qayta ulash:
ALTER TABLE hodisalar ATTACH PARTITION hodisalar_2025_q1
    FOR VALUES FROM ('2025-01-01 00:00:00+05') TO ('2025-04-01 00:00:00+05');

SELECT COUNT(*) AS qayta_biriktirilgandan_keyingi_jami_qator FROM hodisalar;

-- ============================================================================
-- 9-TALAB: UNIQUE CHEKLOV VA PARTITION KALITI QOIDASI
-- ============================================================================
-- Partitionlangan jadvalda `UNIQUE` (yoki `PRIMARY KEY`) cheklovi barcha
-- bo'limlar kesimida noyoblikni kafolatlashi uchun tarkibida partition kaliti
-- (`sodir_bolgan_vaqt`) bo'lishi SHART. Aks holda PostgreSQL quyidagi xatoni beradi:
--   ERROR:  unique constraint on partitioned table must include all partitioning columns
--   DETAIL:  PRIMARY KEY constraint on table "hodisalar" lacks column "sodir_bolgan_vaqt"
--   (yoki UNIQUE constraint ... lacks column "sodir_bolgan_vaqt").
--
-- To'g'ri variant (partition kaliti `sodir_bolgan_vaqt` kiritilgan):
ALTER TABLE hodisalar
    ADD CONSTRAINT uq_hodisalar_foydalanuvchi_vaqt_nomi
    UNIQUE (foydalanuvchi_id, sodir_bolgan_vaqt, hodisa_nomi);
Muhim aniqlik: Ushbu ishchi muhitda PostgreSQL serveri (psql / postgres) o'rnatilmaganligi sababli skript sintaksisi va barcha 10 talab bo'yicha tuzilmasi tekshirildi; haqiqiy EXPLAIN (ANALYZE, BUFFERS), tableoid taqsimoti, DETACH/ATTACH qator sonlari hamda server xato matnlarini faylni o'z PostgreSQL bazangizda ishga tushirib, bevosita tekshirishingiz kerak.

1. Bo'lish strategiyasi bo'yicha qaror va muqobillar
Tanlangan strategiya (RANGE): Vaqt o'qida o'sib boruvchi telemetriya jurnali (sodir_bolgan_vaqt), 30 kunlik sana diapazoni bo'yicha ~95% so'rovlar va 12 oydan eski ma'lumotlarni bo'lim bo'yicha arxivlash (DETACH PARTITION) uchun RANGE eng mos usul.

Nega LIST va HASH mos emas? LIST aniq diskret qiymatlar (masalan, tenant_id yoki kategoriya) uchun qulay, uzluksiz sana diapazonlari va vaqt bo'yicha arxivlash uchun emas; HASH esa qatorlarni teng bo'lib tashlagani sabab sana diapazonida pruning qilolmaydi va eski ma'lumotni bitta bo'lim sifatida ajratishga imkon bermaydi.

Partitioning o'rniga muqobillar va qachon yetarli bo'lardi: Tegishli indekslar (B-tree/BRIN), sargable so'rovlar va davriy batch arxivlash (DELETE + VACUUM yoki alohida jadvallar) agar umumiy hajm uncha katta bo'lmasa, resurslar yetarli bo'lsa va operatsion/arxivlash talablari kichik bo'lsa yetarli bo'lishi mumkin.

LIST (masalan, ijarachi/tenant_id) bo'lganda: Sxemada partition kaliti tenant_id bo'lib, bo'limlar FOR VALUES IN (...) bilan belgilanadi, so'rovlar esa sana oraliqlari o'rniga tenant_id bo'yicha filtrlashga tayanadi.

2. Sxema, pruning, cheklovlar va arxivlash
Jadval, bo'limlar va indeks: hodisalar jadvali sodir_bolgan_vaqt bo'yicha RANGE ko'rinishida tuzildi (PRIMARY KEY (id, sodir_bolgan_vaqt)), 4 ta chorak bo'limi hamda DEFAULT bo'lim yaratildi; indeks ona jadvalda yaratilganda barcha bo'limlarga avtomatik tarqaladi.

Pruning ishlashi va buzilishi: Filtr bevosita sodir_bolgan_vaqt diapazoniga berilganda faqat mos chorak bo'limi skanerlanadi; EXTRACT(...) qo'llanganda esa barcha bo'limlar skanerlanib pruning buziladi, to'g'ridan-to'g'ri sana/vaqt diapazoniga qaytarilgach tiklanadi.

DEFAULT bo'limsiz INSERT va UNIQUE cheklovi: DEFAULT bo'lim bo'lmasa va mos bo'lim topilmasa no partition of relation ... found for row xatosi chiqadi; UNIQUE cheklovida partition kaliti (sodir_bolgan_vaqt) bo'lmasa unique constraint on partitioned table must include all partitioning columns xatosi beriladi.

DETACH va ATTACH: ALTER TABLE hodisalar DETACH PARTITION hodisalar_2025_q1 orqali bo'lim mustaqil jadvalga ajratilib, qator sonlari tekshiriladi (ma'lumot yo'qolmaydi), so'ng ATTACH PARTITION bilan qayta ulanadi.

<img src="./assets/banner.svg" width="100%" alt="Football Corner">

[English](README.md) · [Русский](README_RU.md) · **Azərbaycan**

# ⚽ Football Corner Intelligence Bot

> **Künc siqnallarının süni intellekt analiz mühərriki**
> *Künc zərbələrinin peşəkar proqnozu və mərc analitikası sistemi*

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://python.org)
[![PyQt6](https://img.shields.io/badge/GUI-PyQt6-green)](https://www.riverbankcomputing.com/software/pyqt/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🌟 İcmal

**Football Corner Intelligence Bot** futbol oyunlarını **çoxfaktorlu süni intellekt analizi** ilə təhlil edən peşəkar iş masası tətbiqidir. Künc zərbələri üzrə ağıllı proqnozlar hazırlayır. Peşəkar futbol analitiki kimi komanda statistikasını, taktiki profilləri, son formanı, qarşılıqlı oyunları, oyun kontekstini və heyəti qiymətləndirir.

### 🎯 Nə edir

- **İnternetdən avtomatik məlumat toplanması** — Komandaları, statistikanı və H2H məlumatını API-Football vasitəsilə gətirir
- **50 komandalıq demo rejimi** — 7 liqadan top klubların daxili bazası
- **Bu günün canlı oyunları** — Aktual oyunların siyahısını avtomatik alır
- **Dərin oyun analizi** — 6 əsas amili qiymətləndirir (komanda gücü, forma, H2H, taktiki profil, kontekst, heyət)
- **Siqnalların yaradılması** — 5 bazar üçün əminlik qiyməti olan künc proqnozları
- **Aydın əsaslandırma** — Hər siqnalın oxunaqlı izahı var
- **Hazır oyunlar** — Əvvəlcədən yüklənmiş oyunlar (El Clasico, Bundesliga, Champions League və s.)
- **Peşəkar interfeys** — Tünd mövzu, analiz real vaxtda
- **Telegram inteqrasiyası** — Siqnalları birbaşa Telegram kanallarına göndərir
- **İxrac** — Köçürmə, TXT və ya Excel

---

## 📊 Dəstəklənən bazarlar

| Bazar | Təsvir |
|--------|-------------|
| **Total Match Corners** | Oyundakı künc zərbələrinin cəmi |
| **Team A Total** | Ev sahibinin künc proqnozu |
| **Team B Total** | Qonaq komandanın künc proqnozu |
| **First Half** | Birinci hissədəki künclər |
| **Second Half** | İkinci hissədəki künclər |

### Siqnal reytinqləri

| Reytinq | Əminlik | Mənası |
|--------|-----------|---------|
| ⚪ **Speculative** | 0–70% | Aşağı əminlik, ehtiyatlı olun |
| 🟡 **Decent** | 70–80% | Orta potensial |
| 🟢 **Good** | 80–86% | Yaxşı siqnal |
| 🔵 **Strong** | 86–92% | Yüksək əminlik |
| 🔴 **Elite** | 92–100% | Ən yüksək səviyyəli siqnal |

---

## 🔧 Analiz amilləri

| Amil | Çəki | Nəyi ölçür |
|--------|-------|------------------|
| **Komanda gücü** | 25% | Əsas künc ortalamaları, ev və səfər bölgüsü, hücum məhsuldarlığı |
| **Son forma** | 20% | Son 3/5/10 oyun; yaxın oyunların çəkisi daha yüksəkdir |
| **Qarşılıqlı oyunlar** | 15% | Tarixi görüşlərin qanunauyğunluğu və sabitliyi |
| **Taktiki profil** | 15% | Oyun üslubu (cinah ötürmələri, topa sahiblik, əks-hücum və s.) |
| **Oyun konteksti** | 10% | Derbi, çempionluq mübarizəsi, düşmə zonası, kubok oyunları |
| **Heyətin təsiri** | 10% | Əsas oyunçuların olmaması, rotasiya riski |

> ⚙️ Bütün çəkilər Config panelində dəyişdirilə bilər

---

## 🌐 Avtomatik məlumat toplanması

### FootballDataCollector

Sistem **3 məlumat mənbəyini** dəstəkləyir:

1. **API-Football** (ödənişsiz, gündə 100 sorğu) — komanda axtarışı, statistika, H2H
2. **FlashScore** — real vaxt rejimində parsing (ehtiyat mənbə)
3. **Football-data.org** — alternativ API

İnternet olmadıqda və ya API limiti bitdikdə **DemoDataProvider** avtomatik işə düşür.

### DemoDataProvider (50 komanda)

7 liqadan **50 top klubun** daxili bazası:

| Liqa | Komandalar |
|--------|-------|
| 🇪🇸 **La Liga** | Real Madrid, Barcelona, Atlético Madrid, Valencia, Sevilla, Real Sociedad, Athletic Bilbao, Villarreal, Real Betis, Getafe, Granada, Alavés |
| 🏴󠁧󠁢󠁥󠁮󠁧󠁿 **Premier League** | Manchester City, Arsenal, Liverpool, Chelsea, Manchester United, Tottenham, Aston Villa, Brentford, Fulham |
| 🇩🇪 **Bundesliga** | Bayern Munich, Borussia Dortmund, Bochum, Hoffenheim |
| 🇮🇹 **Serie A** | AC Milan, Juventus, Inter Milan, Roma, Napoli, Lazio, Fiorentina, Monza, Cagliari, Empoli |
| 🇫🇷 **Ligue 1** | PSG, Lyon, Marseille, Monaco, Strasbourg, Lille, Nice, Reims, Brest |
| 🇳🇱 **Eredivisie** | Ajax, Feyenoord, PSV |
| 🇵🇹 **Liga Portugal** | Benfica, Porto, Sporting |

**18 H2H cütlüyü** real məlumatla verilib, o cümlədən:
- El Clásico (Real Madrid vs Barcelona)
- Der Klassiker (Bayern vs Dortmund)
- Derby della Madonnina (AC Milan vs Inter)
- Derby della Mole (Juventus vs Inter)
- Le Classique (PSG vs Marseille)
- De Klassieker (Ajax vs Feyenoord)
- O Clássico (Benfica vs Porto)
- və digərləri

### Canlı oyunlar

`LiveMatchFetcher` bugünkü və sabahkı oyunları avtomatik gətirir:
- API-Football vasitəsilə
- OpenLigaDB vasitəsilə (ödənişsiz)
- İnternet olmayanda məşhur liqaların ehtiyat oyunları

---

## 🚀 Quraşdırma

### İlkin tələblər

- Python **3.10 və ya daha yuxarı**
- pip (Python paket meneceri)

### Hazırlıq

```bash
# 1. Clone the repository
git clone https://github.com/Otec999/football-corner-ai.git
cd football-corner-ai

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the application
python main.py
```

---

## 🎮 Necə istifadə etməli

### Presetlərlə sürətli başlanğıc

1. Tətbiqi işə salın: `python main.py`
2. Yuxarı solda **"📂 Select Match Preset"** düyməsinə basın
3. Hazır oyunu seçin (məsələn, *"El Clasico: Real Madrid vs Barcelona"*)
4. **"🚀 RUN INTELLIGENCE ANALYSIS"** düyməsinə basın
5. Nəticələrə sağ paneldəki bölmələrdə baxın

### Avtomatik məlumat toplanması (onlayn rejim)

1. Komanda adlarını daxil edin (məsələn, "Real Madrid", "Barcelona")
2. **"🌐 Collect Data From Internet"** düyməsinə basın
3. Sistem avtomatik tapır:
   - API vasitəsilə komanda statistikası
   - Qarşılıqlı oyunlar (H2H)
   - Oyun konteksti (turnir, əhəmiyyət)
4. **"🚀 RUN INTELLIGENCE ANALYSIS"** düyməsinə basın

### Əl ilə daxil etmə

1. Turniri, komandaları və turu daxil edin
2. Komanda statistikasını doldurun (ümumi, ev və səfər ortalamaları)
3. Hər iki komanda üçün taktiki profil seçin
4. Varsa, qarşılıqlı oyun məlumatını əlavə edin
5. Oyun kontekstini qurun (derbi, kubok və s.)
6. Heyət məlumatını göstərin
7. **"Analyze"** düyməsinə basın

### API açarının qurulması (istəyə bağlı)

Real internet məlumatı üçün:

1. [api-football.com](https://www.api-football.com/) saytında qeydiyyatdan keçin (ödənişsiz, gündə 100 sorğu)
2. API açarını Config panelindəki **"API Keys"** bölməsinə yazın
3. Və ya artıq qurulmuş daxili demo açarından istifadə edin

### Telegram qurulması (istəyə bağlı)

1. [@BotFather](https://t.me/BotFather) vasitəsilə bot yaradın
2. Bot tokenini köçürün
3. Çat ID-nizi tapın
4. Hər ikisini Config panelinə daxil edin
5. **"Test Telegram Connection"** düyməsinə basın

---

## 📁 Layihənin quruluşu

```
football-corner-ai/
├── core/                      # Analysis engine & data collection
│   ├── __init__.py            # Package exports
│   ├── analysis_engine.py     # AI analysis logic
│   ├── data_collector.py      # Data collection (API + 50-team demo DB)
│   ├── live_matches.py        # Live match fetching
│   └── telegram_bot.py        # Telegram integration
├── data/
│   └── presets.py             # Pre-configured match presets
├── gui/
│   ├── __init__.py            # Package init
│   └── main_window.py         # PyQt6 GUI (882 lines)
├── main.py                    # Application entry point
└── requirements.txt           # Python dependencies
```

---

## 🧠 Analiz necə işləyir

Mühərrik futbol analitiklərinin düşüncə gedişatını təqlid edir:

1. **Məlumat toplanması** → İnternetdən və ya daxili bazadan, avtomatik
2. **Amillərin analizi** → Hər amil ayrı-ayrı qiymətləndirilir
3. **Çəkili hesablama** → Amillər tənzimlənə bilən çəkilərlə birləşdirilir
4. **Kontekst düzəlişi** → Oyunun vəziyyəti proqnozu dəyişdirir
5. **Əminliyin qiymətləndirilməsi** → Məlumatın keyfiyyəti və uyğunluğu əminlik səviyyəsini müəyyən edir
6. **Siqnalların sıralanması** → Beş bazarın hamısı proqnozlaşdırılan dəyərə görə sıralanır

---

## 🖥️ İnterfeys

```
┌─────────────────────────────────────────────────────────────┐
│  ⚽ Football Corner Intelligence Bot          v1.0.0       │
├───────────┬─────────────────────────────────────────────────┤
│ 📋 Input  │  🚀 RUN INTELLIGENCE ANALYSIS                  │
│           │  ┌─────────────────────────────────────────┐    │
│ Teams     │  │ 📊 Summary  │ 🎯 Signals │ 📱 Telegram │    │
│ Stats     │  │                                         │    │
│ H2H       │  │ Match Analysis Report                    │    │
│ Context   │  │ Home: Real Madrid   |   Away: Barcelona  │    │
│ Lineup    │  │ Projected Total: 11.5  Corners           │    │
│           │  │ Best Signal: 🔵 Strong (88% confidence)  │    │
│           │  │                                         │    │
│ ⚙️ Config │  │ [📋 Copy] [💾 TXT] [📊 Excel]          │    │
└───────────┴─────────────────────────────────────────────────┘
```

---

## 📝 Lisenziya

Bu layihənin lisenziyası **MIT License**-dir — təfərrüatlar [LICENSE](LICENSE) faylındadır.

---

## 🤝 Töhfə

Töhfələr qəbul olunur. İstəsəniz:
- Xətaları bildirin
- Yaxşılaşdırma təklif edin
- Oyun presetləri əlavə edin
- Analiz mühərrikini təkmilləşdirin
- Demo bazasına yeni komandalar əlavə edin

---

## ⚠️ Xəbərdarlıq

> **Yalnız təhsil və məlumat məqsədləri üçündür.** İdman mərcləri maliyyə riski daşıyır. Bu alət məlumatlara əsaslanan analiz verir, nəticəyə zəmanət vermir. Həmişə məsuliyyətlə oynayın.

---

<p align="center">
  Futbol analitikası üçün ❤️ ilə hazırlanıb
</p>

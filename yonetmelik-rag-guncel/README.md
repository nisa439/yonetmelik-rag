# Türkçe Yönetmelik Soru-Cevap Asistanı (RAG) ve Türkçe Embedding İnce Ayarı

YZM-A609 Doğal Dil İşleme dönem projesi — Nisanur Polat (260708011)

Samsun Üniversitesi'nin iki yönetmeliği üzerinde (Ön Lisans ve Lisans Eğitim-Öğretim, Lisansüstü Eğitim ve Öğretim) Türkçe soru-cevap yapan bir RAG sistemi ve çok dilli bir cümle gömme modelinin Türkçe NLI verisiyle ince ayarının getirme başarısına etkisi.

- **Rapor:** `Polat_YZM-A609_Rapor.pdf` (teslim dosyasında)
- **Demo videosu:** [bağlantı eklenecek]
- **İnce ayarlı model ağırlıkları:** [bağlantı eklenecek]
- **İşlenmiş veri:** bu depodaki `data/` klasörü

## Depo yapısı

| Yol | İçerik |
|---|---|
| `notebooks/01_kurulum_ve_veri.ipynb` | PDF'ten metin çıkarma, madde tabanlı parçalama (`chunks.jsonl`) |
| `notebooks/02_baseline_ve_ince_ayar.ipynb` | BM25, MiniLM, bge-m3 baseline'ları; MiniLM'in NLI-TR ile 3 tohumlu ince ayarı; STSb-TR ve getirme değerlendirmesi |
| `notebooks/03_rag_ve_llm.ipynb` | Hibrit (RRF) getirme, LLM ile cevap üretimi (RAG'li ve RAG'siz), otomatik göstergeler |
| `data/chunks.jsonl` | 124 parça (iki yönetmelik, madde tabanlı) |
| `data/soru_cevap.csv` | 54 soruluk değerlendirme seti (48 cevaplanabilir, 6 cevapsız; dev/test ayrımı sabit) |
| `results/` | Deney çıktıları (getirme, STSb-TR, eğitim maliyeti, RAG özeti) |

Yönetmelik PDF'leri depoya konmadı. Kaynaklar: Samsun Üniversitesi Öğrenci İşleri (Ön Lisans ve Lisans, 11/1/2025 değişikliği dahil, RG 5/5/2022-31826) ve Lisansüstü Eğitim Enstitüsü (RG 21.06.2019-30808, orijinal metin; sonraki değişiklikler işlenmemiş olabilir).

## Çalıştırma

Defterler Google Colab için yazıldı ve Google Drive'da `nlp_proje/` klasörü bekler (`pdfs/`, `data/`, `models/`, `results/`). Sırayla:

1. `01` — `pdfs/` içine iki PDF konur; `data/chunks.jsonl` üretilir. (Hazır dosya bu depoda var.)
2. `02` — `data/soru_cevap.csv` gerekir; T4 GPU'da ince ayar tohum başına ~5 dk sürer.
3. `03` — bge-m3 ve Qwen2.5-7B-Instruct (4-bit) indirir; 216 üretim T4'te ~17 dk sürdü.

```
pip install -r requirements.txt
```

## Başlıca sonuçlar (test kümesi, 37 cevaplanabilir soru)

| Sistem | R@1 | R@3 | R@5 | MRR |
|---|---|---|---|---|
| BM25 | 0.189 | 0.297 | 0.405 | 0.307 |
| BM25 (kök5) | 0.243 | 0.459 | 0.541 | 0.397 |
| MiniLM (ince ayarsız) | 0.270 | 0.432 | 0.595 | 0.405 |
| MiniLM + NLI-TR (3 tohum ort.) | 0.243 | 0.396 | 0.577 | 0.389 |
| bge-m3 | 0.405 | 0.703 | 0.811 | 0.587 |

STSb-TR Spearman: MiniLM 0.784 → ince ayar sonrası 0.806 (3 tohum, std ≈ 0.001); bge-m3 0.796.

İnce ayar cümle benzerliğini iyileştirdi ancak yönetmelik getirmesinde anlamlı bir kazanç göstermedi. Test kümesi küçüktür (37 soru), küçük farklar gürültü sınırındadır.

## Son sistem ve yanıt değerlendirmesi

Son sistem: bge-m3 (kural tabanlı lisans/lisansüstü yönlendirme) → ilk 20 aday → `BAAI/bge-reranker-v2-m3` ile yeniden sıralama → ilk 5 madde → Qwen2.5-14B-Instruct (4-bit), prompt v1.

| Küme | Yazar puanı | "Bulunamadı" (cevaplanabilir) | Doğru ret (cevapsız) |
|---|---|---|---|
| Eski test (37 + 5 soru) | 0,77 | 3/37 | 4/5 |
| Yeni soru seti (25 + 3 soru, sistem dondurulduktan sonra) | 0,94 | 0/25 | 3/3 |
| Birleşik (62 + 8 soru) | 0,84 | 3/62 | 7/8 |

Puanlar tek puanlayıcıyla (1 / 0,5 / 0) verilmiştir; iki küme farklı zorluktadır (yeni sorular yönetmelik diline daha yakındır), bu yüzden 0,94 ile 0,77 birbirinin yerine konmamalıdır.

## Dosyalar

- `notebooks/01`–`03`: veri hazırlama, ince ayar ve ilk RAG deneyleri; `04_demo_gradio.ipynb`: son sistemle Gradio demosu (GPU gerekir).
- `notebooks/05`–`06`: prompt, yönlendirme/reranker ve 14B denemeleri; `07_yeni_degerlendirme.ipynb`: yeni 28 soruda dondurulmuş sistemin değerlendirmesi.
- `data/`: parçalar (`chunks.jsonl`), ilk soru seti (`soru_cevap.csv`, `soru_cevap_dogrulanmis.csv`), yeni soru seti (`yeni_sorular.csv`).
- `results/`: getirme ve üretim çıktıları (`uretim_final_7b.csv`, `uretim_final_14b.csv`, `yeni_uretim_14b.csv`, `getirme_iyilestirme.csv`, `puanlama_degerlendirme.csv`).
- Notebook'lar Colab'da Google Drive'daki `nlp_proje` klasörünü kullanır; ince ayarlı model ağırlıkları ve işlenmiş veri için rapordaki bağlantıya bakın.

## Veri kaynakları ve lisanslar

- NLI-TR (SNLI-TR): <https://huggingface.co/datasets/boun-tabi/nli_tr> — lisans koşulları veri kartında belirtilmiştir.
- STSb-TR: <https://huggingface.co/datasets/figenfikri/stsb_tr> — CC BY-SA 4.0.
- Modeller: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`, `BAAI/bge-m3`, `Qwen/Qwen2.5-7B-Instruct`, `Qwen/Qwen2.5-14B-Instruct`, `BAAI/bge-reranker-v2-m3`.
- `data/soru_cevap.csv`: taslaklar LLM yardımıyla üretildi, madde numaraları ve kanıt ifadeleri otomatik kontrol edildi, ikinci bir LLM ile karşılaştırıldı ve bir kısmı yazar tarafından elle doğrulandı.

## Sınırlılıklar

Küçük değerlendirme seti (54 soru), tek üniversitenin iki yönetmeliği, lisansüstü yönetmeliğin değişiklik kaydı içermeyen 2019 metni, 4-bit nicemlenmiş LLM'in Türkçe zayıflıkları ve elle puanlama bir yazara aittir. Bu sistem resmî bir danışmanlık aracı değildir; kesin bilgi için yönetmeliğin güncel metni esas alınmalıdır.

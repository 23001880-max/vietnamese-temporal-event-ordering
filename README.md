# Sắp xếp sự kiện thời gian trong văn bản tiếng Việt khi che mất yếu tố thời gian

**Temporal Event Ordering under Temporal Masking (TEO-TM) for Vietnamese**

Đề tài nghiên cứu khoa học sinh viên – môn *Phương pháp nghiên cứu khoa học*,
Khoa Toán – Cơ – Tin học, Trường Đại học Khoa học Tự nhiên – ĐHQG Hà Nội, 2026.

| | |
|---|---|
| Giảng viên hướng dẫn | TS. Hà Mỹ Linh |
| Nhóm thực hiện (K68A3) | Phạm Hoàng Huy, Nguyễn Trần Phúc Châu, Phạm Dương Hoàng |

## Bài toán

Cho danh sách các sự kiện trong cuộc đời một nhân vật (lấy từ tiểu sử trên Wikipedia tiếng Việt), mô hình phải
khôi phục **thứ tự thời gian** của toàn bộ chuỗi sự kiện. Điểm khó là các mốc năm có thể bị che bằng `[MASK]`,
buộc mô hình suy luận từ ngữ nghĩa, quan hệ nhân quả và tri thức nền thay vì chỉ đọc con số.

Ba thiết lập thực nghiệm, mức độ che tăng dần:

| Thiết lập | Ý nghĩa |
|---|---|
| **AT** (Absolute Time) | Giữ nguyên mốc thời gian |
| **MT-1** | Che ngẫu nhiên mốc thời gian của 1 sự kiện trong chuỗi |
| **MT-full** | Che toàn bộ mốc thời gian |

## Dữ liệu

Bộ dữ liệu TEO-TM tiếng Việt được xây dựng tự động từ Wikipedia tiếng Việt (thư mục [`data/`](data)):

| File | Nội dung | Quy mô |
|---|---|---|
| `data_cleaned_final.csv` | Dữ liệu huấn luyện / xác thực, cột `Nhân vật`, `Năm`, `Sự kiện` | 57.798 sự kiện, 5.841 nhân vật |
| `data_230_people.csv` | Tập kiểm thử độc lập cho đánh giá chéo | 2.462 sự kiện, 250 nhân vật |

Pipeline thu thập và xử lý ([`data_pipeline/`](data_pipeline)), chạy theo thứ tự:

1. `data_downloading.py` – duyệt BFS các danh mục nhân vật trên Wikipedia tiếng Việt (qua MediaWiki API) để lấy URL nhân vật.
2. `data_processing.py` – chuẩn hoá danh sách URL từ `.txt` sang `.csv`.
3. `data_extracting.py` – trích xuất các câu sự kiện có mốc năm từ nội dung bài viết.
4. `data_filtering.py` – lọc nhiều lớp: xác thực là người thật qua Wikidata (P31 = Q5), độ dài câu, tách câu và gán nhãn từ loại bằng `underthesea`.
5. `data_merging.py` – hợp nhất các batch xử lý song song, loại trùng nhân vật.

## Phương pháp

**PhoBERT Pairwise Ranking + Borda Count** ([`phobert_pairwise/`](phobert_pairwise)):

- Mã hoá từng **cặp sự kiện** bằng `vinai/phobert-base-v2`, học xem sự kiện nào xảy ra trước bằng `MarginRankingLoss` (margin = 1.0).
- Huấn luyện: learning rate 3e-5, `ReduceLROnPlateau`, tối đa 20 epoch với early stopping (patience 3); chia train / validation 80/20 theo nhân vật (`random_state = 42`).
- Che năm bằng `[MASK]` theo từng thiết lập AT / MT-1 / MT-full, mỗi thiết lập một mô hình.
- Ghép kết quả các cặp thành thứ tự toàn chuỗi bằng biến thể **Borda Count** (cộng dồn logit thắng của mỗi sự kiện).
- `Training_models.ipynb`: huấn luyện; `Evalution.ipynb`: đánh giá chéo 3 mô hình × 3 thiết lập trên tập 250 nhân vật.

**Mô hình đối chứng – LLM zero-shot** ([`llm_baselines/`](llm_baselines)): DeepSeek-R1-Distill-Qwen-7B và
Qwen2.5-14B-Instruct (lượng tử hoá 4-bit), yêu cầu sinh trực tiếp thứ tự sự kiện.

## Kết quả

Chỉ số: Kendall Tau, Spearman's Rho, Exact Match (tỷ lệ nhân vật xếp đúng 100% chuỗi), độ chính xác cặp trên chuỗi
ngắn (5–10 sự kiện) / dài (11–15 sự kiện) và tỷ lệ ổn định Long / Short.

**Tập xác thực (in-domain), epoch tốt nhất**

| Mô hình | Kendall Tau | Spearman | EM |
|---|---|---|---|
| PhoBERT – AT | 0.8756 | 0.9332 | 27.29% |
| PhoBERT – MT-1 | 0.7848 | 0.8757 | 6.59% |
| PhoBERT – MT-full | 0.4796 | 0.5852 | 2.91% |

**So sánh với LLM zero-shot** (PhoBERT huấn luyện với MT-1, đánh giá trên tập 250 nhân vật)

| Mô hình | AT (Tau / Spearman) | MT-1 (Tau / Spearman) | MT-full (Tau / Spearman) |
|---|---|---|---|
| **PhoBERT Pairwise (MT-1)** | **0.8847 / 0.9474** | **0.8358 / 0.9189** | **0.5348 / 0.6485** |
| DeepSeek-R1-Distill-Qwen-7B | 0.6470 / 0.6754 | 0.2988 / 0.3262 | 0.2388 / 0.2664 |
| Qwen2.5-14B-Instruct | 0.5580 / 0.6299 | 0.4721 / 0.5505 | – |

Mô hình PhoBERT Pairwise vượt các LLM zero-shot ở mọi thiết lập và giữ tỷ lệ ổn định Long / Short gần 1.0, nghĩa là
không bị giảm chất lượng khi chuỗi sự kiện dài ra. Khôi phục chính xác toàn bộ chuỗi khi mất hết mốc thời gian vẫn là
thách thức mở. Số liệu chi tiết theo từng epoch, dự đoán và biểu đồ nằm trong [`results/`](results); phân tích đầy đủ
trong báo cáo.

## Cấu trúc thư mục

```
data/                 Bộ dữ liệu TEO-TM đã làm sạch
data_pipeline/        Thu thập và xử lý dữ liệu từ Wikipedia tiếng Việt
phobert_pairwise/     Huấn luyện và đánh giá PhoBERT Pairwise Ranking
llm_baselines/        DeepSeek / Qwen zero-shot
results/
  phobert_pairwise/   AT, MT-1, MT-full: chỉ số theo epoch, dự đoán, biểu đồ
  llm_zero_shot/      AT, MT-1, MT-full: chỉ số của DeepSeek và Qwen
docs/                 Báo cáo, slide, poster
  references/         Bài báo tham khảo
requirements.txt
```

## Chạy lại

- Pipeline dữ liệu chạy trên máy cá nhân: `pip install -r requirements.txt`, rồi chạy lần lượt các script trong
  `data_pipeline/` theo thứ tự ở mục Dữ liệu (cần Internet để gọi Wikipedia / Wikidata API).
- Các notebook trong `phobert_pairwise/` và `llm_baselines/` được chạy trên **Kaggle** (GPU T4), đọc dữ liệu từ
  `/kaggle/input/...`. Khi chạy nơi khác, sửa các đường dẫn này trỏ tới thư mục `data/`.

## Tài liệu

- [Báo cáo NCKH](docs/BaoCaoNCKH.pdf) · [Slide](docs/SlideBaoCaoNCKH.pdf) · [Poster](docs/PosterNCKH.pdf) ·
  [Báo cáo kèm mã nguồn](docs/Time_Ordering_Report.pdf)
- Tài liệu tham khảo kèm theo (ACL Anthology, CC BY 4.0):
  - Ballesteros et al. *Severing the Edge Between Before and After: Neural Architectures for Temporal Ordering of Events.* EMNLP 2020 – <https://aclanthology.org/2020.emnlp-main.436/>
  - Wang & Zhao. *TRAM: Benchmarking Temporal Reasoning for Large Language Models.* Findings of ACL 2024 – <https://aclanthology.org/2024.findings-acl.382/>

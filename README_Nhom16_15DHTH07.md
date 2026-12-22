# 15DHTH07 — Nhóm 16 | Hồ sơ học phần Học Máy

> Kho lưu trữ tổng hợp bài tập cá nhân, bài tập nhóm, đồ án giai đoạn 1 và đồ án cuối kỳ của Nhóm 16 — lớp 15DHTH07.

## Thông tin học phần

- **Trường:** Đại học Công Thương TP. Hồ Chí Minh (HUIT)
- **Lớp học phần:** `15DHTH07`
- **Học phần:** Học Máy
- **Nhóm:** `16`
- **Năm học / học kỳ:** [Bổ sung]
- **Giảng viên hướng dẫn:** [Bổ sung]

### Thành viên nhóm

| STT | Họ và tên | MSSV | Vai trò |
|---:|---|---|---|
| 1 | [Bổ sung] | [Bổ sung] | Nhóm trưởng |
| 2 | [Bổ sung] | [Bổ sung] | Thành viên |
| 3 | [Bổ sung] | [Bổ sung] | Thành viên |

---

## Giới thiệu

Repository lưu trữ các sản phẩm học tập của Nhóm 16 trong học phần Học Máy, bao gồm:

- **Bài tập cá nhân:** các tài liệu bài tập về K-Means, khai phá giỏ hàng, PCA, Sim-to-Real, Maximization Bias và Deep Reinforcement Learning.
- **Bài tập nhóm:** phân tích và xây dựng mô hình trên bộ dữ liệu `Satimage`.
- **Đồ án giai đoạn 1:** tài liệu báo cáo, kịch bản thuyết trình và video minh chứng cho đề tài `HR18`.
- **Đồ án cuối kỳ:** đồ án `DA02`, gồm mã nguồn xử lý dữ liệu, các thuật toán/mô hình học máy, thực nghiệm, kiểm thử và ứng dụng web.

---

## Cấu trúc kho lưu trữ

| Thư mục | Nội dung |
|---|---|
| `HocMay_BTCN_2001240519/` | Bộ tài liệu bài tập cá nhân gồm 6 chủ đề: K-Means chọn số cụm K; khai phá giỏ hàng; PCA và phương án thay thế; môi trường thực và mô phỏng Sim-to-Real; Maximization Bias; Deep RL từ DQN đến PPO. |
| `HocMay_BTN_Nhom16_15DHTH07/` | Bài tập nhóm với dữ liệu `Satimage`: báo cáo Word, mã nguồn Python/Notebook, dữ liệu ARFF, kết quả CSV và hình trực quan hóa. |
| `HocMay_GD1_Nhom16_15DHTH07/` | Đồ án giai đoạn 1 — đề tài `HR18`: báo cáo, kịch bản thuyết trình/quay video và video minh chứng. |
| `HocMay_DoAn_Nhom16_15DHTH07/` | Đồ án cuối kỳ `DA02`: báo cáo, mã nguồn, dữ liệu, mô hình, kết quả thực nghiệm, biểu đồ, kiểm thử và ứng dụng web FastAPI. |

### Chi tiết bài tập cá nhân

Thư mục bài tập cá nhân hiện có các tài liệu:

1. `01_KMeans_Chon_So_Cum_K.docx`
2. `02_KhaiPhaGioHang_Bim_Va_Bia.docx`
3. `03_PCA_KhoGiaiThich_Va_PhuongAnThayThe.docx`
4. `04_RL_MoiTruongThat_Va_MoPhong_SimToReal.docx`
5. `05_ThienLech_ChonCaiTotNhat_MaximizationBias.docx`
6. `06_DeepRL_Tu_DQN_Den_Nay_PPO.docx`

### Chi tiết bài tập nhóm — Satimage

Thư mục `HocMay_BTN_Nhom16_15DHTH07/` gồm:

- `Bao_Cao_BTN_Nhom16_15DHTH07.docx`: báo cáo bài tập nhóm.
- `ma_nguon/chay_bai_tap_nhom.py`: mã nguồn thực hiện bài tập.
- `ma_nguon/DoAnCuoiKy_N05_Satimage.ipynb`: Notebook thực nghiệm.
- `ma_nguon/satimage.arff`: bộ dữ liệu đầu vào.
- `ma_nguon/hinh_ve/`: hình ảnh trực quan hóa và đánh giá mô hình.
- `ma_nguon/ket_qua/`: các bảng kết quả dạng CSV/JSON.
- `ma_nguon/requirements.txt`: danh sách thư viện Python cần thiết.

### Chi tiết đồ án giai đoạn 1 — HR18

Thư mục `HocMay_GD1_Nhom16_15DHTH07/` gồm:

- `Bao_Cao_GD1_HR18_Nhom16_15DHTH07.docx`: báo cáo đồ án giai đoạn 1.
- `docs/Kich_Ban_Thuyet_Trinh_VA_Quay_Video_HR18.md`: kịch bản thuyết trình và quay video.
- `evidence/demo_du_phong_HR18_khong_tieng.mp4`: video minh chứng/demo dự phòng.

### Chi tiết đồ án cuối kỳ — DA02

Thư mục `HocMay_DoAn_Nhom16_15DHTH07/` được tổ chức thành các phần:

| Thư mục / tệp | Chức năng |
|---|---|
| `analysis/` | Mã nguồn khám phá dữ liệu và trực quan hóa. |
| `data/` | Dữ liệu đầu vào, nạp dữ liệu và tiền xử lý. |
| `models/` | Các mô hình và thuật toán học máy. |
| `experiments/` | Cấu hình và chương trình chạy thực nghiệm. |
| `results/` | Bảng kết quả, số liệu và hình ảnh thực nghiệm. |
| `tests/` | Các bài kiểm thử thuật toán và API ứng dụng. |
| `app/` | Ứng dụng web, API, giao diện tĩnh và các mô hình đã lưu. |
| `docs/` | Tài liệu và kịch bản thuyết trình/quay video. |
| `Bao_Cao_DA02_Nhom16_15DHTH07.docx` | Báo cáo đồ án cuối kỳ. |
| `Phan_Cong_DA02_Nhom16.xlsx` | Bảng phân công công việc. |
| `requirements.txt` | Danh sách thư viện cần cài đặt. |

---

## Công nghệ và công cụ

Các công nghệ/thư viện thể hiện trong mã nguồn và tệp cấu hình của repository:

- **Ngôn ngữ:** Python
- **Xử lý dữ liệu:** NumPy, Pandas, SciPy
- **Học máy:** Scikit-learn
- **Trực quan hóa:** Matplotlib
- **Ứng dụng web:** FastAPI
- **Kiểm thử:** pytest / các tệp kiểm thử Python
- **Môi trường thực nghiệm:** Jupyter Notebook

---

## Hướng dẫn chạy

### 1. Bài tập nhóm — Satimage

Mở Terminal tại thư mục `HocMay_BTN_Nhom16_15DHTH07/ma_nguon/`, sau đó thực hiện:

```bash
pip install -r requirements.txt
python chay_bai_tap_nhom.py
```

Hoặc mở Notebook `DoAnCuoiKy_N05_Satimage.ipynb` bằng Jupyter Notebook/JupyterLab để chạy từng phần.

### 2. Đồ án cuối kỳ — DA02

Mở Terminal tại thư mục `HocMay_DoAn_Nhom16_15DHTH07/`:

```bash
pip install -r requirements.txt
```

Chạy kiểm thử:

```bash
python -m pytest tests/
```

Khởi chạy ứng dụng web:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Sau khi chạy thành công, mở trình duyệt tại:

```text
http://127.0.0.1:8000
```

> Lưu ý: Các lệnh trên là hướng dẫn chạy dựa trên cấu trúc tệp và thành phần hiện có trong gói bài nộp. Nếu môi trường Python báo thiếu thư viện hoặc tên lệnh khác với cấu hình thực tế, hãy kiểm tra `requirements.txt` và hướng dẫn đi kèm trong từng thư mục dự án.

---

## Tài liệu và báo cáo

Các báo cáo Word, bảng phân công Excel, Notebook, kịch bản thuyết trình và dữ liệu thực nghiệm được lưu trực tiếp trong từng thư mục tương ứng. Vui lòng tham khảo các thư mục ở phần **Cấu trúc kho lưu trữ** để tìm đúng tài liệu.

---

## Thông tin

**Nhóm 16 — Lớp 15DHTH07**  
**Học phần:** Học Máy  
**Trường Đại học Công Thương TP. Hồ Chí Minh (HUIT)

# Fashion Style Classification Using ResNet-18 & SQLite

**Đồ án nhóm môn Máy học** — Khoa CNTT, Trường Đại học Nam Cần Thơ.  
**Nhóm thực hiện:** Lâm Chí Dĩnh, Lê Trương Huy, Nguyễn Chí Dũng.

## Tổng quan
- Fine-tune mô hình **ResNet-18** (PyTorch Transfer Learning) cho bài toán phân loại phong cách thời trang nhiều lớp.
- Áp dụng tiền xử lý chuẩn ImageNet và data augmentation (random rotation, horizontal flip).
- Tích hợp pipeline lưu lịch sử dự đoán, điểm tin cậy và thời gian vào cơ sở dữ liệu nhúng **SQLite** (ashion_predictions.db).

## Thành phần
- Baocao_Mayhoc_PhanLoaiThoiTrang_LamChiDinh.ipynb: Notebook huấn luyện, đánh giá và pipeline SQLite.
- ashion_predictions.db: CSDL SQLite mẫu lưu lịch sử dự đoán.

> *Lưu ý:* File trọng số esnet18_fashion_model.pth (~43MB) được bỏ qua trong .gitignore; có thể huấn luyện lại trực tiếp từ notebook.

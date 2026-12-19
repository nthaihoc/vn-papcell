<div align="center">

<img src="src/figures/vn-papcell.png" alt="Các mẫu ảnh đơn tế bào tế bào học cổ tử cung đại diện thuộc năm phân lớp Bethesda trong VN-PapCell">

<h1>🔬 VN-PapCell</h1>

<p>
  <strong>Bộ dữ liệu Ảnh Tế bào học Cổ tử cung Đơn tế bào Quy mô lớn tại Việt Nam</strong><br>
  <em>(Trước đây được công bố trên Kaggle dưới mã định danh <code>CC-VN2025</code>)</em>
</p>

<p>
  <a href="https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast"><img src="https://img.shields.io/badge/Kaggle-v2.0-0284C7?style=flat-square&logo=kaggle&logoColor=white&labelColor=1E293B" alt="Kaggle v2.0"></a>
  <a href="https://www.ncbi.nlm.nih.gov/books/NBK2670/"><img src="https://img.shields.io/badge/Bethesda-5%20Classes-0D9488?style=flat-square&logo=pubmed&logoColor=white&labelColor=1E293B" alt="Bethesda 5 Classes"></a>
  <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19"><img src="https://img.shields.io/badge/Springer-ICTA-2563EB?style=flat-square&logo=springer&logoColor=white&labelColor=1E293B" alt="Springer ICTA 2024"></a>
  <a href="https://iast.ictu.edu.vn/"><img src="https://img.shields.io/badge/IAST-ICTU-4F46E5?style=flat-square&logo=academia&logoColor=white&labelColor=1E293B" alt="IAST ICTU"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-475569?style=flat-square&logo=creativecommons&logoColor=white&labelColor=1E293B" alt="CC BY 4.0"></a>
</p>

<p align="center">
  🌐 <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Tiếng Việt</strong>
</p>

</div>

## Giới thiệu

**VN-PapCell** (ban đầu được công bố trên [Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast) với tên gọi `CC-VN2025`) là bộ dữ liệu hình ảnh y sinh mã nguồn mở gồm các ảnh tế bào học cổ tử cung đơn tế bào được thu thập tại Việt Nam. Bộ dữ liệu được xây dựng thông qua sự hợp tác giữa [Viện Khoa học và Công nghệ Ứng dụng](https://ictu.edu.vn/) (IAST) thuộc [Trường Đại học Công nghệ Thông tin và Truyền thông](https://ictu.edu.vn/) (ICTU) và Khoa Giải phẫu bệnh, **Bệnh viện A Thái Nguyên**, cung cấp nguồn dữ liệu được kiểm chứng lâm sàng phục vụ nghiên cứu Thị giác máy tính (Computer Vision) và Học sâu (Deep Learning) trong sàng lọc ung thư cổ tử cung tự động.

## Quy trình Thu thập Mẫu và Gán nhãn

Các mẫu bệnh phẩm tế bào học được thu thập trong quá trình khám sàng lọc phụ khoa định kỳ tại **Khoa Giải phẫu bệnh, Bệnh viện A Thái Nguyên**, Việt Nam, bằng phương pháp [xét nghiệm Papanicolaou (Pap smear)](https://en.wikipedia.org/wiki/Pap_test) truyền thống. Tế bào bong cổ tử cung được phết lên lam kính, cố định và nhuộm bằng kỹ thuật [nhuộm Papanicolaou](https://en.wikipedia.org/wiki/Papanicolaou_stain) nhằm làm nổi bật hình thái nhân và bào tương.

Các lam kính sau đó được số hóa dưới kính hiển vi quang học lâm sàng; từng tế bào vảy bất thường được khoanh cắt thủ công ở độ phân giải không gian gốc và được các bác sĩ chuyên khoa giải phẫu bệnh độc lập gán nhãn chẩn đoán tuân thủ nghiêm ngặt theo [Hệ thống phân loại Bethesda](https://en.wikipedia.org/wiki/Bethesda_system). Trước khi công bố rộng rãi, toàn bộ hình ảnh và siêu dữ liệu (metadata) đều được ẩn danh để loại bỏ hoàn toàn [Thông tin Định danh Cá nhân (PII)](https://en.wikipedia.org/wiki/Personally_identifiable_information) theo quy định đạo đức nghiên cứu y sinh tại Việt Nam.

## Tổng quan Dữ liệu và Phân chia Tập

### Lịch sử Phiên bản

| Phiên bản | Trạng thái | Tổng số ảnh | Mô tả |
| :--- | :--- | :---: | :--- |
| **`v2.0`** | **Bản phát hành công khai hiện tại** ([Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast)) | **22,434** | Phiên bản mở rộng, bổ sung thêm $\approx 6{,}789$ ảnh đơn tế bào được thu thập và gán nhãn theo cùng quy trình lâm sàng chuẩn hóa. |
| **`v1.0`** | Tập dữ liệu nghiên cứu sơ khởi (Lưu trữ) | 15,645 | Tập mẫu ban đầu được sử dụng trong các công bố năm 2024 ([Tran et al., 2024a](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19); [Tran et al., 2024b](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18)); đã được hợp nhất trực tiếp vào `v2.0` và không còn phân phối độc lập. |

### Phân bố các Lớp Chẩn đoán

Phiên bản `v2.0` hiện tại được chia sẵn bằng phương pháp [lấy mẫu ngẫu nhiên phân tầng (stratified random split)](https://scikit-learn.org/stable/modules/cross_validation.html#stratification) với hạt giống ngẫu nhiên cố định theo tỷ lệ **70% huấn luyện** ($15{,}704$ ảnh), **15% kiểm định** ($3{,}365$ ảnh) và **15% kiểm thử** ($3{,}365$ ảnh), bảo toàn nguyên vẹn tỷ lệ phân bố của cả năm nhóm tổn thương tế bào vảy theo [Hệ thống Bethesda](https://www.ncbi.nlm.nih.gov/books/NBK2670/) (liên quan đến tiến triển nhiễm [Virus HPV](https://www.who.int/news-room/fact-sheets/detail/human-papilloma-virus-and-cancer)):

| Nhãn lớp | Tên thuật ngữ chẩn đoán đầy đủ | Tổng số |
| :---: | :--- | :---: |
| **ASC-US** | Atypical Squamous Cells of Undetermined Significance *(Tế bào vảy không điển hình có ý nghĩa không xác định)* | 3,869 |
| **ASC-H** | Atypical Squamous Cells, Cannot Exclude HSIL *(Tế bào vảy không điển hình, không thể loại trừ tổn thương nội biểu mô vảy độ cao)* | 5,669 |
| **LSIL** | Low-Grade Squamous Intraepithelial Lesion *(Tổn thương nội biểu mô vảy độ thấp)* | 4,780 |
| **HSIL** | High-Grade Squamous Intraepithelial Lesion *(Tổn thương nội biểu mô vảy độ cao)* | 6,355 |
| **SCC** | Squamous Cell Carcinoma *(Ung thư biểu mô tế bào vảy)* | 1,761 |
| **Tổng cộng** | | **22,434** |

## Hướng dẫn Sử dụng

### Cài đặt Kaggle API

Cài đặt công cụ dòng lệnh chính thức của [Kaggle API](https://github.com/Kaggle/kaggle-api) thông qua `pip`:

```bash
pip install kaggle
```

### Cấu hình Khóa Xác thực API

1. Đăng nhập vào tài khoản Kaggle của bạn, truy cập **Settings $\rightarrow$ API $\rightarrow$ Create New Token**. Hệ thống sẽ tự động tải tệp `kaggle.json` về thư mục `Downloads`.
2. Tạo thư mục cấu hình `.kaggle` và di chuyển tệp `kaggle.json` vào đó bằng các câu lệnh tương ứng với hệ điều hành của bạn:

   - **Linux / macOS (Bash / Zsh):**

   ```bash
   mkdir -p ~/.kaggle
   mv ~/Downloads/kaggle.json ~/.kaggle/
   chmod 600 ~/.kaggle/kaggle.json
   ```

   - **Windows (PowerShell):**

   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.kaggle"
   Move-Item -Path "$env:USERPROFILE\Downloads\kaggle.json" -Destination "$env:USERPROFILE\.kaggle\kaggle.json" -Force
   ```

### Tải xuống và Giải nén Bộ dữ liệu

Chạy câu lệnh dưới đây để tải `VN-PapCell v2.0` từ [Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast) và tự động giải nén vào thư mục `data/vn-papcell`:

```bash
kaggle datasets download -d nguyenthaihoc/datasets-iast -p data/vn-papcell --unzip
```

### Cấu trúc Thư mục sau khi Giải nén

Sau khi giải nén hoàn tất, thư mục `data/vn-papcell/` có cấu trúc cây phân tầng đầy đủ như sau:

```text
data/vn-papcell/
├── train/              
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── dev/                 
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── test/ 
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── metadata.csv
└── metadata.json
```

## Các Nghiên cứu Liên quan

Do phiên bản `v1.0` đã được hợp nhất trực tiếp vào `v2.0`, các kết quả thực nghiệm dưới đây đóng vai trò là mốc tham chiếu lịch sử trên tập dữ liệu sơ khởi $15{,}645$ ảnh, không dùng để so sánh trực tiếp trên tập kiểm thử `test` của phiên bản `v2.0`.

### Học Tổ hợp (Ensemble Learning) theo Kích thước Ảnh Đầu vào

Trong công bố [Tran et al. (2024a)](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19), sáu kiến trúc mạng tiền huấn luyện trên ImageNet (MobileNetV2, InceptionV3, InceptionResNetV2, VGG16, ResNet101 và Xception) cùng bảy phương pháp tổng hợp dự đoán xếp chồng (Majority Voting, Fuzzy Distance, KNN, Naive Bayes, Decision Tree, SVM và Logistic Regression) đã được đánh giá trên tập `v1.0` (tỷ lệ chia $80/10/10$) ở các độ phân giải đầu vào $128 \times 128$, $224 \times 224$ và $256 \times 256$.

<div align="center">

<img src="src/figures/model-per-inputsize.png" alt="Kết quả các mô hình đơn lẻ trên v1.0" width="80%"><br>
<sub><b>Hình 1:</b> Hiệu năng phân loại của từng mô hình đơn lẻ trên tập <code>v1.0</code> theo các kích thước đầu vào (Nguồn: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19">Tran et al., 2024a</a>).</sub>

<br>

<img src="src/figures/ensemble-per-inputsize.png" alt="Kết quả học tổ hợp trên v1.0" width="80%"><br>
<sub><b>Hình 2:</b> Hiệu năng của các chiến lược học tổ hợp xếp chồng (stacking ensemble) trên tập <code>v1.0</code> (Nguồn: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19">Tran et al., 2024a</a>).</sub>

</div>

### Học Chuyển giao và Chiến lược Tinh chỉnh (Fine-Tuning)

Trong công bố [Tran et al. (2024b)](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18), phương pháp trích xuất đặc trưng đóng băng và tinh chỉnh toàn bộ mạng với hai lớp kết nối đầy đủ (fully connected) đã được khảo sát đối chứng trên tập `v1.0` qua các kiến trúc VGG19, InceptionV3, ResNet101, DenseNet201, ViT và FasterViT.

<div align="center">

<img src="src/figures/finetune-2fullyconnected.png" alt="Tinh chỉnh với 2 lớp kết nối đầy đủ trên v1.0" width="80%"><br>
<sub><b>Hình 3:</b> Kiến trúc tinh chỉnh với hai lớp kết nối đầy đủ trên tập <code>v1.0</code> (Nguồn: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18">Tran et al., 2024b</a>).</sub>

</div>

## Lời cảm ơn

Nghiên cứu này được tài trợ bởi **Đề tài mã số ĐT/YD/08/2021** thực hiện tại **Khoa Giải phẫu bệnh, Bệnh viện A Thái Nguyên**, Việt Nam. Nhóm tác giả trân trọng cảm ơn đội ngũ bác sĩ giải phẫu bệnh và kỹ thuật viên xét nghiệm tại Bệnh viện A Thái Nguyên đã hỗ trợ chuẩn bị tiêu bản và gán nhãn theo chuẩn Bethesda, cùng nhóm nghiên cứu tại [IAST](https://ictu.edu.vn/), [ICTU](https://ictu.edu.vn/) đã tham gia chuẩn hóa dữ liệu và kiểm thử thực nghiệm.

Nếu bạn thấy bộ dữ liệu **VN-PapCell** hữu ích cho nghiên cứu của mình, hãy tặng cho kho lưu trữ này một **Star ⭐** để lan tỏa tài nguyên tới cộng đồng nghiên cứu hình ảnh y sinh mã nguồn mở!

## Giấy phép

Bộ dữ liệu **VN-PapCell** và các tài liệu đi kèm được phát hành theo [Giấy phép Quốc tế Creative Commons Ghi công 4.0](LICENSE) (CC BY 4.0).

## Trích dẫn

Nếu bạn sử dụng **VN-PapCell** trong nghiên cứu hoặc các công bố khoa học của mình, vui lòng trích dẫn hai bài báo nền tảng của chúng tôi:

```bibtex
@inproceedings{tran2024ensemble_cervical,
  author    = {Tran, Van-Khanh and Nguyen, Thai-Hoc and Dinh, Xuan-Lam and Nghiem, Chi-Cuong},
  title     = {A Study on Ensemble Learning for Cervical Cytology Classification},
  booktitle = {Advances in Information and Communication Technology (ICTA 2024)},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2024},
  pages     = {178--186},
  doi       = {10.1007/978-3-031-80943-9_19}
}

@inproceedings{tran2024transfer,
  author    = {Tran, Van-Khanh and Do, Duy-Thanh and Dinh, Xuan-Lam and Nghiem, Chi-Cuong},
  title     = {Transfer Learning for Cervical Cancer Multi-Class Classification},
  booktitle = {Advances in Information and Communication Technology (ICTA 2024)},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2024},
  pages     = {169--177},
  doi       = {10.1007/978-3-031-80943-9_18}
}
```
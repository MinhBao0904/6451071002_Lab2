# 6451071002_Lab2 ? Khai ph? d? li?u

B?i th?c h?nh LAB2 c?a ??ng Minh B?o (6451071002). Notebook v? bi?u ?? ?? c? k?t qu? ch?y. C?c t?p ngu?n trong `dataset/` ???c gi? nguy?n.

## C?i ??t

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter lab
```

M? Jupyter t? th? m?c g?c c?a d? ?n ?? c?c ???ng d?n t??ng ??i t?i `dataset/` ho?t ??ng. M?i notebook t? n?p d? li?u v? ch?y ??c l?p. Bi?u ?? ???c l?u trong th? m?c `outputs/`.

## Notebook

- `6451071002_LAB2_Bai2_Cau1.ipynb`
- `6451071002_LAB2_Bai2_Cau10.ipynb`
- `6451071002_LAB2_Bai2_Cau2.ipynb`
- `6451071002_LAB2_Bai2_Cau3.ipynb`
- `6451071002_LAB2_Bai2_Cau4.ipynb`
- `6451071002_LAB2_Bai2_Cau5.ipynb`
- `6451071002_LAB2_Bai2_Cau6.ipynb`
- `6451071002_LAB2_Bai2_Cau7.ipynb`
- `6451071002_LAB2_Bai2_Cau8.ipynb`
- `6451071002_LAB2_Bai2_Cau9.ipynb`
- `6451071002_LAB2_Bai2_Trang32.ipynb`
- `6451071002_LAB2_Bai4_Cau10.ipynb`
- `6451071002_LAB2_Bai4_Cau3.ipynb`
- `6451071002_LAB2_Bai4_Cau4.ipynb`
- `6451071002_LAB2_Bai4_Cau5.ipynb`
- `6451071002_LAB2_Bai4_Cau6.ipynb`
- `6451071002_LAB2_Bai4_Cau7.ipynb`
- `6451071002_LAB2_Bai4_Cau8.ipynb`
- `6451071002_LAB2_Bai4_Cau9.ipynb`
- `6451071002_LAB2_Bai5_Cau10.ipynb`
- `6451071002_LAB2_Bai5_Cau3.ipynb`
- `6451071002_LAB2_Bai5_Cau4.ipynb`
- `6451071002_LAB2_Bai5_Cau5.ipynb`
- `6451071002_LAB2_Bai5_Cau6.ipynb`
- `6451071002_LAB2_Bai5_Cau7.ipynb`
- `6451071002_LAB2_Bai5_Cau8.ipynb`
- `6451071002_LAB2_Bai5_Cau9.ipynb`
- `6451071002_LAB2_Bai5_CauA.ipynb`
- `6451071002_LAB2_Bai6_Cau10.ipynb`
- `6451071002_LAB2_Bai6_Cau4.ipynb`
- `6451071002_LAB2_Bai6_Cau5.ipynb`
- `6451071002_LAB2_Bai6_Cau6.ipynb`
- `6451071002_LAB2_Bai6_Cau7.ipynb`
- `6451071002_LAB2_Bai6_Cau8.ipynb`
- `6451071002_LAB2_Bai6_Cau9.ipynb`
- `6451071002_LAB2_Bai7.ipynb`

## Ghi ch? th?c hi?n

- Adult Income d?ng c?c t?p c? ti?u ?? c?t; b? h?ng c? `?`, b? `fnlwgt` kh?i train v? kh?i ph?c ranh gi?i train/test g?c sau khi one-hot encode. Ch? s? nh? ph?n b?o cho l?p `>50K`.
- Wine Quality ??c d?u ph?y theo ??ng t?p trong workspace, gi? `quality` l? nh?n ph?n lo?i nhi?u l?p. Heart d?ng 70/30, random state 42, stratify theo nh?n v? t?n c?t theo PDF. Mushroom gi? `class` ngo?i feature.
- B?i nhi?u l?p d?ng weighted Precision/Recall/F1; digits b?o macro. C?y ???c hu?n luy?n ??y ??, h?nh c?y hi?n th? ??n ?? s?u 3 ?? gi? ch? ??c ???c.
- B?i digits d?ng sklearn `load_digits` v?i ?nh 8?8 v? x? l? hai ?nh ?? b?i b?ng crop theo n?t b?t ??, grayscale v? threshold 110 tr??c khi resize v? 8?8. K?t qu? in ra l? d? ?o?n th?c t? c?a m? h?nh.
- B?i F-measure tr?nh b?y macro F1 v? weighted F1. V?i v? d? r?i ro t?n d?ng, ph?n di?n gi?i v? confusion matrix trong PDF kh?ng kh?p nhau; notebook ghi r? d?ng chu?i d? ?o?n trong ph?n di?n gi?i ?? t?nh l?i ch? s?.

## Ho?n t?t n?p b?i

D?n m? ngu?n t? t?ng notebook v?o ??ng m?c trong file Word m?u. Ch?p ?nh k?t qu? tr?c ti?p tr?n m?y t?nh theo y?u c?u c?a m?u (c? taskbar v? ng?y gi?), r?i th?m link repository GitHub public sau khi b?n t?o/push repository `6451071002_Lab2`.

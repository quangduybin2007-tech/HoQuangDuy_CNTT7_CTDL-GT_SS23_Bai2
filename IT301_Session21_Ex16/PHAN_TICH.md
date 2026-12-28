# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

> Tài liệu tham khảo có hỗ trợ AI. Đề quy định AI-0, vì vậy người học cần tự triển khai, kiểm tra và tự trình bày bài nộp.

## 1. Input / Output

rooms và extras là hai list[int] chứa số tiền tính bằng nghìn đồng. invoice là số nguyên cần đối soát. Gọi n = len(rooms), m = len(extras). Chỉ số bắt đầu từ 0; i thuộc rooms, j thuộc extras. Hai chỉ số bằng nhau vẫn hợp lệ vì thuộc hai sổ khác nhau. Các hàm không thay đổi list đầu vào.

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `match_brute` | rooms, extras, invoice | (i, j) đầu tiên theo thứ tự duyệt i rồi j, tổng bằng invoice | Một hoặc hai sổ rỗng, không có cặp: None. Khoản bằng nhau ở hai sổ: vẫn có thể ghép. Không yêu cầu sổ xếp. |
| `match_two_pointers` | Hai list đã xếp tăng dần, invoice | ((i, j), steps), steps là số lần tính tổng | Sổ rỗng: (None, 0). Sổ dài khác nhau: điều kiện kiểm tra riêng. Không khớp: (None, steps). Nhiều cặp đúng: trả cặp gặp đầu tiên theo hai con trỏ. Sổ chưa xếp có thể cho kết luận sai. |
| `match_hash` | Hai list, invoice, không cần xếp | (i, j), i đầu tiên có khoản bù thích hợp, j là vị trí đầu tiên của khoản đó | Rỗng hoặc không khớp: None. Phụ thu trùng: giữ j đầu tiên bằng setdefault. Không ghép hai khoản trong cùng sổ. |
| `match_line` | Hai list đã xếp, invoice | Chuỗi Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước | Không có cặp: Hóa đơn ...: không khớp, ... bước; sổ rỗng: 0 bước. Dùng đúng số bước của hai con trỏ. |

Các trường hợp nhiều cặp đúng phải kiểm tra ràng buộc 0 <= i < n, 0 <= j < m và rooms[i] + extras[j] == invoice. Không yêu cầu ba thuật toán trả cùng vị trí.

## 2. Ba giải pháp (ý tưởng, các bước)

### 2.1. Vét cạn — match_brute

Ý tưởng: thử mỗi khoản tiền phòng với tất cả khoản phụ thu, trả ngay khi tìm thấy một cặp đúng.

- B1: Duyệt từng i trong rooms, từ đầu tới cuối.
- B2: Với mỗi i, duyệt từng j trong extras, từ đầu tới cuối.
- B3: Nếu rooms[i] + extras[j] == invoice, trả (i, j).
- B4: Nếu hết mọi cặp mà chưa thấy, trả None.

Thứ tự duyệt bảo đảm trả cặp đầu tiên theo i, sau đó theo j. Cách này không cần xếp dữ liệu, dễ đối chiếu nhưng chậm khi sổ lớn.

```text
for i, room in enumerate(rooms):
    for j, extra in enumerate(extras):
        if room + extra == invoice:
            return i, j
return None
```

### 2.2. Hai con trỏ — match_two_pointers

Ý tưởng: dùng phần tử nhỏ nhất còn lại của rooms và phần tử lớn nhất còn lại của extras để loại một khoản sai ở mỗi bước.

- B1: i = 0, j = m - 1, steps = 0.
- B2: Nếu i >= n hoặc j < 0 thì trả (None, steps).
- B3: Tính total = rooms[i] + extras[j], tăng steps 1.
- B4: Nếu total == invoice thì trả ((i, j), steps).
- B5: Nếu total < invoice thì i += 1; ngược lại j -= 1.
- B6: Quay lại B2.

Hai con trỏ không đi trên cùng list, vì vậy không dùng điều kiện i < j. Trường hợp [400] và [400] cho phép i = j = 0.

Bất biến: nếu chưa tìm thấy cặp và còn cặp hợp lệ, có ít nhất một cặp hợp lệ nằm trong các khoản rooms[i:n] và extras[0:j+1]. Mỗi bước loại một khoản không thể góp vào cặp trong phần còn lại. Nếu một sổ rỗng ngay từ đầu, vòng lặp không chạy.

### 2.3. Bảng băm — match_hash

Ý tưởng: với khoản phòng room, khoản phụ thu cần tìm bằng invoice - room. Tra cứu giá trị này bằng dict thay vì duyệt toàn bộ extras.

- B1: Tạo dict positions = {}.
- B2: Duyệt extras từ đầu; dùng positions.setdefault(extra, j) để chỉ ghi vị trí xuất hiện đầu tiên của mỗi số tiền.
- B3: Duyệt rooms từ đầu, tính needed = invoice - room.
- B4: Nếu needed có trong positions, trả (i, positions[needed]).
- B5: Nếu hết rooms mà không có, trả None.

Ví dụ extras = [200, 50, 200], dict giữ 200 → 0 và 50 → 1. Khoản 200 thứ hai không ghi đè vị trí 0. Với room = 300 và invoice = 500, needed = 200, lấy đúng j = 0. Không cần xếp hai sổ, không sửa chúng.

## 3. Lưu đồ và chạy tay hai con trỏ (hóa đơn 1080, 900)

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["i = 0; j = m - 1; steps = 0"]
    B --> C{"i < n và j >= 0?"}
    C -- Không --> D["Trả None, steps"]
    C -- Có --> E["total = rooms[i] + extras[j]; steps += 1"]
    E --> F{"total == invoice?"}
    F -- Có --> G["Trả (i, j), steps"]
    F -- Không --> H{"total < invoice?"}
    H -- Có --> I["i += 1"]
    H -- Không --> J["j -= 1"]
    I --> C
    J --> C
    G --> K([Kết thúc])
    D --> K
```

Sổ mẫu:

```text
Chỉ số i:     0    1    2    3    4     5
rooms:       300  450  450  700  900  1200

Chỉ số j:     0    1    2    3    4
extras:       50  120  200  380  500
```

### Hóa đơn 1080

| Bước | i | j | rooms[i] + extras[j] | So với hóa đơn | Dịch |
|---:|---:|---:|---|---|---|
| 1 | 0 | 4 | 300 + 500 = 800 | < 1080 | i = 1 |
| 2 | 1 | 4 | 450 + 500 = 950 | < 1080 | i = 2 |
| 3 | 2 | 4 | 450 + 500 = 950 | < 1080 | i = 3 |
| 4 | 3 | 4 | 700 + 500 = 1200 | > 1080 | j = 3 |
| 5 | 3 | 3 | 700 + 380 = 1080 | = 1080 | Trả ((3, 3), 5) |

### Hóa đơn 900

| Bước | i | j | rooms[i] + extras[j] | So với hóa đơn | Dịch |
|---:|---:|---:|---|---|---|
| 1 | 0 | 4 | 300 + 500 = 800 | < 900 | i = 1 |
| 2 | 1 | 4 | 450 + 500 = 950 | > 900 | j = 3 |
| 3 | 1 | 3 | 450 + 380 = 830 | < 900 | i = 2 |
| 4 | 2 | 3 | 450 + 380 = 830 | < 900 | i = 3 |
| 5 | 3 | 3 | 700 + 380 = 1080 | > 900 | j = 2 |
| 6 | 3 | 2 | 700 + 200 = 900 | = 900 | Trả ((3, 2), 6) |

## 4. Vì sao bỏ được một khoản; vì sao j đi từ cuối

Vì hai sổ đã xếp tăng dần, trong đoạn chưa loại:

- rooms[i] là khoản tiền phòng nhỏ nhất còn lại.
- extras[j] là khoản phụ thu lớn nhất còn lại.

Nếu total < invoice: ngay cả ghép rooms[i] với extras[j] lớn nhất vẫn thiếu. Mọi phụ thu extras[k] với k <= j đều <= extras[j]. Do đó không thể dùng rooms[i] với khoản phụ thu còn lại nào để đạt hóa đơn. Bỏ rooms[i] bằng i += 1.

Nếu total > invoice: ngay cả ghép extras[j] với rooms[i] nhỏ nhất vẫn vượt. Mọi khoản phòng rooms[k] với k >= i đều >= rooms[i]. Do đó không thể dùng extras[j] với khoản phòng còn lại nào để đạt hóa đơn. Bỏ extras[j] bằng j -= 1.

Hai lập luận trên chỉ đúng nếu dữ liệu đã xếp và j bắt đầu từ cuối. Ví dụ sổ chưa xếp rooms = [900, 300, 700], extras = [500, 50, 380], hóa đơn 1080: hai con trỏ trả (None, 4) dù có cặp (2, 2). Bảng băm và vét cạn tìm được.

### Nếu cho cả i và j bắt đầu từ đầu

Thử nguyên quy tắc hai con trỏ trên dữ liệu mẫu với invoice = 1080 nhưng sai ở chỗ j = 0:

| Bước | i | j | Tổng | Hành động |
|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 350 | i = 1 |
| 2 | 1 | 0 | 500 | i = 2 |
| 3 | 2 | 0 | 500 | i = 3 |
| 4 | 3 | 0 | 750 | i = 4 |
| 5 | 4 | 0 | 950 | i = 5 |
| 6 | 5 | 0 | 1250 | j = -1, dừng |

Kết luận sai: không khớp, vì chưa bao giờ xét phụ thu 380. Tại bước 4 đã loại khoản 700 mặc dù 700 + 380 = 1080. Lý do là extras[0] = 50 không phải khoản phụ thu lớn nhất; tổng nhỏ tại j = 0 không chứng minh khoản phòng hiện tại không có cặp đúng.

### Giới hạn số bước

Khi n,m > 0, mỗi lần chưa tìm thấy làm i tăng hoặc j giảm đúng 1; số bước tối đa n + m - 1. Nếu một sổ rỗng, 0 bước. Vì thế luôn thỏa giới hạn n + m đề yêu cầu. Khi hai sổ có cùng độ dài 200.000, tối đa 399.999 lần tính tổng thay vì 40 tỷ cặp vét cạn.

## 5. Bảng so sánh

n = số khoản phòng, m = số khoản phụ thu, u = số giá phụ thu phân biệt (u <= m).

| Tiêu chí | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|
| Thời gian | O(nm) với n,m > 0 | O(n+m), có thể dừng sớm | O(n+m) trung bình với thao tác dict O(1) trung bình |
| Bộ nhớ phụ | O(1) | O(1) | O(u), xấu nhất O(m) |
| Điều kiện dữ liệu | Không cần xếp | Cả hai sổ phải xếp tăng dần | Không cần xếp |
| Số bước thực tế trên kịch bản 1080/500/900/2000/100 | 19/3/18/30/30 | 5/3/6/6/5 | 9/6/9/11/11 |
| Phù hợp 200.000 khoản/sổ | Không, có thể xét 40.000.000.000 cặp | Rất phù hợp: nhanh, không dùng thêm bảng | Phù hợp: tra nhanh nhưng dùng thêm từ điển |

Số bước vét cạn ở bảng là số phép tính tổng: nếu tìm thấy (i, j), đếm i*m + j + 1, nếu không có đếm n*m. Hai con trỏ lấy đúng steps trả về. Với bảng băm, bước là một lượt xử lý khoản (tạo bảng m lượt và số lượt tra cứu phòng cho đến khi dừng), không phải phép tính tổng: nếu tìm thấy i thì m + i + 1, nếu không có thì m + n. Các số liệu bước suy ra từ kết quả thực tế và đúng cấu trúc vòng lặp của các hàm; đơn vị của bảng băm khác hai cách còn lại, nên không so như cùng một phép toán.

### Lựa chọn và lý do

- Hai sổ đã xếp: chọn hai con trỏ vì O(n+m) thời gian, chỉ O(1) bộ nhớ phụ, không xếp lại.
- Hai sổ chưa xếp: chọn bảng băm vì xử lý trực tiếp trong O(n+m) trung bình, không cần xếp hoặc làm thay đổi list.
- Giữ vét cạn làm bản đối chiếu dễ kiểm chứng trên dữ liệu nhỏ (đặc biệt test ngẫu nhiên). Không chạy vét cạn trên trường hợp xấu nhất của sổ 200.000 khoản.

## 6. Bộ dữ liệu thử

R = [300, 450, 450, 700, 900, 1200]; E = [50, 120, 200, 380, 500]. Bảng ghi chính xác giá trị trả về của các hàm. Cột mong đợi xác định bằng tính tổng hoặc kiểm tra tính chẵn lẻ, đồng thời chỉ rõ trường hợp có nhiều cặp.

| Đầu vào | Mong đợi (tính tay) | Vét cạn (chạy thật) | Hai con trỏ (chạy thật) | Bảng băm (chạy thật) |
|---|---|---|---|---|
| R, E, 1080 | Cặp (3,3), 700+380; 5 bước hai con trỏ | (3,3) | ((3,3),5) | (3,3) |
| R, E, 500 | Cặp (0,2), 300+200; 3 bước | (0,2) | ((0,2),3) | (0,2) |
| R, E, 900 | Cặp (3,2), 700+200; 6 bước | (3,2) | ((3,2),6) | (3,2) |
| R, E, 2000 | Không khớp: giá lớn nhất 1200+500=1700; 6 bước | None | (None,6) | None |
| R, E, 100 | Không khớp: giá nhỏ nhất 300+50=350; 5 bước | None | (None,5) | None |
| [], E, 500 | Không khớp, 0 bước | None | (None,0) | None |
| R, [], 500 | Không khớp, 0 bước | None | (None,0) | None |
| [400], [400], 800 | (0,0), 1 bước | (0,0) | ((0,0),1) | (0,0) |
| [400,400], [100], 800 | Không khớp; không ghép trong cùng sổ; 2 bước | None | (None,2) | None |
| [100], [1,2,3,4,5,6,7,8,9], 105 | (0,4), 5 bước | (0,4) | ((0,4),5) | (0,4) |
| [300], [200,200], 500 | Cặp (0,0) hoặc (0,1) đều đúng; bảng băm phải lấy j=0 | (0,0) | ((0,1),1) | (0,0) |
| [900,300,700], [500,50,380], 1080 | Có cặp (2,2), hai con trỏ không bảo đảm đúng vì chưa xếp | (2,2) | (None,4) (ngoài tiền điều kiện) | (2,2) |
| [900,300,700], [200,50,200], 500 | Cặp (1,0) hoặc (1,2); bảng băm phải lấy j=0 | (1,0) | (None,3) (ngoài tiền điều kiện) | (1,0) |
| A=range(0,400000,2), B=range(1,400001,2) chuyển thành list, invoice=1 | Cặp (0,0) vì 0+1=1, hai con trỏ giảm j qua 200.000 phần tử | (0,0) | ((0,0),200000) | (0,0) |

### Đo dữ liệu lớn

Python 3.12.16, máy thực thi x86_64. Dùng hai list A và B ở dòng cuối bảng, mỗi list có 200.000 khoản. Đo mỗi hàm một lần bằng timeit.default_timer, không tính khâu tạo dữ liệu.

| Hóa đơn | Vét cạn (giây) | Hai con trỏ (giây) | Bảng băm (giây) | Kết quả |
|---:|---:|---:|---:|---|
| 1 | 0,00000285 | 0,02447 | 0,03031 | Cả ba tìm (0,0); hai con trỏ 200.000 bước |
| 10 | Không chạy vét cạn | 0,02389 | 0,03966 | Không khớp, vì số chẵn + số lẻ luôn lẻ; hai con trỏ 200.005 bước |
| 799997 | Không chạy vét cạn | 0,02715 | 0,03296 | Cặp (199999,199999), hai con trỏ 200.000 bước |

Không chạy vét cạn ở hai dòng cuối vì có thể phải thử tới 40 tỷ cặp. Dòng invoice = 1 kiểm chứng cả ba hàm trên dữ liệu lớn nhưng vét cạn gặp ngay cặp đầu nên số đo này không đại diện cho hiệu năng xấu nhất. Cả hai thuật toán nhanh đều hoàn thành dưới 2 giây. Số đo phụ thuộc máy.

## 7. Kiểm tra kịch bản

```text
Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước
Hóa đơn 500: tiền phòng 300 + phụ thu 200, 3 bước
Hóa đơn 900: tiền phòng 700 + phụ thu 200, 6 bước
Hóa đơn 2000: không khớp, 6 bước
Hóa đơn 100: không khớp, 5 bước
(3, 2) (3, 2)
Hóa đơn 800: tiền phòng 400 + phụ thu 400, 1 bước | Hóa đơn 500: không khớp, 0 bước | Hóa đơn 500: không khớp, 0 bước
```

Chạy python -m pytest -q với test_doi_soat_hai_so.py gốc: 7 passed, 1 warning in 0.16s. Cảnh báo deprecation xuất phát từ plugin anyio của môi trường pytest, không phải lỗi bài làm.

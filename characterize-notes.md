# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Lê Phương Linh
- Lớp: PTIT_CNTT1

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, tối thiểu 3 kg, làm tròn lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ` | Khớp |
| Giặt sấy dưới 3 kg tính tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:1.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `45000 Giặt sấy 3 kg x 15.000đ = 45.000đ` | Khớp |
| Giặt ủi 25.000đ/kg, tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt ủi 3 kg x 25.000đ = 75.000đ` | Khớp |
| Ủi 12.000đ/kg, tối thiểu 2 kg, gấp +30% | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:3,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `47000 Ủi 3 kg x 12.000đ, gấp +30% = 47.000đ` | Khớp |
| Giặt khô 60.000đ/món | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `120000 Giặt khô 2 món x 60.000đ = 120.000đ` | Khớp |
| Thành viên giảm 10% cho đơn từ 5 kg (thử đúng 5 kg) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt sấy 5 kg x 15.000đ = 75.000đ` (không giảm 10% vì mã dùng `k > 5`) | Chỗ lạ |
| Thành viên trên 5 kg (5,5 kg) và làm tròn nghìn gần nhất | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5.5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `74000 Giặt sấy 5,5 kg x 15.000đ, thành viên -10% = 74.000đ` | Khớp |
| Dịch vụ không có trong bảng giá | `node -e "const p=require('./src/pricing'); const d={service:'unknown',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `-1 Dịch vụ không rõ: unknown` | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 6 test (đều có `assert`, pass 6/6 trên mã cũ).
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: Thành viên đúng 5 kg không được giảm 10% (mã dùng `k > 5` thay vì `k >= 5` như README) trong test `bao quanh: thành viên đúng 5 kg không được giảm 10% (chỗ lạ, ghi lại, chưa sửa)`; dịch vụ không rõ trả `-1` và `'Dịch vụ không rõ: unknown'` trong test `bao quanh: dịch vụ không rõ trả -1 và thông báo lỗi (chỗ lạ, ghi lại, chưa sửa)`.
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): Bắt được 3/3 bản sai (`broken_1_member_from_5.js` đỏ 1/6, `broken_2_round_up.js` đỏ 1/6, `broken_3_iron_rush_50.js` đỏ 1/6).

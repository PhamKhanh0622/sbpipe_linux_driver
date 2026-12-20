# sbpipe

Character device driver Linux hoạt động như pipe (hai thiết bị `/dev/sbpipe0`, `/dev/sbpipe1`,
ring buffer, mutex, wait queue, `O_NONBLOCK`, `poll`). Bài tập lớn cuối học phần
Lập trình điều khiển thiết bị, HK I 2026–2027.

## Nền tảng

Ubuntu 26.04 (VirtualBox), x86-64, Linux 7.0, 4 CPU.

## Cấu trúc

- `src/sbpipe.c`, `src/Makefile`: driver
- `Makefile`: build module (`make`, `make bug-nolock`, `make bug-sleep`, `make clean`)
- `tests/`: bộ test C (pthreads) và script chạy test
- `tests/run_all.sh`: script chạy toàn bộ bộ test
- `negative/run_negative.sh`: chạy bộ test trên bản driver cố ý lỗi

## Yêu cầu

```bash
sudo apt install build-essential linux-headers-$(uname -r) git
```

## Biên dịch

```bash
make
```

Tạo `src/sbpipe.ko`, build với `W=1`, không có warning.

## Nạp và thử thủ công

```bash
sudo insmod src/sbpipe.ko               # capacity mặc định 4096 (tham số: 64..1048576)
sudo insmod src/sbpipe.ko capacity=256  # hoặc đặt capacity
ls -l /dev/sbpipe*
sudo chmod 666 /dev/sbpipe0 /dev/sbpipe1
printf hello > /dev/sbpipe0 && cat /dev/sbpipe0
sudo rmmod sbpipe
```

## Chạy bộ test

Chạy bằng root, sau khi đã `make`, và khi module chưa được nạp tay:

```bash
sudo bash tests/run_all.sh
echo $?        # 0 khi tất cả đạt
```

Script tự nạp/gỡ module, chạy ba mức capacity (4096, 256, 64), chạy stress test
(4 luồng ghi, 4 luồng đọc, 60 giây ở capacity 4096), kiểm tra `rmmod` khi còn file mở
và quét `dmesg` tìm oops/BUG/WARNING. Log lưu trong `logs/`.

Tùy chọn: `-s <giây>` đặt thời gian stress, `-c "<danh sách capacity>"`, `-o <tên thư mục log>`.

## Bản driver cố ý lỗi

```bash
sudo bash negative/run_negative.sh
```

Build hai bản lỗi (`BUG_NOLOCK`, `BUG_SLEEP_IN_LOCK`) và chạy bộ test; kết quả mong đợi là có test thất bại.
Nên chụp snapshot máy ảo trước khi chạy.

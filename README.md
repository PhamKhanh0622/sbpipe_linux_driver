# sbpipe

Character device driver Linux hoạt động như pipe: nhiều tiến trình ghi/đọc đồng thời
mà không byte nào bị mất, đọc hai lần hoặc trộn lẫn. Bài tập lớn cuối học phần
*Lập trình điều khiển thiết bị* (ĐHQGHN – Trường ĐH Công nghệ, HK I 2026–2027).

Phát triển từ driver `simplebuf` của Lab 4/5.

## Tính năng

- Hai thiết bị `/dev/sbpipe0`, `/dev/sbpipe1` (major động, `cdev` + `class` + `device`).
- Mỗi thiết bị: ring buffer riêng (`capacity` byte), mutex riêng, hai wait queue riêng.
- `read`/`write` chặn khi rỗng/đầy; `O_NONBLOCK` trả `-EAGAIN`; bị signal trả `-ERESTARTSYS`.
- `write` ≤ 64 byte được lưu nguyên vẹn, không xen kẽ với writer khác.
- Con trỏ user sai trả `-EFAULT`, buffer không đổi.
- `poll()`; thiết bị là stream (`stream_open`), `lseek()` trả `ESPIPE`.
- `rmmod` bị từ chối khi còn file mở; gỡ xong không để lại gì.

## Nền tảng đã kiểm thử

| Mục | Giá trị |
|---|---|
| Máy ảo | Ubuntu 26.04 (VirtualBox), x86-64 |
| Kernel | Linux 7.0 (`uname -r`: ghi đúng bản của bạn) |
| CPU | 4 (race condition khó xuất hiện nếu chỉ có 1 CPU) |

## Yêu cầu

```bash
sudo apt install build-essential linux-headers-$(uname -r) git
```

Cần quyền root để nạp module và chạy bộ test. Nếu bật Secure Boot, module chưa ký sẽ bị từ chối khi `insmod`.

## Cấu trúc thư mục

```
sbpipe/
├── Makefile            build module (all, bug-nolock, bug-sleep, clean)
├── src/                sbpipe.c, Makefile (Kbuild)
├── tests/              bộ test C (pthreads) + script chạy
│   ├── run_all.sh      chạy toàn bộ, exit 0 khi tất cả đạt
│   ├── common.h, t_basic.c, t_block.c, t_atomic.c, t_fault.c, t_poll.c, t_stress.c
│   └── t_lifecycle.sh  rmmod khi còn file mở, gỡ sạch
├── negative/           chạy bộ test trên bản driver cố ý lỗi
├── docs/               báo cáo, test_cases.md, figures/
└── logs/final/         log lần chạy cuối (phụ lục)
```

## Biên dịch

```bash
make                 # tạo src/sbpipe.ko, biên dịch với W=1, không được có warning
make clean
```

Nếu header kernel ở chỗ khác: `make KDIR=/đường/dẫn/build`.

## Nạp, thử thủ công và gỡ

```bash
sudo insmod src/sbpipe.ko                  # capacity mặc định 4096
sudo insmod src/sbpipe.ko capacity=256     # hợp lệ: 64..1048576
ls -l /dev/sbpipe*  /sys/class/sbpipe
sudo chmod 666 /dev/sbpipe0 /dev/sbpipe1

printf hello > /dev/sbpipe0 && cat /dev/sbpipe0   # in "hello", lần đọc sau rỗng

sudo rmmod sbpipe                          # bị từ chối nếu còn file mở
```

`capacity` ngoài khoảng 64..1048576 làm `insmod` thất bại (`-EINVAL`).

## Chạy bộ test

```bash
cd tests
sudo ./run_all.sh                          # mặc định: capacity 4096 (stress 60 s), 256 và 64 (stress 20 s)
sudo ./run_all.sh -s 10                    # chạy nhanh khi debug
sudo ./run_all.sh -c "4096" -o final       # một capacity, log vào logs/final/
echo $?                                    # 0 khi tất cả đạt
```

`run_all.sh` tự nạp và gỡ module, xóa `dmesg` trước mỗi lượt và quét `dmesg` tìm
`Oops`, `BUG`, `WARNING`, `Call Trace`, `lockdep`, `KASAN`. Bất kỳ dòng nào khớp là lỗi.
Cần gỡ module đang nạp tay (`sudo rmmod sbpipe`) trước khi chạy.

Log nằm ở `logs/<tên>/`: `env.txt`, `test_cap*.log`, `dmesg_cap*.txt`.

Chạy riêng một nhóm test (module đã nạp): `./t_basic`, `./t_block`, `./t_atomic`,
`./t_fault`, `./t_poll`, `./t_stress -s 60`.

## Bản driver cố ý lỗi

Để chứng minh bộ test phát hiện được lỗi thật:

```bash
sudo ./negative/run_negative.sh            # chạy bằng root, từ thư mục gốc
# hoặc từng bản:
make bug-nolock                            # -DBUG_NOLOCK: bỏ lock
make bug-sleep                             # -DBUG_SLEEP_IN_LOCK: ngủ khi giữ lock
```

Kết quả mong đợi: có test thất bại. Chụp snapshot VM trước, vì bản `bug-nolock` có thể gây oops.

## Các quyết định thiết kế

- Dùng mutex (không dùng spinlock) vì `copy_to_user`/`copy_from_user` có thể ngủ.
- `write` ≤ 64 byte chờ đủ chỗ cho cả lần ghi; `write` > 64 byte chỉ cần 1 byte trống và có thể ghi từng phần.
- `capacity` ≥ 64 để `write` 64 byte luôn thực hiện được.
- "Còn tiến trình ghi" nghĩa là còn file mở với quyền ghi (kể cả `O_RDWR`).
- `EFAULT` không đổi buffer: `head`/`count` chỉ cập nhật sau khi copy thành công.
- `poll` báo ghi được khi còn ít nhất 1 byte trống.

## Báo cáo

Xem `docs/` (nguồn) và file PDF nộp kèm. Link repo: `<link repo>`.

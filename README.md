# Splunk Dashboards

Các dashboard Splunk (Simple XML) để giám sát firewall Sophos và sự kiện Windows.

| File | Theo dõi | Index trong file |
|---|---|---|
| `External Perimeter Monitoring` | Truy cập từ Internet vào IP public: allow/deny, brute force, quét cổng, quốc gia | `sophos_firewall` |
| `Firewall Allowed Traffic Monitoring (Internal)` | Lưu lượng nội bộ: rule dùng nhiều, IP nguồn/đích, ứng dụng, thay đổi của admin | `sophos_firewall` |
| `Windows Event Collection - Logon and Failed Attempts` | Đăng nhập, đăng nhập sai, tài khoản bị khoá/tạo/xoá | `glxdt_windows_logs` |
| `Windows Event Collection - Pass The Hash` | Dấu hiệu Pass-the-Hash và Golden Ticket (4624, 4625, 4769) | `glxdt_windows_logs` |
| `Windows Event Collection - Primary User Logons` | Đăng nhập không phải quản trị vào server (4624) | `glxdt_windows_logs` |
| `Windows Event Collection - Sensitive Local Groups` | Thay đổi thành viên nhóm nhạy cảm (4728, 4729, 4732, 4733, 4756, 4757) | `windows_server` |

## Cách dùng

1. Trong Splunk: *Dashboards → Create New Dashboard → Classic Dashboards*.
2. Chọn *Edit → Source*, dán nội dung file rồi lưu.
3. Đổi `index`, `sourcetype` và danh sách IP WAN cho khớp hệ thống của bạn.

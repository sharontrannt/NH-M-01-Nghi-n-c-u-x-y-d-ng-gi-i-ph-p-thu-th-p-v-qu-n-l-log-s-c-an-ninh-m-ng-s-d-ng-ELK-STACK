# Thu thập và quản lý log sự cố an ninh mạng bằng ELK Stack

Đề tài Thực tập cơ sở, Học viện Công nghệ Bưu chính Viễn thông (cơ sở TP.HCM), 01/2023.

Xây dựng hệ thống log tập trung: Filebeat/Metricbeat trên máy client gửi dữ liệu về Logstash, lưu vào Elasticsearch và hiển thị trên Kibana (đặt sau Nginx reverse proxy có xác thực).

## Kiến trúc

```
Client 01 (Filebeat) ─────────────┐
                                  ├─> Logstash :5044 ─> Elasticsearch :9200 ─> Kibana :5601 <─ Nginx :80
Client 02 (Filebeat, Metricbeat) ─┘
```

| Máy | IP | Cấu hình | Vai trò |
|---|---|---|---|
| ELK Server | 192.168.175.135 | CentOS 7, 4 GB RAM, 2 CPU | Elasticsearch, Logstash, Kibana, Nginx |
| Client 01 | 192.168.175.136 | CentOS 7, 1 GB RAM, 2 CPU | Sinh log |
| Client 02 | 192.168.175.137 | CentOS 7, 1 GB RAM, 2 CPU | Sinh log và metric |

Phần mềm: Java 8, Elastic Stack 6.8.6, VMware Workstation.

## Cài đặt tóm tắt

Trên ELK Server, sau khi import GPG key, thêm repo Elastic 6.x và tắt SELinux:

```bash
yum install elasticsearch
systemctl enable --now elasticsearch
curl -X GET "localhost:9200"

yum install epel-release
yum install nginx kibana logstash
echo "kibanaadmin:$(openssl passwd -apr1)" | sudo tee -a /etc/nginx/htpasswd.users
systemctl enable --now nginx kibana logstash
```

- Nginx: `/etc/nginx/conf.d/kibana.conf` proxy tới `http://localhost:5601` với `auth_basic`.
- Logstash: `01-logstash.conf` nhận input `beats` port 5044, dùng `grok`, `date`, `geoip` cho log system, ghi vào index `<beat>-<version>-<ngày>`.

Trên các client:

```bash
yum install filebeat          # Client 02 cài thêm: yum install metricbeat
filebeat modules enable system
filebeat setup -e             # tạm trỏ output về Elasticsearch để nạp template, dashboard
filebeat test output          # sau đó chuyển output sang Logstash :5044
systemctl enable --now filebeat
```

## Kịch bản thử nghiệm

| # | Vấn đề | Cách xử lý |
|---|---|---|
| 1 | Dò quét đường dẫn website bằng `dirsearch` | Theo dõi log Apache trên Kibana, thấy chuỗi lỗi 404 và IP máy tấn công |
| 2 | Log tăng đột biến, sắp đầy ổ lưu trữ | Index Lifecycle Management (hot, warm, cold, delete) |
| 3 | Logstash chiếm nhiều tài nguyên | Dùng Filebeat thu thập, Logstash chỉ lọc và chuyển tiếp |
| 4 | Mất log khi truyền | Thêm Redis :6379 làm hàng đợi giữa Filebeat và Logstash (key `filebeat_log`) |

Mô hình kịch bản 1 dùng dải IP riêng: ELK `192.168.126.16`, web server `192.168.126.18`, Kali `192.168.126.20`.

```bash
dirsearch -u <url> -e <phần_mở_rộng>
```

Ngưỡng ILM trong policy mẫu: rollover khi đạt 5 MB, 1 giờ hoặc 100 document; warm sau 60 giây; cold sau 3 phút; xóa sau 1 giờ. Đây là giá trị để demo, môi trường thật cần đặt lớn hơn.

## Hạn chế và hướng phát triển

- Chưa phát hiện tấn công DDoS.
- Chưa giám sát thời hạn, lưu lượng và uptime của tên miền.

## Lưu ý khi triển khai lại

- CentOS 7 và Elastic 6.x đã hết hỗ trợ, chỉ nên dùng trong lab.
- Lab đặt Elasticsearch và Kibana lắng nghe trên `0.0.0.0`; cần giới hạn bằng firewall và bật xác thực.

## Nhóm thực hiện

- Nguyễn Tuấn Kiệt
- Trần Thiện Nhân
- Phan Tiến Sĩ
- Trần Ngô Gia Tự

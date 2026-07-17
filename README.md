# cloudflared-tunnel

Chạy `cloudflared` như 1 container riêng trên VPS, connect vào **tunnel đã có sẵn** bằng token.
Cùng token với instance đang chạy => Cloudflare tự coi là **replica** (HA + load-balance).

## Cách hoạt động

- 1 container `cloudflared`, `network_mode: host` => reach mọi container khác qua `localhost:<port>`.
- Public Hostname **Routes bạn tự add trong dashboard**, trỏ vào `http://localhost:<port>`.
- Route config sống ở dashboard, **dùng chung cho mọi replica** (remote-managed tunnel).

```
Internet ──► Cloudflare edge ──► [replica A: VPS cũ]
                              └─► [replica B: VPS này] ──► localhost:3000
                                                        └─► localhost:8080
```

## Setup

```bash
cp .env.example .env
# dán TUNNEL_TOKEN vào .env (lấy từ dashboard, xem .env.example)

docker compose up -d
docker compose logs -f cloudflared   # thấy "Registered tunnel connection" là OK
```

Vào **Zero Trust → Networks → Tunnels → tunnel của bạn**: connector của VPS này hiện lên
=> đang là replica. Muốn thêm route: tab **Public Hostname → Add**, Service = `http://localhost:<port>`.

## ⚠️ Caveat replica — đọc trước khi dùng

Routes **dùng chung** cho tất cả replica. Request tới `hostname X` được load-balance ngẫu nhiên
sang bất kỳ replica nào. Nên:

- ✅ Dùng replica khi **mọi VPS chạy y hệt các service, cùng port** (scale/HA thật sự).
- ❌ Nếu VPS này có service **khác** VPS cũ (khác app, khác port) → replica sẽ route sai
  (request có thể rơi vào VPS không có service đó). Trường hợp này **tạo tunnel MỚI riêng**,
  đừng share token.

## Đổi cách reach service (nếu không muốn host network)

Muốn cloudflared gọi container theo tên thay vì `localhost:<port>`: cho cloudflared join
1 external docker network chung với các container đó, rồi route `http://<container_name>:<port>`.
Bỏ `network_mode: host`, thêm:

```yaml
    networks: [shared_net]
networks:
  shared_net:
    external: true
```

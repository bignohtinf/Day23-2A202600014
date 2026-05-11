# Day 23 Lab Reflection

> Fill in each section. Grader reads the "What I'd change" paragraph closest.

**Student:** Chu Thành Thông
**Submission date:** 11/05/2026
**Lab repo URL:** https://github.com/bignohtinf/Day23-2A202600014.git

---

## 1. Hardware + setup output

Paste output of `python3 00-setup/verify-docker.py`:

```text
Docker:        OK  (28.5.1)
Compose v2:    OK  (2.40.3-desktop.1)
RAM available: 9.71 GB (OK)
Ports free:    BOUND: [8000, 9090, 9093, 3000, 3100, 16686, 4317, 4318, 8888]
Report written: D:\Vin\Day23-Track2-Observability-Lab\00-setup\setup-report.json
```

---

## 2. Track 02 — Dashboards & Alerts

### 6 essential panels (screenshot)

Drop `submission/screenshots/dashboard-overview.png`.

### Burn-rate panel

Drop `submission/screenshots/slo-burn-rate.png`.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| _T0_ | killed `day23-app`         | screenshot `alertmanager-firing.png` |
| _T0+90s_ | `ServiceDown` fired   | screenshot `slack-firing.png` |
| _T1_ | restored app              | — |
| _T1+60s_ | alert resolved        | screenshot `slack-resolved.png` |

Tôi ngạc nhiên về khả năng tính toán "Error Budget" và "Burn Rate" của Prometheus. Việc biến các con số kỹ thuật khô khan thành các chỉ số kinh doanh (như: "với tốc độ này, chúng ta sẽ hết quota lỗi trong 4 giờ") giúp đội ngũ SRE có thể đưa ra quyết định can thiệp kịp thời thay vì chỉ nhìn biểu đồ. Ngoài ra, việc Grafana tự động load dashboard qua file JSON (Provisioning) giúp việc quản lý hạ tầng theo code (IaC) trở nên rất chuyên nghiệp.

---

## 3. Track 03 — Tracing & Logs

### One trace screenshot from Jaeger

Drop `submission/screenshots/jaeger-trace.png` showing `embed-text → vector-search → generate-tokens` spans.

### Log line correlated to trace

```json
{"model": "llama3-mock", "input_tokens": 10, "output_tokens": 14, "quality": 0.746, "duration_seconds": 0.2468, "trace_id": "85a899ef9f3e77236905e8707f04406f", "event": "prediction served", "level": "info", "timestamp": "2026-05-11T07:06:58.588038Z"}
```
Trace ID: `85a899ef9f3e77236905e8707f04406f`

Chính sách tail-sampling của chúng ta là: Giữ 100% lỗi và 1% các trace thành công.
Giả sử hệ thống có 100 requests/sec, trong đó 2% là lỗi:
- Số trace lỗi được giữ: $100 \times 2\% = 2$ traces.
- Số trace thành công được giữ: $(100 - 2) \times 1\% \approx 1$ trace.
- Tổng số trace được lưu trữ: $2 + 1 = 3$ traces/sec.
- Tỉ lệ (Fraction kept): $3/100 = 3\%$.
Điều này giúp tiết kiệm 97% dung lượng lưu trữ nhưng vẫn đảm bảo có đủ dữ liệu để debug lỗi.

---

## 4. Track 04 — Drift Detection

### PSI scores

```json
{
  "prompt_length": {
    "psi": 3.461,
    "kl": 1.7982,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.0187,
    "kl": 0.0324,
    "ks_stat": 0.052,
    "ks_pvalue": 0.133853,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.0162,
    "kl": 0.0178,
    "ks_stat": 0.056,
    "ks_pvalue": 0.086899,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.8486,
    "kl": 13.5011,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

- **prompt_length**: Dùng **PSI** vì nó ổn định và dễ hiểu khi theo dõi sự thay đổi của các phân đoạn dữ liệu (bucketing).
- **embedding_norm**: Dùng **KS Test** vì đây là dữ liệu liên tục, KS test giúp phát hiện sự khác biệt giữa hai hàm phân phối mà không phụ thuộc vào tham số.
- **response_length**: Dùng **KL Divergence** để đo lường lượng thông tin bị mất khi phân phối thực tế lệch khỏi phân phối cơ sở.
- **response_quality**: Dùng **PSI** vì điểm chất lượng thường được chia theo các ngưỡng (0.0 - 1.0), PSI rất hiệu quả để giám sát sự dịch chuyển giữa các ngưỡng này trong sản xuất.

---

## 5. Track 05 — Cross-Day Integration

Chỉ số về "Token Cost" là khó tích hợp nhất vì nó không chỉ phụ thuộc vào hạ tầng kỹ thuật mà còn phụ thuộc vào bảng giá của nhà cung cấp (thay đổi theo thời gian) và logic tính toán tokens (tokenizer) khác nhau giữa các model. Việc duy trì một bộ tính toán chi phí chính xác trong thời gian thực đòi hỏi sự phối hợp chặt chẽ giữa code ứng dụng và hệ thống giám sát.

---

Thay đổi quan trọng nhất chính là việc tích hợp **Tail-Sampling** trong OTel Collector và gắn nhãn **Trace ID** vào log có cấu trúc. Trước đây, log và trace là hai hòn đảo biệt lập. Việc kết nối chúng cho phép tôi từ một cảnh báo lỗi trên Grafana, nhảy ngay đến log chi tiết, và từ đó truy xuất toàn bộ hành trình của request qua các span trong Jaeger. 

Điều này giải quyết bài toán "Kim đáy bể" khi vận hành AI service ở quy mô lớn. Nó giúp giảm MTTR (Mean Time To Repair) đáng kể vì kỹ sư không còn phải tìm kiếm thủ công mà có một con đường dẫn trực tiếp từ hiện tượng (alert) đến nguyên nhân gốc rễ (trace detail). Khái niệm "Correlated Observability" từ bài giảng thực sự phát huy tác dụng ở đây.

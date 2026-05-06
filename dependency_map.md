## Workshop 4: Dependency Map & Critical Path

### 1. External Dependencies

**Dependency 1: OpenAI / Google Gemini API (Tier 1 - Critical)**
*   **Worst-case:** API bị chặn tại Việt Nam hoặc giá tăng gấp 5 lần đột ngột.
*   **Plan B:** Sử dụng lớp Abstraction cho LLM. Chuyển sang **Anthropic (Claude)** hoặc self-host **Llama 3** trên Groq/RunPod trong 24h.
*   **Cost:** 1 tuần lập trình lại module kết nối + tăng 20% chi phí vận hành server.

**Dependency 2: Apple/Google PWA & Notification Policy (Tier 2 - Important)**
*   **Worst-case:** Apple siết chặt chính sách PWA trên iOS, khiến học viên không nhận được thông báo.
*   **Plan B:** Triển khai **Telegram Bot** làm kênh dự phòng để đẩy thông báo.
*   **Cost:** 2 tuần phát triển Bot.

**Dependency 3: IELTS Center Data / LMS Integration (Tier 2 - Important)**
*   **Worst-case:** Các trung tâm từ chối cung cấp API access do lo ngại bảo mật.
*   **Plan B:** Xây dựng module **CSV Data Uploader** để TA nạp dữ liệu thủ công.
*   **Cost:** 3 ngày phát triển UI uploader.

### 2. Critical Path (Đường găng chiến lược)

1.  **[CRITICAL] Data Integration:** Thu thập dữ liệu từ Pilot #1.
2.  **[CRITICAL] RAG Pipeline Setup:** Xây dựng Summarizer + Responder.
3.  **UI/UX Refinement:** Tối ưu Web Chat UI hiện có.
4.  **[CRITICAL] Human-in-the-loop Dashboard:** Hoàn thiện giao diện duyệt cho TA.
5.  **Legal & Data Privacy Review:** [CRITICAL BLOCKER] Đảm bảo tuân thủ bảo mật dữ liệu học viên.
6.  **[CRITICAL] Beta Launch (Pilot #1):** Đo lường NPS và Retention.

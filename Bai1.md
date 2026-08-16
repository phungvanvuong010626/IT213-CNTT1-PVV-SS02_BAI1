Đáp án: B

Lý do: Phương án B sử dụng đúng Spring Profiles, tách riêng cấu hình theo môi trường:

application-local.properties → Ollama + Qwen.
application-cloud.properties → OpenRouter + Gemini.
application.properties → chọn profile bằng spring.profiles.active.

Chỉ cần đổi:

spring.profiles.active=local

thành:

spring.profiles.active=cloud

→ chuyển môi trường không cần sửa code Java.

Vì sao A không tốt:

A gộp cả Ollama và OpenAI trong cùng cấu hình, có thể tạo nhiều ChatModel Bean, dẫn đến conflict khi Spring inject ChatModel, đồng thời khó bảo trì.

Vì sao C sai:

C dùng các property không đúng chuẩn Spring AI như spring.ai.ollama.url, spring.ai.openai.url. Ngoài ra spring.ai.active-model-type là key tự đặt, Spring AI không tự hiểu để chuyển model.

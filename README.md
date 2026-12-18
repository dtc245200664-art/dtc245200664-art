<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="Nông Hùng Nguyên — Backend Engineer" />
</div>

<p align="center">
  <a href="https://github.com/dtc245200664-art?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-GitHub-161b22?style=flat-square&logo=github&logoColor=e2e8f0&labelColor=0d1117" alt="Repositories" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=dtc245200664-art&label=Views&color=1f6feb&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Runtime-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white&labelColor=161b22" alt=".NET 10" />
  <img src="https://img.shields.io/badge/Broker-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white&labelColor=161b22" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white&labelColor=161b22" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Infra-Docker-2496ED?style=flat-square&logo=docker&logoColor=white&labelColor=161b22" alt="Docker" />
</p>

## Overview

Mình là **Nông Hùng Nguyên** (`@dtc245200664-art`), tập trung xây dựng hệ thống **Backend** và **Hệ thống phân tán (Distributed Systems)** trên nền tảng **C# / .NET 10**.

Các bài toán làm việc thường xuyên:
- Thiết kế **Minimal API** gọn, tách lớp rõ ràng, dễ kiểm thử và triển khai container.
- Xử lý bất đồng bộ bằng **RabbitMQ** (queue, retry, Dead Letter Queue) kết hợp **Background Worker**.
- Kiểm soát tranh chấp đồng thời (concurrency), chống **overbooking** và giữ tính nhất quán dữ liệu trên **PostgreSQL**.
- Xây dựng dịch vụ giao tiếp trực tuyến (`Chat.Api` / `Chat.Client`) và đóng gói môi trường đồng nhất bằng **Docker Compose**.

---

## System Architecture

<div align="center">
  <img src="./assets/architecture.svg" width="100%" alt="Distributed Backend Pipeline Architecture" />
</div>

| Thành phần | Vai trò trong hệ thống |
| :--- | :--- |
| **API Layer (`.NET 10 Minimal API`)** | Tiếp nhận request, validate đầu vào, đẩy tác vụ nặng sang message broker để giữ độ trễ thấp. |
| **Message Broker (`RabbitMQ`)** | Tách biệt producer và consumer; định tuyến message lỗi sang **Dead Letter Queue (DLQ)** để xử lý hậu kỳ. |
| **Worker Service (`BackgroundService`)** | Xử lý tuần tự/song song có kiểm soát, chống overbooking và đảm bảo tính idempotent. |
| **Storage (`PostgreSQL`)** | Lưu trữ quan hệ chuẩn ACID, hỗ trợ transaction và khóa bản ghi khi có tải đồng thời cao. |
| **Runtime (`Docker Compose`)** | Khởi chạy toàn bộ stack (API, Worker, RabbitMQ, PostgreSQL) trên cùng mạng nội bộ. |

---

## Selected Projects

<div align="center">
  <a href="https://github.com/dtc245200664-art/distributed-library-reservation-v2">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=distributed-library-reservation-v2&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="distributed-library-reservation-v2" />
  </a>
  <a href="https://github.com/dtc245200664-art/SupportChatSystem">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=SupportChatSystem&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="SupportChatSystem" />
  </a>
  <br/>
  <a href="https://github.com/dtc245200664-art/bai-tap-html">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=bai-tap-html&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="bai-tap-html" />
  </a>
</div>

<br/>

| Repository | Phạm vi kỹ thuật | Stack |
| :--- | :--- | :--- |
| [**distributed-library-reservation-v2**](https://github.com/dtc245200664-art/distributed-library-reservation-v2) | Hệ thống thư viện & đặt mượn sách phân tán; hàng đợi bất đồng bộ, Dead Letter Queue, Background Worker chống overbooking. | `.NET 10` `RabbitMQ` `PostgreSQL` `Docker Compose` |
| [**SupportChatSystem**](https://github.com/dtc245200664-art/SupportChatSystem) | Hệ thống chat hỗ trợ trực tuyến tách biệt service `Chat.Api` và `Chat.Client`. | `C#` `.NET 10` |
| [**bai-tap-html**](https://github.com/dtc245200664-art/bai-tap-html) | Tổng hợp bài tập thực hành layout và giao diện web cơ bản. | `HTML5` `CSS3` |

---

## Stack & Tooling

<div align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,docker,html,css,git,github,visualstudio,vscode&theme=dark" alt="Tech Stack" />
</div>

<br/>

| Nhóm | Công nghệ |
| :--- | :--- |
| **Languages** | `C#` · `SQL` · `HTML5` · `CSS3` |
| **Backend & Messaging** | `.NET 10` · `ASP.NET Core Minimal API` · `Background Worker` · `RabbitMQ` |
| **Database & Infra** | `PostgreSQL` · `Docker` · `Docker Compose` |
| **Workflow & IDEs** | `Git` · `GitHub` · `Visual Studio` · `VS Code` |

---

## Activity & Metrics

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dtc245200664-art&theme=github_dark" width="96%" alt="Profile Details" />
  <br/>
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=dtc245200664-art&show_icons=true&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dtc245200664-art&layout=compact&bg_color=0d1117&border_color=30363d&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />
  <br/>
  <img height="170" src="https://streak-stats.demolab.com/?user=dtc245200664-art&background=0d1117&border=30363d&stroke=21262d&ring=38bdf8&fire=38bdf8&currStreakLabel=58a6ff&sideLabels=c9d1d9&dates=8b949e&currStreakNum=f0f6fc&sideNums=f0f6fc" alt="GitHub Streak" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=dtc245200664-art&theme=github_dark&utcOffset=7" alt="Productive Time UTC+7" />
</div>

<br/>

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Footer" />
</div>

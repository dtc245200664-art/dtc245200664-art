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
  <a href="mailto:dtc245200664@ictu.edu.vn">
    <img src="https://img.shields.io/badge/Email-Contact-0ea5e9?style=flat-square&logo=gmail&logoColor=white&labelColor=161b22" alt="Email" />
  </a>
</p>

---

<table>
  <tr>
    <td valign="top" width="52%">
      <h3>Overview</h3>
      <p>
        Mình là <b>Nông Hùng Nguyên</b> (<code>@dtc245200664-art</code>), tập trung xây dựng hệ thống <b>Backend</b> và <b>Hệ thống phân tán (Distributed Systems)</b> trên nền tảng <b>C# / .NET 10</b>.
      </p>
      <ul>
        <li><b>Core Focus:</b> ASP.NET Core 10 Minimal API, SignalR Realtime, Clean Architecture.</li>
        <li><b>Async &amp; Messaging:</b> RabbitMQ (Topic Exchange, Dead Letter Queue, Background Worker).</li>
        <li><b>Data &amp; Concurrency:</b> PostgreSQL, chống Overbooking, xử lý idempotent.</li>
        <li><b>Infrastructure:</b> Docker, Docker Compose, Swagger/OpenAPI, xUnit Automated Testing.</li>
        <li><b>Location:</b> Vietnam (UTC+7)</li>
      </ul>
    </td>
    <td valign="top" width="48%" align="center">
      <h3>Live Streak &amp; Commits</h3>
      <img width="100%" src="https://streak-stats.demolab.com/?user=dtc245200664-art&background=0d1117&border=30363d&stroke=21262d&ring=38bdf8&fire=38bdf8&currStreakLabel=58a6ff&sideLabels=c9d1d9&dates=8b949e&currStreakNum=f0f6fc&sideNums=f0f6fc" alt="GitHub Streak" />
      <br/><br/>
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=dtc245200664-art&theme=github_dark" alt="Most Commit Language" />
    </td>
  </tr>
</table>

---

## Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dtc245200664-art/dtc245200664-art/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dtc245200664-art/dtc245200664-art/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/dtc245200664-art/dtc245200664-art/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

---

## System Architecture

<div align="center">
  <img src="./assets/architecture.svg" width="100%" alt="Distributed Backend Pipeline Architecture" />
</div>

| Thành phần | Vai trò trong hệ thống |
| :--- | :--- |
| **API Layer (`.NET 10 Minimal API`)** | Tiếp nhận request, xác thực JWT/RBAC, phát realtime qua SignalR Hub và đẩy tác vụ nặng sang broker. |
| **Message Broker (`RabbitMQ`)** | Tách biệt producer và consumer; định tuyến message lỗi sang **Dead Letter Queue (DLQ)**. |
| **Worker Service (`BackgroundService`)** | Tiêu thụ bất đồng bộ, xử lý idempotent, chống overbooking và cập nhật thống kê. |
| **Storage (`PostgreSQL`)** | Lưu trữ quan hệ chuẩn ACID, transaction và khóa đồng thời dưới tải cao. |
| **Runtime (`Docker Compose`)** | Đóng gói toàn bộ stack (API, Worker, RabbitMQ, PostgreSQL) kèm healthcheck tự động. |

---

## Selected Projects

<div align="center">
  <a href="https://github.com/dtc245200664-art/SupportChatSystem">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=SupportChatSystem&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="SupportChatSystem" />
  </a>
  <a href="https://github.com/dtc245200664-art/distributed-library-reservation-v2">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=distributed-library-reservation-v2&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="distributed-library-reservation-v2" />
  </a>
  <br/>
  <a href="https://github.com/dtc245200664-art/bai-tap-html">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=dtc245200664-art&repo=bai-tap-html&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="bai-tap-html" />
  </a>
</div>

<br/>

| Repository | Phạm vi kỹ thuật | Stack |
| :--- | :--- | :--- |
| [**SupportChatSystem**](https://github.com/dtc245200664-art/SupportChatSystem) | Hệ thống chat hỗ trợ trực tuyến v2.0: SignalR Hub phân nhóm phiên, RabbitMQ + DLQ + HistoryWorker, JWT/RBAC (`Customer`/`Agent`/`Admin`), CSAT, Swagger, Internal Notes, Transfer/Reopen, 78 xUnit tests. | `.NET 10` `SignalR` `RabbitMQ` `PostgreSQL` `Docker` |
| [**distributed-library-reservation-v2**](https://github.com/dtc245200664-art/distributed-library-reservation-v2) | Hệ thống thư viện & đặt mượn sách phân tán: hàng đợi bất đồng bộ, Dead Letter Queue, Background Worker chống overbooking. | `.NET 10` `RabbitMQ` `PostgreSQL` `Docker Compose` |
| [**bai-tap-html**](https://github.com/dtc245200664-art/bai-tap-html) | Tổng hợp bài tập thực hành layout và giao diện web cơ bản. | `HTML5` `CSS3` |

---

## Stack & Tooling

<div align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,docker,html,css,js,git,github,visualstudio,vscode&perline=12&theme=dark" alt="Tech Stack" />
</div>

<br/>

| Nhóm | Công nghệ |
| :--- | :--- |
| **Languages** | `C#` · `SQL` · `HTML5` · `CSS3` · `JavaScript` |
| **Backend & Realtime** | `.NET 10` · `ASP.NET Core Minimal API` · `SignalR` · `Background Worker` · `JWT / RBAC` · `Swagger` |
| **Messaging & Data** | `RabbitMQ (Topic / DLQ)` · `PostgreSQL` · `Entity Framework Core` |
| **Testing & DevOps** | `xUnit` · `Docker` · `Docker Compose` · `GitHub Actions` · `Git` |

---

## Activity & Metrics

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dtc245200664-art&theme=github_dark" width="96%" alt="Profile Details" />
  <br/>
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=dtc245200664-art&show_icons=true&bg_color=0d1117&border_color=30363d&title_color=58a6ff&icon_color=38bdf8&text_color=c9d1d9" alt="GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dtc245200664-art&layout=compact&bg_color=0d1117&border_color=30363d&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />
  <br/>
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=dtc245200664-art&theme=github_dark&utcOffset=7" alt="Productive Time UTC+7" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dtc245200664-art&theme=github_dark" alt="Summary Stats" />
</div>

<br/>

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Footer" />
</div>

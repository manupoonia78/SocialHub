<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#SocialHub"><img src=".github/assets/banner.svg" width="100%" alt="SocialHub: Status-update REST APIs on Spring Boot and MongoDB."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Run it"></a>
  <a href="#-api"><img src=".github/assets/btn-api.svg" height="48" alt="API"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/SocialHub?style=flat-square&color=84CC16&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/SocialHub?style=flat-square&color=84CC16&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/SocialHub?style=flat-square&color=84CC16&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/SocialHub?style=flat-square&color=84CC16&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Status updates as a REST API: post, list and comment, on Spring Boot with MongoDB.</h3>

## 🔌 API

All routes live under **`/status`**.

| Method | Does |
|---|---|
| `POST /status` | Create a status update (`id`, `name`, `desc`, `file`) |
| `POST /status` | List statuses, paginated (`pg`, `pgn`) |
| `PUT /status` | Add a comment (`comment_user`, `comment`) |

> [!NOTE]
> The create and list handlers share the same `POST /status` mapping, which Spring rejects at start-up as ambiguous. Give the list its own route (for example `GET /status`) before running.

**Status document:** `id` · `name` · `desc` · `file` · `comment_user` · `comment`

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#84CC16','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#22C55E','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#84CC16','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  C["📱 Client"] -- "JSON" --> CT["StatusController<br/>@RestController"]
  CT --> R["StatusRepo<br/>MongoRepository"]
  R --> M[("MongoDB<br/>status collection")]
```

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/SocialHub.git && cd SocialHub
# start MongoDB locally, or set spring.data.mongodb.uri in src/main/resources/application.properties
./mvnw spring-boot:run
```

**Stack:** Java · Spring Boot · Spring Data MongoDB · Maven.

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>

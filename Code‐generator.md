<html>
<body>
<h2>🗂️ Wiki Table of Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#home">Home</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#getting-started">Getting Started</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#configuration">Configuration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#command-line-usage">Command-Line Usage</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#templates">Templates</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#faq">FAQ</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#roadmap">Roadmap</a></p>
</li>
</ol>
<hr>
<h2>🏠 Home</h2>
<p><strong>CRUDGen</strong> is a code generation tool for rapidly scaffolding CRUD (Create, Read, Update, Delete) layers from a PostgreSQL database table using Golang. It supports model, handler, service, and route generation.</p>
<hr>
<h2>🚀 Getting Started</h2>
<h3>1. Clone the Repository</h3>
<pre><code class="language-bash">git clone https://github.com/yourusername/crudgen.git
cd crudgen
</code></pre>
<h3>2. Install Dependencies</h3>
<pre><code class="language-bash">go mod tidy
</code></pre>
<h3>3. Run the Generator</h3>
<pre><code class="language-bash">go run main.go --conn "postgres://user:pass@localhost:5432/db?sslmode=disable" --table users
</code></pre>
<blockquote>
<p>This will generate Go code in <code inline="">/generated</code> or a specified output directory.</p>
</blockquote>
<hr>
<h2>⚙️ Configuration</h2>
<h3><code inline="">config.yaml</code></h3>
<p>You can store database and app configurations in <code inline="">config/config.yaml</code>:</p>
<pre><code class="language-yaml">database:
  host: localhost
  port: 5432
  user: postgres
  password: password
  dbname: mydb
  sslmode: disable

app:
  name: crudgen
  environment: development
  log_level: info

server:
  port: 8080
  timeout: 30

api:
  base_url: /api/v1
</code></pre>
<h3>Loading Config</h3>
<p>In your Go app, call:</p>
<pre><code class="language-go">err := config.LoadConfig("config/config.yaml")
if err != nil {
    log.Fatal(err)
}
</code></pre>
<hr>
<h2>💻 Command-Line Usage</h2>
<pre><code class="language-bash">go run main.go --conn "&lt;POSTGRES_CONN_STRING&gt;" --table "&lt;TABLE_NAME&gt;"
</code></pre>
<h3>Flags</h3>

Flag | Description
-- | --
--conn | PostgreSQL connection string
--table | Table name to generate code for
--output | (optional) Output directory


<p>Example:</p>
<pre><code class="language-bash">go run main.go --conn "postgres://postgres:pass@localhost:5432/mydb?sslmode=disable" --table "products"
</code></pre>
<hr>
<h2>🧰 Templates</h2>
<p>Templates are stored in the <code inline="">/templates</code> directory. You can customize these:</p>
<ul>
<li>
<p><code inline="">model.tmpl</code>: generates model structs</p>
</li>
<li>
<p><code inline="">handler.tmpl</code>: generates HTTP handlers</p>
</li>
<li>
<p><code inline="">service.tmpl</code>: business logic functions</p>
</li>
<li>
<p><code inline="">route.tmpl</code>: routing logic</p>
</li>
<li>
<p><code inline="">dto.tmpl</code>: optional DTOs</p>
</li>
<li>
<p><code inline="">main.tmpl</code>: starting point</p>
</li>
</ul>
<p>Each template uses Go's <code inline="">text/template</code> syntax and supports <code inline="">.Name</code>, <code inline="">.Fields</code>, and more.</p>
<hr>
<h2>🤝 Contributing</h2>
<ol>
<li>
<p>Fork the repo.</p>
</li>
<li>
<p>Create a new branch.</p>
</li>
<li>
<p>Make your changes.</p>
</li>
<li>
<p>Open a pull request.</p>
</li>
</ol>
<p>Follow our <a href="https://chatgpt.com/blob/main/CONTRIBUTING.md">CONTRIBUTING.md</a> and ensure code style and formatting is respected.</p>
<hr>
<h2>❓ FAQ</h2>
<p><strong>Q: Does it support relationships (e.g., foreign keys)?</strong><br>
A: Not yet. It's on our roadmap.</p>
<p><strong>Q: Can I generate code for multiple tables at once?</strong><br>
A: Not currently. You must run the tool per table.</p>
<p><strong>Q: Can I change the output structure?</strong><br>
A: Yes. You can edit or replace the templates in <code inline="">/templates</code>.</p>
<hr>
<h2>🛣️ Roadmap</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> CLI to generate models, handlers, services</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Templating with Go’s <code inline="">text/template</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> YAML-based config</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Multi-table support</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Foreign key relations</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Swagger doc generation</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> RESTful test harness</p>
</li>
</ul>
<hr>
<p>Would you like a <code inline="">.github/wiki/</code> markdown structure version of this (so it appears in the repo instead of using GitHub's Wiki tab)?</p></body></html><!--EndFragment-->
</body>
</html>Sure! Here's a full **GitHub Wiki** structure and content for your open-source CRUDGen tool. You can create a `wiki` by going to your repository and clicking the **"Wiki"** tab, then copying this structure page-by-page.

---

## 🗂️ Wiki Table of Contents

1. [[Home](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#home)](#home)
2. [[Getting Started](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#getting-started)](#getting-started)
3. [[Configuration](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#configuration)](#configuration)
4. [[Command-Line Usage](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#command-line-usage)](#command-line-usage)
5. [[Templates](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#templates)](#templates)
6. [[Contributing](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#contributing)](#contributing)
7. [[FAQ](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#faq)](#faq)
8. [[Roadmap](https://chatgpt.com/c/681b6398-3b1c-800a-95fa-580235c1b7f2#roadmap)](#roadmap)

---

## 🏠 Home

**CRUDGen** is a code generation tool for rapidly scaffolding CRUD (Create, Read, Update, Delete) layers from a PostgreSQL database table using Golang. It supports model, handler, service, and route generation.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/crudgen.git
cd crudgen
```

### 2. Install Dependencies

```bash
go mod tidy
```

### 3. Run the Generator

```bash
go run main.go --conn "postgres://user:pass@localhost:5432/db?sslmode=disable" --table users
```

> This will generate Go code in `/generated` or a specified output directory.

---

## ⚙️ Configuration

### `config.yaml`

You can store database and app configurations in `config/config.yaml`:

```yaml
database:
  host: localhost
  port: 5432
  user: postgres
  password: password
  dbname: mydb
  sslmode: disable

app:
  name: crudgen
  environment: development
  log_level: info

server:
  port: 8080
  timeout: 30

api:
  base_url: /api/v1
```

### Loading Config

In your Go app, call:

```go
err := config.LoadConfig("config/config.yaml")
if err != nil {
    log.Fatal(err)
}
```

---

## 💻 Command-Line Usage

```bash
go run main.go --conn "<POSTGRES_CONN_STRING>" --table "<TABLE_NAME>"
```

### Flags

| Flag       | Description                     |
| ---------- | ------------------------------- |
| `--conn`   | PostgreSQL connection string    |
| `--table`  | Table name to generate code for |
| `--output` | (optional) Output directory     |

Example:

```bash
go run main.go --conn "postgres://postgres:pass@localhost:5432/mydb?sslmode=disable" --table "products"
```

---

## 🧰 Templates

Templates are stored in the `/templates` directory. You can customize these:

* `model.tmpl`: generates model structs
* `handler.tmpl`: generates HTTP handlers
* `service.tmpl`: business logic functions
* `route.tmpl`: routing logic
* `dto.tmpl`: optional DTOs
* `main.tmpl`: starting point

Each template uses Go's `text/template` syntax and supports `.Name`, `.Fields`, and more.

---

## 🤝 Contributing

1. Fork the repo.
2. Create a new branch.
3. Make your changes.
4. Open a pull request.

Follow our [[CONTRIBUTING.md](https://chatgpt.com/blob/main/CONTRIBUTING.md)](../blob/main/CONTRIBUTING.md) and ensure code style and formatting is respected.

---

## ❓ FAQ

**Q: Does it support relationships (e.g., foreign keys)?**
A: Not yet. It's on our roadmap.

**Q: Can I generate code for multiple tables at once?**
A: Not currently. You must run the tool per table.

**Q: Can I change the output structure?**
A: Yes. You can edit or replace the templates in `/templates`.

---

## 🛣️ Roadmap

* [x] CLI to generate models, handlers, services
* [x] Templating with Go’s `text/template`
* [x] YAML-based config
* [ ] Multi-table support
* [ ] Foreign key relations
* [ ] Swagger doc generation
* [ ] RESTful test harness


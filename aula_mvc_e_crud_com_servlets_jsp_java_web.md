<style scoped>
    body { font-family: system-ui, Arial, sans-serif; line-height: 1.6; margin: 2rem; }
    h1, h2, h3 { color: #333; }
    table { border-collapse: collapse; width: 100%; margin-top: 1rem; }
    th, td { border: 1px solid #ccc; padding: 0.5rem; text-align: left; }
    th { background: #f0f0f0; }
    @media print {
      pre {
        white-space: pre-wrap;
        width: 100%;
        overflow-x: auto;
      }
    }
</style>

# MVC, CRUD e Servlets/JSP (Java Web)

**Objetivo:** apresentar os conceitos de cliente/servidor, MVC e CRUD aplicados ao desenvolvimento web com Java (Servlets e JSP), com ênfase prática na **camada de Modelo** usando **ArrayList em memória** para persistência temporária, preparando o terreno para, em aulas futuras, integrar bancos relacionais.

---

## 1) Visão geral: Cliente ⇄ Servidor (HTTP)

- **Cliente**: o navegador (ou outro agente, como `curl`/aplicativo móvel) que envia **requisições HTTP** (GET, POST, PUT, DELETE...).
- **Servidor**: a aplicação Java que recebe a requisição, processa regras de negócio e responde com **HTTP** (HTML, JSON etc.).
- **HTTP** (simplificado):
  - **Métodos**:
    - **GET** → ler/consultar recursos.
    - **POST** → criar recursos.
    - **PUT** → atualizar recursos (integrais ou idempotentes).
    - **DELETE** → remover recursos.
  - **Request** contém: URL, método, cabeçalhos, parâmetros/ corpo.
  - **Response** contém: status (200, 201, 404...), cabeçalhos e corpo (HTML/JSON).

---

## 2) MVC em poucas palavras

- **M (Model/Modelo)**: **dados + regras de negócio**. Define as entidades da aplicação e como manipulá‑las. Nesta aula, persistiremos **em memória** usando `ArrayList`.
- **V (View/Visão)**: **apresentação**. Usaremos **JSP** para renderizar HTML (idealmente com JSTL/EL e sem scriptlets).
- **C (Controller/Controle)**: recebe a requisição HTTP, coordena o fluxo (chama o Modelo) e escolhe a View. Em Java Web, tipicamente um **Servlet**.

> Benefícios do MVC: separação de responsabilidades, testes mais fáceis, manutenção e evolução do código com menos acoplamento.

---

## 3) CRUD: o ciclo básico de dados

- **Create** (criar), **Read** (ler), **Update** (atualizar), **Delete** (excluir). Quase toda aplicação de cadastro gira em torno disso.
- Mapeamento comum com HTTP:
  - Create → **POST**
  - Read (listar/detalhar) → **GET**
  - Update → **PUT** (ou **POST** com _override_)
  - Delete → **DELETE** (ou **POST** com _override_)

> Navegadores não enviam PUT/DELETE por formulários HTML puros; costuma‑se usar AJAX (fetch) ou um **método escondido** (`_method=PUT/DELETE`) tratado por um filtro.

---

## 4) O que é um **Servlet** (Camada de Controle)

- Classe Java que **estende `HttpServlet`** e responde a URLs específicas (mapeadas por anotação `@WebServlet` ou `web.xml`).
- **Ciclo de vida** (resumo): `init()` (uma vez), `service()`/`doGet`/`doPost`/`doPut`/`doDelete` (por requisição), `destroy()` (antes de descarregar).
- Responsabilidades típicas no **Controller**:
  1. Ler parâmetros/corpo da requisição.
  2. Chamar o **Modelo** (repositório/serviço) para executar regras/CRUD.
  3. Encaminhar para uma **JSP** (forward) ou enviar JSON/redirecionar.

---

## 5) Ênfase no **Modelo**: persistência em memória com `ArrayList`

A seguir, um exemplo de **entidade**, **repositório** e **implementação em memória** (didática). Em aulas futuras, trocaremos por JDBC/JPA.

### 5.1) Entidade de domínio

```java
// src/main/java/com/exemplo/model/User.java
package com.exemplo.model;

import java.util.Objects;

public class User {
    private Long id;
    private String nome;
    private String email;

    public User() {}

    public User(Long id, String nome, String email) {
        this.id = id;
        this.nome = nome;
        this.email = email;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        User user = (User) o;
        return Objects.equals(id, user.id);
    }

    @Override
    public int hashCode() { return Objects.hash(id); }
}
```

### 5.2) Contrato do repositório (CRUD)

```java
// src/main/java/com/exemplo/repo/UserRepository.java
package com.exemplo.repo;

import com.exemplo.model.User;
import java.util.*;

public interface UserRepository {
    User create(User user);              // C
    Optional<User> findById(Long id);    // R
    List<User> findAll();                // R
    User update(User user);              // U
    boolean deleteById(Long id);         // D
}
```

### 5.3) Implementação em memória com `ArrayList`

```java
// src/main/java/com/exemplo/repo/InMemoryUserRepository.java
package com.exemplo.repo;

import com.exemplo.model.User;
import java.util.*;
import java.util.concurrent.atomic.AtomicLong;

public class InMemoryUserRepository implements UserRepository {
    private final List<User> users = new ArrayList<>();
    private final AtomicLong seq = new AtomicLong(1);

    @Override
    public synchronized User create(User u) {
        u.setId(seq.getAndIncrement());
        users.add(u);
        return u;
    }

    @Override
    public synchronized Optional<User> findById(Long id) {
        return users.stream().filter(u -> Objects.equals(u.getId(), id)).findFirst();
    }

    @Override
    public synchronized List<User> findAll() {
        return new ArrayList<>(users); // cópia defensiva
    }

    @Override
    public synchronized User update(User u) {
        if (u.getId() == null) throw new IllegalArgumentException("id obrigatório para update");
        Optional<User> opt = findById(u.getId());
        if (opt.isEmpty()) throw new NoSuchElementException("Usuário não encontrado");
        User existente = opt.get();
        existente.setNome(u.getNome());
        existente.setEmail(u.getEmail());
        return existente;
    }

    @Override
    public synchronized boolean deleteById(Long id) {
        return users.removeIf(u -> Objects.equals(u.getId(), id));
    }
}
```

> Observações didáticas: uso de `synchronized` evita condições de corrida neste exemplo simples. Em produção, considerar coleções concorrentes, serviços/DAO, camadas, transações etc.

---

## 6) Controle com **Servlets**: mapeando GET/POST/PUT/DELETE

```java
// src/main/java/com/exemplo/web/UsersServlet.java
package com.exemplo.web;

import com.exemplo.model.User;
import com.exemplo.repo.*;

import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.IOException;
import java.util.List;
import java.util.NoSuchElementException;

@WebServlet(name = "UsersServlet", urlPatterns = "/users")
public class UsersServlet extends HttpServlet {
    private UserRepository repo;

    @Override
    public void init() throws ServletException {
        ServletContext ctx = getServletContext();
        synchronized (ctx) {
            if (ctx.getAttribute("userRepo") == null) {
                ctx.setAttribute("userRepo", new InMemoryUserRepository());
            }
            repo = (UserRepository) ctx.getAttribute("userRepo");
        }
    }

    // LISTAR (READ)
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        List<User> users = repo.findAll();
        req.setAttribute("users", users);
        req.getRequestDispatcher("/WEB-INF/views/list-users.jsp").forward(req, resp);
    }

    // CRIAR (CREATE)
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        String nome = req.getParameter("nome");
        String email = req.getParameter("email");
        repo.create(new User(null, nome, email));
        resp.sendRedirect(req.getContextPath() + "/users"); // PRG
    }

    // ATUALIZAR (UPDATE)
    @Override
    protected void doPut(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        try {
            Long id = Long.valueOf(req.getParameter("id"));
            String nome = req.getParameter("nome");
            String email = req.getParameter("email");
            repo.update(new User(id, nome, email));
            resp.setStatus(HttpServletResponse.SC_NO_CONTENT); // 204
        } catch (NoSuchElementException e) {
            resp.sendError(HttpServletResponse.SC_NOT_FOUND, e.getMessage());
        }
    }

    // DELETAR (DELETE)
    @Override
    protected void doDelete(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        Long id = Long.valueOf(req.getParameter("id"));
        boolean removed = repo.deleteById(id);
        if (!removed) {
            resp.sendError(HttpServletResponse.SC_NOT_FOUND, "Usuário não encontrado");
        } else {
            resp.setStatus(HttpServletResponse.SC_NO_CONTENT);
        }
    }
}
```

> **Teste de PUT/DELETE**: use `fetch` no browser ou `curl` (ex.: `curl -X PUT -d "id=1&nome=...&email=..." http://localhost:8080/app/users`). Para formulários HTML puros, crie um **filtro** que converta `POST` com `_method=PUT/DELETE`.

---

## 7) Visão com **JSP** (listar e criar)

```jsp
<%-- webapp/WEB-INF/views/list-users.jsp --%>
<%@ page contentType="text/html; charset=UTF-8" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>Usuários</title>
  <style>
    body { font-family: system-ui, Arial, sans-serif; margin: 2rem; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #ccc; padding: 0.5rem; }
    th { background: #f5f5f5; text-align: left; }
    form.inline { display: inline; }
  </style>
</head>
<body>
  <h1>Usuários</h1>

  <h2>Novo usuário</h2>
  <form action="${pageContext.request.contextPath}/users" method="post">
    <input type="text" name="nome" placeholder="Nome" required />
    <input type="email" name="email" placeholder="E-mail" required />
    <button type="submit">Adicionar</button>
  </form>

  <h2>Lista</h2>
  <table>
    <thead>
      <tr><th>ID</th><th>Nome</th><th>E-mail</th><th>Ações</th></tr>
    </thead>
    <tbody>
      <c:forEach var="u" items="${users}">
        <tr>
          <td>${u.id}</td>
          <td>${u.nome}</td>
          <td>${u.email}</td>
          <td>
            <!-- Exemplo com fetch para DELETE -->
            <button onclick="del(${u.id})">Excluir</button>
          </td>
        </tr>
      </c:forEach>
    </tbody>
  </table>

  <script>
    async function del(id) {
      const resp = await fetch(`${location.origin}${'${pageContext.request.contextPath}'}/users?id=${id}`, { method: 'DELETE' });
      if (resp.ok) location.reload(); else alert('Erro ao excluir');
    }
  </script>
</body>
</html>
```

> A JSP recebe a lista de usuários via atributo de requisição (`users`) definido no `doGet`. Para atualizar, você pode criar outra JSP com formulário de edição e enviar via `fetch`
> (método PUT) ou via POST + filtro `_method`.

---

## 8) Fluxo ponta a ponta

1. **GET /users** → `UsersServlet#doGet` busca `repo.findAll()` e faz **forward** para `list-users.jsp`.
2. **POST /users** → `UsersServlet#doPost` cria (`repo.create`) e faz **redirect** (PRG) para `/users`.
3. **PUT /users** → `UsersServlet#doPut` atualiza (`repo.update`) e retorna **204**.
4. **DELETE /users** → `UsersServlet#doDelete` apaga (`repo.deleteById`) e retorna **204** (ou 404 se não existir).

---

## 9) Estrutura sugerida do projeto (Maven)

```
src/
  main/
    java/
      com/exemplo/model/User.java
      com/exemplo/repo/UserRepository.java
      com/exemplo/repo/InMemoryUserRepository.java
      com/exemplo/web/UsersServlet.java
    webapp/
      WEB-INF/
        views/
          list-users.jsp
      index.jsp (opcional)
```

> Com **Servlet 5+** (Jakarta), certifique‑se de usar as dependências `jakarta.servlet`/`jakarta.servlet-api` compatíveis com seu servidor (Tomcat 10+ usa **Jakarta**).

---

## 10) Exercícios rápidos

1. Adicione validação: não permitir e‑mails duplicados.
2. Implemente **findByEmail** e um formulário de busca.
3. Crie uma página de **detalhe** (`GET /users?id=...`) e outra de **edição**.
4. Troque o armazenamento para um `Map<Long, User>` e compare complexidade.

---

## Referências bibliográficas (introdução e aprofundamento)

- Fielding, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures* (REST).
- Oracle. *The Java™ EE/Jakarta EE Tutorial*: capítulos de **Servlets** e **JSP**.
- Hall, M.; Hall, L. *Core Servlets and JavaServer Pages*. (Eds. mais antigas são de livre acesso e excelentes para fundamentos.)
- Basham, B.; Sierra, K.; Bates, B. *Head First Servlets and JSP*. O’Reilly.
- Freeman, E.; Robson, E. *Head First Design Patterns* (para reforçar MVC e separação de responsabilidades).
- Dokumentação do **Jakarta Servlet** e **JSTL/EL** (especificações oficiais para versões atuais).

---

**Fim.**

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.11.1/styles/default.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.11.1/highlight.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.11.1/languages/java.min.js"></script>

<script>hljs.highlightAll();</script>

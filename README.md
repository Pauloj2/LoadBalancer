# Laboratório — Nginx Load Balancer

Laboratório prático de **balanceamento de carga** com Nginx e Docker Compose. Dois servidores web recebem requisições distribuídas automaticamente via algoritmo **Round Robin**.

---

## Arquitetura

```
                          ┌─────────────┐
                          │   Cliente   │
                          │  :8080      │
                          └──────┬──────┘
                                 │
                    ┌────────────▼────────────┐
                    │      nginx-lb           │
                    │   (Load Balancer)       │
                    │   Round Robin           │
                    └────────┬────────┬───────┘
                             │        │
               ┌─────────────▼──┐  ┌──▼─────────────┐
               │     web1       │  │     web2        │
               │  nginx:latest  │  │  nginx:latest   │
               └────────────────┘  └─────────────────┘
```

Todos os serviços rodam na rede Docker `rede_lb` (bridge). Somente o balanceador expõe porta para o host.

---

## Estrutura

```
laboratorio-loadbalancer/
├── docker-compose.yml      # Orquestração dos 3 serviços
├── nginx/
│   └── nginx.conf          # Configuração do load balancer
├── web1/
│   └── index.html          # Página do Servidor 1 (tema azul/roxo)
└── web2/
    └── index.html          # Página do Servidor 2 (tema verde)
```

---

## Pré-requisitos

- [Docker](https://www.docker.com/) >= 20.x
- [Docker Compose](https://docs.docker.com/compose/) >= 2.x

---

## Como usar

**Subir o ambiente:**

```bash
docker compose up -d
```

**Acessar no navegador:**

```
http://localhost:8080
```

Atualize a página várias vezes — o Nginx alterna entre **WEB SERVER 1** e **WEB SERVER 2** a cada requisição.

**Derrubar o ambiente:**

```bash
docker compose down
```

---

## Como funciona

O arquivo [nginx/nginx.conf](nginx/nginx.conf) define um grupo `upstream` com os dois backends:

```nginx
upstream backend {
    server web1:80;
    server web2:80;
}
```

Sem nenhuma diretiva extra, o Nginx usa **Round Robin** por padrão — cada nova conexão vai para o próximo servidor da lista, distribuindo a carga igualmente.

O [docker-compose.yml](docker-compose.yml) sobe três serviços na mesma rede bridge:

| Serviço    | Papel            | Porta exposta |
|------------|------------------|---------------|
| `nginx-lb` | Load Balancer    | `8080 → 80`   |
| `web1`     | Backend 1        | —             |
| `web2`     | Backend 2        | —             |

---

## Conceitos demonstrados

- **Round Robin** — distribuição sequencial e igualitária de requisições
- **Reverse Proxy** — o cliente nunca acessa os backends diretamente
- **Rede Docker bridge** — isolamento e resolução de nomes por container
- **Volumes** — montagem de arquivos HTML sem rebuild de imagem

---

## Licença

Projeto de uso educacional — livre para estudo e modificação.

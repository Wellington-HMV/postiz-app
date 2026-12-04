# Postiz — ambiente CorteAI (local)

Fork de `gitroomhq/postiz-app` em `Wellington-HMV/postiz-app`. Roda com a **imagem oficial** (`ghcr.io/gitroomhq/postiz-app`), sem build local. O fork existe para alterações futuras nossas.

## Arquivos nossos

| Arquivo | O que é |
|---|---|
| `docker-compose.corteai.yaml` | Stack local. O `docker-compose.yaml` do upstream fica intocado para o merge continuar limpo |
| `.env` | Segredos e chaves das redes. **Gitignored**, nunca commitar |
| `CORTEAI.md` | Este guia |

Diferenças para o compose oficial: segredos aleatórios no `.env`, portas presas a `127.0.0.1`, volumes nomeados no Temporal (o oficial usa volumes anônimos e perde dados ao recriar), sem `spotlight`/`admin-tools`, `temporal-ui` opcional na porta 8088 (a 8080 já está em uso nesta máquina), versão fixada por `POSTIZ_VERSION`.

## Comandos

```bash
cd D:/projetos/postiz-app
docker compose -f docker-compose.corteai.yaml up -d            # subir
docker compose -f docker-compose.corteai.yaml logs -f postiz   # logs
docker compose -f docker-compose.corteai.yaml down             # parar (mantém dados)
docker compose -f docker-compose.corteai.yaml --profile debug up -d   # + Temporal UI em http://localhost:8088
```

App: **http://localhost:4007**

## Primeiro acesso

1. Abrir http://localhost:4007 e criar a conta admin.
2. No `.env`, trocar para `DISABLE_REGISTRATION=true` e rodar `up -d` de novo.

## Conectar o Instagram (app Meta "ChatbotX-CorteAi")

1. developers.facebook.com → app **ChatbotX-CorteAi** (ID `1402576795060097`, já no `.env`) → Configurações do app → Básico → Chave secreta → **Mostrar** (pede a senha do Facebook) → colar em `FACEBOOK_APP_SECRET` no `.env`.
2. Redirect: **não precisa cadastrar**. Com o app em modo desenvolvimento, a Meta libera `http://localhost` automaticamente e recusa cadastrar (Forçar HTTPS está ligado). Se o app for publicado ou o Postiz for para um domínio, cadastrar `https://<dominio>/integrations/social/instagram` em Login do Facebook para Empresas → Configurações.
   Só funciona para contas com função no app (admin/dev/testador).
3. Permissões que o Postiz pede: `instagram_basic`, `instagram_content_publish`, `instagram_manage_comments`, `instagram_manage_insights`, `pages_show_list`, `pages_read_engagement`, `business_management`.
4. `docker compose -f docker-compose.corteai.yaml up -d` e, no Postiz, **Add Channel → Instagram (Facebook Business)** → escolher @corteai_app.

Atenção: o Postiz usa token OAuth de usuário (59 dias, renovado sozinho), não o token de usuário do sistema `chatbotx-system`. **Nunca** "Anular tokens" do usuário do sistema: derruba o WhatsApp do app.

## Atualizar a partir do upstream

```bash
git fetch upstream && git merge upstream/main    # código do fork
# Imagem: mudar POSTIZ_VERSION no .env (ver releases do upstream) e:
docker compose -f docker-compose.corteai.yaml pull && docker compose -f docker-compose.corteai.yaml up -d
```

## Limitações

- Roda só com o PC e o Docker ligados (mesma limitação do agendamento pelo Orca).
- Licença AGPL-3.0: se o fork modificado for oferecido a terceiros pela rede, o código precisa ser publicado.
- Docker Desktop: disco aumentado para 114 GB (`DiskSizeMiB` em `%APPDATA%\Docker\settings-store.json`, backup em `settings-store.json.bak-postiz`).

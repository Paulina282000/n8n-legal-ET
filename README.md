# n8n Legal – Proyecto listo para levantar

## 1) Requisitos previos
- Docker y Docker Compose funcionando (`docker --version` y `docker compose version`).

## 2) Cómo usar
1. Copiá `.env.example` a `.env` y cambiá las claves.
2. Levantá servicios:
   ```bash
   docker compose up -d
   ```
3. Abrí `http://localhost:5678`, creá el usuario admin y cargá credenciales (Sheets, Calendar, Trello, WhatsApp Cloud API).
4. Importá el flujo `init/workflows/flujo_mvp_whatsapp.json` y conectá las credenciales.
5. (Opcional) Usá Cloudflared para obtener una URL pública HTTPS y configurá el webhook en Meta Developers.

## 3) Comandos útiles
```bash
docker compose logs -f n8n
docker compose restart n8n
docker compose down
```

> **Importante:** No subas el archivo `.env` al repositorio. Usá `.env.example` como referencia.

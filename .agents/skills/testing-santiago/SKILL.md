---
name: testing-santiago
description: Cómo probar end-to-end la webapp del meetup (home, gate de countdown, flujo de card 16-bit, /muro) en un VM sin cámara.
---

# Probar Caritas / Devin Santiago Meetup localmente

## Servidor
- `npm run dev` (Next 16 Turbopack, puerto 3000). Next 16 **rechaza un segundo dev server** en el mismo repo ("Another next dev server is already running") — mata el primero (`pkill -f "next dev"`) antes de levantar otro con distintas env vars.

## Event gate / countdown
- Bloqueo por `NEXT_PUBLIC_EVENT_UNLOCK_AT` (default en `app/photo-card-studio.tsx` y `app/api/generate-card/route.ts`).
- Si el reloj del VM ya pasó la fecha, la home aparece desbloqueada. Para ver el gate, relanza el dev server con una fecha futura: `NEXT_PUBLIC_EVENT_UNLOCK_AT=2027-07-25T00:00:00-04:00 npx next dev -p 3000`.
- Bypass: `/?dev=1` setea la cookie de dev (`santiago_dev_unlock` en este fork; el nombre cambia por evento); `/?dev_lock=1` la limpia.

## Cámara (VM sin webcam)
- No hay `/dev/video*` y no se puede cargar `v4l2loopback`. Relanzar el Chrome gestionado a mano con `--use-fake-device-for-media-stream` no funcionó (el proceso muere / la herramienta de browser no reengancha).
- Workaround: en la consola del browser, sobreescribe `navigator.mediaDevices.getUserMedia` para devolver `canvas.captureStream(30)` con una cara dibujada, y luego clickea "Activar cámara" **sin recargar**. El resto del flujo (captura → `/api/generate-card` → render local → descarga) corre real.

## Fallback sin IA
- Sin `AI_GATEWAY_API_KEY`/`OPENAI_API_KEY`, `/api/generate-card` responde 501 y el cliente muestra "Falta configurar AI_GATEWAY_API_KEY..." y renderiza la card local en canvas. Cooldown de 60s por IP entre capturas.

## Trampa conocida: PIXEL_FONT incompleto
- El texto de la card se dibuja con el mapa `PIXEL_FONT` de `app/photo-card-studio.tsx`, que **no tiene todos los glifos** (faltaban `4 5 7` y `G`). Si cambias `EVENT_DATE`/`EVENT_LOCATION`/`EVENT_BRAND`, verifica en la card descargada que cada carácter aparezca (ej. "25 JULIO"/"SANTIAGO" salían como "2 JULIO"/"SANTIA O") y agrega los glifos faltantes.

## /muro sin Supabase
- Renderiza 200 con el título y el QR, y muestra "Falta configurar Supabase para cargar el muro." No rompe.

## Devin Secrets Needed
- Ninguno para el flujo local. Opcionales: `AI_GATEWAY_API_KEY` u `OPENAI_API_KEY` (retrato IA), `NEXT_PUBLIC_SUPABASE_URL` + key y `SUPABASE_SERVICE_ROLE_KEY` (muro real).
